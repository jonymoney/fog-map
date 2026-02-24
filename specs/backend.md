# Backend Architecture — Service Boundaries and Data Flow

This document defines the backend service architecture, data flow between components, and infrastructure for the Jizo platform.

**Naming convention:** All backend identifiers use `snake_case` — API fields, DB columns, function names. iOS-side references use `camelCase`.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      iOS App                            │
│  (SwiftUI + MapKit + Openfort SDK + Helius DAS reads)   │
└─────────────────┬───────────────────────────────────────┘
                  │ HTTPS (REST JSON, snake_case fields)
                  ▼
┌─────────────────────────────────────────────────────────┐
│                   API Gateway                           │
│            (rate limiting, JWT auth)                     │
└───┬─────┬──────┬──────┬──────┬──────┬──────┬───────────┘
    │     │      │      │      │      │      │
    ▼     ▼      ▼      ▼      ▼      ▼      ▼
  Auth  User  Social  Explore Badge  Content  NFT
  Svc   Svc   Svc     Svc     Svc    Svc     Svc
    │     │      │      │      │      │      │
    └─────┴──────┴──────┴──────┴──────┴──────┘
                  │
                  ▼
         ┌───────────────┐     ┌──────────────┐
         │  PostgreSQL    │     │  Redis       │
         │  (primary DB)  │     │  (cache,     │
         │               │     │   queues,    │
         │               │     │   sessions)  │
         └───────────────┘     └──────────────┘
                                      │
                  ┌───────────────────┘
                  ▼
         ┌───────────────┐     ┌──────────────┐
         │  S3 / CDN     │     │  Solana      │
         │  (media)      │     │  (cNFTs)     │
         └───────────────┘     └──────────────┘
```

---

## Services

### 1. Auth Service

**Responsibility:** Authentication, token management, session lifecycle.

**Endpoints:**
- `POST /auth/apple` — verify Apple ID token, create/return user, issue JWT
- `POST /auth/refresh` — rotate JWT using refresh token
- `DELETE /auth/session` — invalidate session

**Data Flow:**
1. iOS sends Apple `identity_token` + `authorization_code`
2. Auth Service verifies with Apple's servers
3. On first sign-in: creates user record + Openfort embedded wallet
4. Issues JWT (short-lived, 15 min) + refresh token (long-lived, 30 days)
5. JWT contains: `user_id`, `wallet_address`, `exp`

**Dependencies:**
- Apple Identity API (external)
- User Service (create user on first sign-in)
- NFT Service (wallet creation on first sign-in)
- PostgreSQL (refresh tokens, sessions)
- Redis (token blacklist on sign-out)

---

### 2. User Service

**Responsibility:** User profiles, account management, preferences.

**Endpoints:**
- `GET /users/me` — current user profile
- `PATCH /users/me` — update profile fields
- `DELETE /users/me` — request account deletion
- `POST /users/me/reactivate` — cancel deletion
- `GET /users/:id` — public profile
- `GET /users/search` — username search

**Data Flow:**
- Profile updates write to PostgreSQL
- Avatar/stamp image uploads go through Media Service (presigned S3 URL)
- Account deletion: sets `account_status = 'pending_deletion'`, schedules purge job at +30 days
- Reactivation within 30 days: resets status to `'active'`, cancels purge job

**Account Deletion Flow:**
```
User requests deletion
  → account_status = 'pending_deletion', deletion_requested_at = now()
  → Enqueue purge job (30-day delay)
  → Immediately: hide profile, block sign-in
  → If user signs in within 30 days: reactivate
  → At 30 days: purge all data (posts, stamps, places, exploration, NFT records)
```

**Dependencies:**
- PostgreSQL (users table)
- Redis (user profile cache)
- Media Service (avatar/stamp uploads)

---

### 3. Social Service

**Responsibility:** Follows, allies, blocking, ally limits.

**Endpoints:**
- `POST /follows` — follow a user
- `DELETE /follows/:followee_id` — unfollow
- `GET /follows/followers` — my followers
- `GET /follows/following` — who I follow
- `GET /follows/allies` — mutual follows
- `POST /blocks` — block a user
- `DELETE /blocks/:user_id` — unblock
- `GET /blocks` — list blocked users

**Data Flow:**
- Follow creates a `follows` row; if mutual, both users get ally vision sync
- Block: delete any existing follow in both directions, add block row, hide all content bilaterally
- Ally limit checked on follow creation: if following would create a new mutual exceeding `ally_limit`, reject

**Ally Vision Sync:**
```
User A follows User B (already followed by B)
  → Mutual follow detected
  → Exploration Service notified: "A and B are now allies"
  → A's explored_regions become queryable by B (and vice versa)
  → Cached ally exploration data pushed to both clients on next sync
```

**Dependencies:**
- PostgreSQL (follows, blocks tables)
- Exploration Service (ally vision updates)
- User Service (ally limit check)

---

### 4. Exploration Service

**Responsibility:** Explored region storage, ally vision aggregation, territory claims, heatmap, stats.

**Endpoints:**
- `POST /exploration/sync` — upload explored region polygons
- `GET /exploration/allies` — get ally explored regions
- `GET /exploration/stats` — user exploration statistics
- `GET /exploration/heatmap` — community heatmap for map bounds
- `POST /territory/claim` — claim a grid cell or named place
- `POST /territory/contest` — contest an existing claim
- `GET /territory/claims` — active claims in bounds
- `GET /territory/first-explorers` — first-explorer tags in bounds

**Data Flow — Exploration Sync:**
```
iOS records location → computes explored polygon locally (camelCase)
  → Stores in SwiftData (offline-first)
  → Enqueues sync when online
  → POST /exploration/sync with polygon batch (snake_case payload)
  → Backend stores in PostGIS (PostgreSQL + spatial extension)
  → Updates user stats (total area, countries)
  → Updates community heatmap aggregation
```

**Data Flow — Territory Claims:**
```
User at location → POST /territory/claim { cell_id, latitude, longitude }
  → Check: is cell unclaimed?
    → Yes: assign claim, award XP
    → No: return TERRITORY_MUST_CONTEST error
  → For named places: check first_explorer_claims
    → If first: create first_explorer_claims record (permanent)
    → Award discovery XP bonus

User contests claim → POST /territory/contest { cell_id }
  → Verify user is physically present (location check)
  → Complete challenge (initially: presence confirmation)
  → Transfer claim to contesting user
  → Award contest XP
```

**Data Flow — Passive XP Trickle:**
```
Scheduled job (hourly):
  → For each active territory_cells record:
    → If xp_accumulated < xp_cap:
      → Increment xp_accumulated
      → Credit XP to claimed_by user
```

**Spatial Queries:**
- PostGIS for polygon storage and intersection queries
- Bounding box queries for map viewport content loading
- H3 hexagonal grid for territory cells (~50m resolution ≈ H3 resolution 10)

**Dependencies:**
- PostgreSQL + PostGIS (explored_regions, territory_cells, first_explorer_claims)
- Redis (heatmap cache per tile)
- XP Service (award XP for exploration, claims)

---

### 5. Badge Service

**Responsibility:** Badge definitions, task tracking, collection, special editions.

**Endpoints:**
- `GET /badges` — badges within map bounds
- `GET /badges/:id` — badge detail
- `POST /badges/:id/collect` — collect badge (triggers NFT mint)
- `GET /badges/collected` — user's collected badges
- `GET /badges/editions/active` — active special editions

**Data Flow — Badge Collection:**
```
User completes all tasks → POST /badges/:id/collect
  → Validate: user within badge zone (spatial query)
  → Validate: all tasks completed (check task submissions)
  → If special edition:
    → Check supply: if exhausted, return EDITION_SOLD_OUT
    → Atomically decrement edition_minted counter (Redis + DB)
    → Assign edition_number
  → Create collected_badges record
  → Award XP (scaled by rarity)
  → Enqueue NFT mint job → NFT Service
  → Return collection confirmation + xp_awarded
```

**Data Flow — Task Verification:**
```
visit task:  check location records — was user within zone?
photo task:  verify photo upload exists for this badge
scan task:   verify QR code payload matches expected value
quiz task:   verify answer against correct answer
```

**Special Edition Supply Management:**
- Redis counter per edition + rarity for atomic decrement
- PostgreSQL as source of truth (reconciled)
- When supply hits 0: edition becomes inactive, standard badge remains

**Dependencies:**
- PostgreSQL (badges, badge_tasks, collected_badges)
- Redis (edition supply counters, badge zone spatial cache)
- NFT Service (mint on collection)
- XP Service (award collection XP)
- Exploration Service (zone intersection checks)

---

### 6. Content Service

**Responsibility:** Posts, comments, reactions, places, guestbook stamps, collections, routes, media, moderation.

**Sub-domains:**

#### Posts
- CRUD for geotagged posts
- Audience filtering (public / allies_only / private)
- 5-minute edit window enforcement (`edit_window_closes_at`)
- Ephemeral post expiry (24h TTL via `expires_at`)
- Reactions and comments

#### Places
- CRUD for user-created places
- Visibility enforcement (public / private / unlisted / proximity_only)
- **Third-party POI resolution** (shadow record pattern — see below)
- MapKit / Google Places search pass-through (abstracted behind provider interface)

**Third-Party Place Architecture (Shadow Records):**

Third-party POIs (Apple MapKit, future Google Places) are **not stored in our DB by default**. The iOS app queries providers directly (MKLocalSearch) and renders them as map annotations. Our DB only stores places when a user **interacts** with them.

```
User taps a third-party POI on map
  → iOS displays PlaceDetailSheet using provider data (name, category, location)
  → Guestbook is empty — no stamps yet for this place in our DB

User taps "Leave a stamp" or "Claim territory"
  → iOS sends request with external_provider + external_id
  → Backend: check if shadow record exists
    → SELECT FROM places WHERE external_provider = 'apple_mapkit' AND external_id = '...'
    → If exists: use existing place_id
    → If not: create shadow record with snapshot of provider data
      → INSERT INTO places (name, category, location, source, external_provider, external_id, ...)
  → Proceed with stamp/claim/post using the shadow place_id
```

**Shadow record lifecycle:**
- Created on first user interaction (stamp, claim, post, add-to-collection)
- Stores a **snapshot** of the provider's data at creation time (name, category, coordinates)
- `external_provider` + `external_id` form a unique pair — prevents duplicate records
- Data may go stale if the provider updates the POI; optional periodic refresh
- `creator_id` is NULL for shadow records (no human creator)
- `source` = `'apple_mapkit'` or `'google_places'`

**User-created places:** Fully stored in our DB from creation. `source = 'user_created'`, `external_provider = NULL`.

**Backend places:** Curated by Jizo team. `source = 'backend'`, `external_provider = NULL`.

#### Guestbook Stamps
- Create stamp at POI (with proximity check)
- Cooldown enforcement: 5km distance since last stamp at same POI
- Stamp collage retrieval (recent + ally-prioritized ordering)

#### Collections
- CRUD for place collections
- Add/remove places

#### Routes
- CRUD for exploration routes
- Route completion tracking (for XP)

#### Media
- Presigned S3 upload URLs
- Upload confirmation + CDN URL generation
- Media deletion

**Data Flow — Post Creation:**
```
User creates post → POST /posts
  → If permanent: check currency balance, deduct currency_cost
  → If ephemeral: set expires_at = now + 24h
  → Run on-device moderation check (iOS-side, NaturalLanguage)
  → Store post in PostgreSQL
  → If flagged by moderation: mark for review, hide from public
  → Return post + remaining_currency
```

**Data Flow — Stamp Creation:**
```
User stamps POI → POST /places/:id/stamps
  → Verify proximity (user within X meters of POI)
  → Check cooldown: last stamp at this place_id? Distance traveled since?
    → If < 5km since last stamp at this place_id: return STAMP_COOLDOWN
  → Create guestbook_stamps record
  → Award XP
  → Return stamp + xp_awarded
```

**Data Flow — Ephemeral Post Cleanup:**
```
Scheduled job (every 15 min):
  → DELETE FROM posts WHERE post_type = 'ephemeral' AND expires_at < now()
  → Delete associated media from S3
```

**Dependencies:**
- PostgreSQL (posts, comments, reactions, places, guestbook_stamps, place_collections, exploration_routes)
- S3 + CDN (media storage and delivery)
- Redis (post expiry tracking, stamp cooldown cache)
- XP Service (award XP for posts, stamps)
- Moderation queue (flagged content)

---

### 7. NFT Service

**Responsibility:** Wallet creation, cNFT minting, metadata storage, NFT queries.

**Endpoints:**
- `GET /wallet` — wallet info
- `GET /wallet/nfts` — user's badge NFTs
- `GET /wallet/nfts/:mint_address` — NFT detail
- `POST /wallet/export` — export NFT to external wallet

**Internal (not exposed to API):**
- `mint_badge_nft(collected_badge)` — called by Badge Service
- `create_wallet(user_id)` — called by Auth Service on first sign-in

**Data Flow — Wallet Creation:**
```
New user sign-up → Auth Service calls create_wallet(user_id)
  → Openfort API: create embedded wallet for user
  → Store wallet_address in users record
  → Wallet is invisible to user unless they opt into NFT features
```

**Data Flow — Badge Minting:**
```
Badge collected → Badge Service enqueues nft_mint_jobs record
  → NFT Service picks up job from queue
  → Prepare metadata JSON:
    {
      "title": "...",
      "description": "...",
      "category": "nature",
      "rarity": "epic",
      "gps_coordinates": [37.77, -122.41],
      "collected_at": "2026-01-15T10:30:00Z",
      "artwork_url": "...",
      "user_level": 12,
      "user_title": "Explorer",
      "serial_number": 4217,
      "edition_info": { ... }
    }
  → Upload metadata to IPFS (Pinata / nft.storage)
  → Call Metaplex Bubblegum program:
    → Mint cNFT to user's embedded wallet
    → Merkle tree state compression (batch-friendly)
  → Store nft_mint_address + metadata URI in collected_badges record
  → Update nft_mint_status = 'synced'
  → If mint fails: retry with backoff (max 5 attempts)
    → After max retries: mark status = 'failed', admin alert
    → Badge remains collected locally regardless of mint status
```

**Data Flow — NFT Export:**
```
User requests export → POST /wallet/export
  → Verify user owns the NFT
  → Transfer cNFT from embedded wallet to external wallet address
  → Openfort handles gas sponsorship
  → Update ownership record
```

**Infrastructure:**
- Solana RPC: Helius (cNFT indexing + DAS API for reads)
- Metaplex Bubblegum: minting program
- Openfort: embedded wallet creation + gas sponsorship
- IPFS (Pinata / nft.storage) or Arweave: metadata permanence
- Merkle tree: one tree per ~1M leaves, ~$80 setup cost

**Dependencies:**
- Solana network (via Helius RPC)
- Openfort API (wallet management)
- IPFS / Arweave (metadata storage)
- PostgreSQL (wallet addresses, mint records)
- Redis (mint job queue)

---

### 8. XP Service

**Responsibility:** XP calculation, level progression, title assignment, currency awards.

**Internal service** — not directly exposed via API. Called by other services.

**XP Award Table:**

| Action | Base XP | Notes |
|---|---|---|
| Explore new area | 10 per 0.1 km² | Primary XP source, exploration-heavy |
| Collect badge (common) | 100 | |
| Collect badge (rare) | 250 | |
| Collect badge (epic) | 500 | |
| Collect badge (legendary) | 1000 | |
| Create post | 25 | |
| Discover place | 50 | |
| Stamp guestbook | 50 | |
| Complete challenge | varies | Defined per challenge |
| Hold territory (passive) | 1/hour | Capped per cell |
| Complete route | 100-500 | Based on route length |
| Explore far from home | 1.5x-3x multiplier | Distance-based bonus |
| Explore remote area | 2x multiplier | Low-density area bonus |

**Level Progression:**
- XP requirement increases per level (exponential curve)
- Formula: `xp_for_level(n) = floor(100 * n^1.5)`
- No maximum level

**Titles (by level range):**

| Level | Title |
|---|---|
| 1-4 | Scout |
| 5-9 | Pathfinder |
| 10-19 | Explorer |
| 20-29 | Trailblazer |
| 30-39 | Cartographer |
| 40-49 | Wayfarer |
| 50-74 | Pioneer |
| 75+ | Legend |

**Currency Awards:**
- Earned alongside XP for most actions (at a lower rate)
- Spent on: permanent posts, future cosmetics

**Dependencies:**
- PostgreSQL (users.current_xp, users.level, users.currency)
- User Service (update level/title)

---

### 9. Notification Service

**Responsibility:** Push notification delivery, preference management.

**Endpoints:**
- `POST /devices` — register device push token
- `DELETE /devices/:token` — unregister
- `GET /notifications/preferences` — get preferences
- `PATCH /notifications/preferences` — update preferences

**Notification Types (minimal, not spammy):**

| Type | Trigger | Content |
|---|---|---|
| badge_nearby | User within 1km of uncollected badge, walking pace | "There's a badge nearby!" |
| milestone | Level up, area milestone, first country | "You reached Level 10: Explorer!" |

**No social notifications** — no "X reacted to your post." Discovery happens on the map.

**Dependencies:**
- APNs (Apple Push Notification service)
- PostgreSQL (device_tokens, preferences)
- Redis (deduplication, rate limiting per user)

---

### 10. Moderation Service

**Responsibility:** Content review, user reports, admin actions.

**Dual-layer approach:**

1. **On-device (iOS):** Apple NaturalLanguage framework scans text before submission. Flagged content is tagged in the API request.
2. **Server-side:** Review queue for flagged + reported content. Admin dashboard for approve/remove/ban actions.

**Endpoints:**
- `POST /reports` — user reports content or user
- `GET /moderation/queue` — admin: flagged content list
- `POST /moderation/:id/action` — admin: approve, remove, or ban

**Data Flow:**
```
Content created → on-device NL check → flag if suspicious
  → API receives content + is_flagged field
  → If flagged: content stored but hidden; added to review queue
  → If clean: content visible immediately
  → Any user can report → creates reports record → adds to review queue
  → Admin reviews: approve (make visible) or remove (delete) or ban (user)
  → Ban: account_status = 'deactivated', remove all content, block sign-in
```

**Dependencies:**
- PostgreSQL (reports table)
- Redis (moderation queue)

---

### 11. Leaderboard Service

**Responsibility:** Ranking computation, leaderboard queries.

**Endpoints:**
- `GET /leaderboards` — get leaderboard by category/scope/period
- `GET /leaderboards/me` — current user's rank

**Categories:** `area_explored`, `badges_collected`, `places_stamped`, `countries_visited`, `explorer_score`

**Scopes:** `global`, `allies_only`, `regional`

**Periods:** `all_time`, `monthly`, `weekly`

**Data Flow:**
```
Scheduled job (every 5 min):
  → Aggregate stats per user per category
  → Compute rankings
  → Store in Redis sorted sets (one per category + scope + period)
  → Regional scope: group by reverse-geocoded city of user's most-explored area

On query:
  → Read from Redis sorted set
  → allies_only scope: filter to user's ally set
  → Return paginated results + user_rank
```

**Dependencies:**
- Redis (sorted sets for rankings)
- PostgreSQL (source stats)
- Exploration Service (area stats)
- Social Service (allies list for scoped boards)

---

## Database Schema (PostgreSQL)

All column names use **snake_case**.

### Core Tables

```sql
users
  id                    UUID PRIMARY KEY
  apple_user_id         TEXT UNIQUE NOT NULL
  username              TEXT UNIQUE NOT NULL
  display_name          TEXT NOT NULL
  avatar_url            TEXT
  stamp_image_url       TEXT
  level                 INT DEFAULT 1
  current_xp            INT DEFAULT 0
  title                 TEXT DEFAULT 'Scout'
  currency              INT DEFAULT 0
  wallet_address        TEXT
  ally_limit            INT DEFAULT 50
  account_status        TEXT DEFAULT 'active'
  deletion_requested_at TIMESTAMPTZ
  created_at            TIMESTAMPTZ DEFAULT now()
  updated_at            TIMESTAMPTZ DEFAULT now()

follows
  id          UUID PRIMARY KEY
  follower_id UUID REFERENCES users NOT NULL
  followee_id UUID REFERENCES users NOT NULL
  created_at  TIMESTAMPTZ DEFAULT now()
  UNIQUE(follower_id, followee_id)

blocks
  id         UUID PRIMARY KEY
  blocker_id UUID REFERENCES users NOT NULL
  blocked_id UUID REFERENCES users NOT NULL
  created_at TIMESTAMPTZ DEFAULT now()
  UNIQUE(blocker_id, blocked_id)

explored_regions
  id          UUID PRIMARY KEY
  user_id     UUID REFERENCES users NOT NULL
  polygon     GEOMETRY(POLYGON, 4326) NOT NULL   -- PostGIS
  area_km2    DOUBLE PRECISION
  explored_at TIMESTAMPTZ NOT NULL
  source      TEXT NOT NULL
  INDEX (user_id)
  SPATIAL INDEX (polygon)

territory_cells
  id             TEXT PRIMARY KEY   -- H3 cell index
  claimed_by     UUID REFERENCES users
  claimed_at     TIMESTAMPTZ
  xp_accumulated DOUBLE PRECISION DEFAULT 0
  xp_cap         DOUBLE PRECISION DEFAULT 100
  SPATIAL INDEX (cell centroid)

first_explorer_claims
  id         UUID PRIMARY KEY
  place_id   UUID REFERENCES places NOT NULL
  user_id    UUID REFERENCES users NOT NULL
  claimed_at TIMESTAMPTZ DEFAULT now()
  UNIQUE(place_id)

badges
  id                 UUID PRIMARY KEY
  title              TEXT NOT NULL
  description        TEXT
  category           TEXT NOT NULL
  rarity             TEXT NOT NULL
  xp_reward          INT NOT NULL
  zone_type          TEXT NOT NULL        -- 'circle' or 'polygon'
  zone_center        GEOMETRY(POINT, 4326)
  zone_radius        DOUBLE PRECISION     -- meters (circle)
  zone_polygon       GEOMETRY(POLYGON, 4326)
  is_special_edition BOOLEAN DEFAULT false
  edition_name       TEXT
  edition_supply_cap INT
  edition_minted     INT DEFAULT 0
  edition_start      TIMESTAMPTZ
  edition_end        TIMESTAMPTZ
  artwork_url        TEXT
  created_at         TIMESTAMPTZ DEFAULT now()
  SPATIAL INDEX (zone_center)
  SPATIAL INDEX (zone_polygon)

badge_tasks
  id          UUID PRIMARY KEY
  badge_id    UUID REFERENCES badges NOT NULL
  type        TEXT NOT NULL
  title       TEXT NOT NULL
  description TEXT
  sort_order  INT

collected_badges
  id                 UUID PRIMARY KEY
  badge_id           UUID REFERENCES badges NOT NULL
  user_id            UUID REFERENCES users NOT NULL
  collected_at       TIMESTAMPTZ DEFAULT now()
  latitude           DOUBLE PRECISION
  longitude          DOUBLE PRECISION
  user_level         INT
  user_title         TEXT
  serial_number      INT
  nft_mint_address   TEXT
  nft_mint_status    TEXT DEFAULT 'pending'
  is_special_edition BOOLEAN DEFAULT false
  edition_number     INT
  UNIQUE(badge_id, user_id)

places
  id                UUID PRIMARY KEY
  name              TEXT NOT NULL
  description       TEXT
  category          TEXT
  location          GEOMETRY(POINT, 4326) NOT NULL
  visibility        TEXT DEFAULT 'public'
  discovery_radius  DOUBLE PRECISION
  creator_id        UUID REFERENCES users       -- NULL for third-party shadow records and backend
  source            TEXT NOT NULL                -- apple_mapkit | google_places | user_created | backend
  external_provider TEXT                         -- 'apple_mapkit' | 'google_places' | NULL
  external_id       TEXT                         -- Provider's unique POI ID | NULL
  created_at        TIMESTAMPTZ DEFAULT now()
  updated_at        TIMESTAMPTZ DEFAULT now()
  SPATIAL INDEX (location)
  UNIQUE(external_provider, external_id) WHERE external_provider IS NOT NULL

guestbook_stamps
  id              UUID PRIMARY KEY
  place_id        UUID REFERENCES places NOT NULL
  user_id         UUID REFERENCES users NOT NULL
  stamp_image_url TEXT NOT NULL
  avatar_url      TEXT
  message         TEXT               -- max 280 chars
  user_level      INT
  user_title      TEXT
  visit_date      TIMESTAMPTZ DEFAULT now()
  is_hidden       BOOLEAN DEFAULT false
  INDEX (place_id, visit_date DESC)

posts
  id                    UUID PRIMARY KEY
  author_id             UUID REFERENCES users NOT NULL
  text                  TEXT
  photo_urls            JSONB
  video_url             TEXT
  location              GEOMETRY(POINT, 4326) NOT NULL
  post_type             TEXT NOT NULL
  audience              TEXT NOT NULL
  expires_at            TIMESTAMPTZ          -- null for permanent
  currency_cost         INT DEFAULT 0
  edit_window_closes_at TIMESTAMPTZ
  created_at            TIMESTAMPTZ DEFAULT now()
  updated_at            TIMESTAMPTZ DEFAULT now()
  SPATIAL INDEX (location)
  INDEX (expires_at) WHERE post_type = 'ephemeral'

reactions
  id         UUID PRIMARY KEY
  post_id    UUID REFERENCES posts NOT NULL
  user_id    UUID REFERENCES users NOT NULL
  emoji      TEXT NOT NULL
  created_at TIMESTAMPTZ DEFAULT now()
  UNIQUE(post_id, user_id, emoji)

comments
  id         UUID PRIMARY KEY
  post_id    UUID REFERENCES posts NOT NULL
  author_id  UUID REFERENCES users NOT NULL
  text       TEXT NOT NULL
  created_at TIMESTAMPTZ DEFAULT now()

place_collections
  id          UUID PRIMARY KEY
  name        TEXT NOT NULL
  description TEXT
  owner_id    UUID REFERENCES users NOT NULL
  created_at  TIMESTAMPTZ DEFAULT now()
  updated_at  TIMESTAMPTZ DEFAULT now()

collection_places
  collection_id UUID REFERENCES place_collections NOT NULL
  place_id      UUID REFERENCES places NOT NULL
  added_at      TIMESTAMPTZ DEFAULT now()
  PRIMARY KEY (collection_id, place_id)

exploration_routes
  id              UUID PRIMARY KEY
  name            TEXT NOT NULL
  description     TEXT
  creator_id      UUID REFERENCES users
  is_official     BOOLEAN DEFAULT false
  path            GEOMETRY(LINESTRING, 4326) NOT NULL
  waypoints       JSONB
  corridor_radius DOUBLE PRECISION DEFAULT 50
  bonus_xp        INT DEFAULT 0
  created_at      TIMESTAMPTZ DEFAULT now()
  SPATIAL INDEX (path)

challenges
  id            UUID PRIMARY KEY
  type          TEXT NOT NULL
  title         TEXT NOT NULL
  description   TEXT
  target_value  DOUBLE PRECISION
  bonus_xp      INT
  starts_at     TIMESTAMPTZ
  ends_at       TIMESTAMPTZ
  creator_id    UUID REFERENCES users
  ally_group_id UUID
  created_at    TIMESTAMPTZ DEFAULT now()

challenge_progress
  id           UUID PRIMARY KEY
  challenge_id UUID REFERENCES challenges NOT NULL
  user_id      UUID REFERENCES users NOT NULL
  progress     DOUBLE PRECISION DEFAULT 0
  is_completed BOOLEAN DEFAULT false
  completed_at TIMESTAMPTZ
  UNIQUE(challenge_id, user_id)

unlockables
  id             UUID PRIMARY KEY
  name           TEXT NOT NULL
  description    TEXT
  type           TEXT NOT NULL
  subtype        TEXT NOT NULL
  required_level INT
  required_badge UUID REFERENCES badges
  metadata       JSONB

user_unlockables
  user_id       UUID REFERENCES users NOT NULL
  unlockable_id UUID REFERENCES unlockables NOT NULL
  is_equipped   BOOLEAN DEFAULT false
  unlocked_at   TIMESTAMPTZ DEFAULT now()
  PRIMARY KEY (user_id, unlockable_id)

media_entries
  id               UUID PRIMARY KEY
  user_id          UUID REFERENCES users NOT NULL
  media_type       TEXT NOT NULL              -- 'photo' | 'video'
  location         GEOMETRY(POINT, 4326) NOT NULL
  captured_at      TIMESTAMPTZ
  duration_seconds DOUBLE PRECISION           -- video duration (NULL for photos)
  visibility       TEXT DEFAULT 'private'
  thumbnail_url    TEXT
  full_url         TEXT
  created_at       TIMESTAMPTZ DEFAULT now()
  SPATIAL INDEX (location)

device_tokens
  id         UUID PRIMARY KEY
  user_id    UUID REFERENCES users NOT NULL
  token      TEXT UNIQUE NOT NULL
  created_at TIMESTAMPTZ DEFAULT now()

reports
  id          UUID PRIMARY KEY
  reporter_id UUID REFERENCES users NOT NULL
  target_type TEXT NOT NULL
  target_id   UUID NOT NULL
  reason      TEXT NOT NULL
  details     TEXT
  status      TEXT DEFAULT 'pending'
  created_at  TIMESTAMPTZ DEFAULT now()

nft_mint_jobs
  id                 UUID PRIMARY KEY
  collected_badge_id UUID REFERENCES collected_badges NOT NULL
  status             TEXT DEFAULT 'pending'   -- pending, processing, completed, failed
  retry_count        INT DEFAULT 0
  last_error         TEXT
  created_at         TIMESTAMPTZ DEFAULT now()
  updated_at         TIMESTAMPTZ DEFAULT now()
```

---

## Infrastructure

### Compute
- **API servers:** Node.js/TypeScript, horizontally scaled behind load balancer
- **Worker processes:** Background job consumers (minting, expiry cleanup, leaderboard computation, XP trickle)
- **Deployment:** Containerized (Docker), orchestrated via Kubernetes or Railway/Fly.io for early stage

### Data Stores
- **PostgreSQL + PostGIS:** Primary database with spatial extensions for all geo queries
- **Redis:** Caching (user profiles, leaderboards, heatmap tiles), job queues (mint jobs, sync), rate limiting, session blacklist
- **S3 + CloudFront CDN:** Media storage (photos, videos, stamp images, badge artwork)
- **IPFS / Arweave:** Permanent NFT metadata storage

### External Services
- **Solana (via Helius RPC):** cNFT minting and indexing
- **Openfort:** Embedded wallet creation, gas sponsorship
- **Apple Identity Services:** Sign in with Apple verification
- **APNs:** Push notifications

### Scheduled Jobs

| Job | Frequency | Description |
|---|---|---|
| Ephemeral post cleanup | Every 15 min | `DELETE FROM posts WHERE post_type = 'ephemeral' AND expires_at < now()` |
| Territory XP trickle | Hourly | Increment `xp_accumulated` for active territory_cells |
| Leaderboard refresh | Every 5 min | Recompute rankings across all categories |
| Account purge | Daily | Delete accounts past 30-day grace period |
| Edition supply sync | Every 1 min | Reconcile Redis `edition_minted` counters with DB |
| Heatmap aggregation | Every 30 min | Rebuild community heatmap tiles |
| Weekly challenge generation | Weekly (Monday) | Auto-generate new challenges records |
| NFT mint retry | Every 5 min | Retry failed nft_mint_jobs |

---

## Data Flow Diagrams

### Offline Sync Flow

```
iOS App (offline)
  → User creates post/place/stamp
  → Saved to local SwiftData (camelCase properties)
  → PendingSync entry created (action + payload)

iOS App (connectivity restored)
  → NWPathMonitor detects network
  → SyncService flushes PendingSync queue (FIFO)
  → For each entry:
    → Encode payload as snake_case JSON
    → POST to backend API
    → On success: update syncState to .synced, delete PendingSync
    → On failure: increment retryCount, schedule next retry
      → Backoff: 1s, 2s, 4s, 8s, 16s
      → After 5 failures: keep in queue, show sync error indicator
      → User can manually retry from UI
```

### Badge Collection End-to-End

```
User explores area → fog clears → badge zone revealed on map
  → User taps badge → BadgeDetailSheet opens (iOS, camelCase)
  → User completes tasks (visit, photo, scan, quiz)
  → User taps "Collect"
  → iOS: POST /badges/:id/collect (snake_case JSON)
  → Backend:
    → Validate location within zone (PostGIS spatial query)
    → Validate all tasks complete (badge_tasks)
    → Check special edition supply (edition_minted vs edition_supply_cap)
    → Create collected_badges record
    → Calculate XP → XP Service
    → Check level-up → update users.level, users.title
    → Enqueue nft_mint_jobs record
  → NFT Service (async worker):
    → Prepare metadata JSON (snake_case)
    → Upload to IPFS
    → Mint cNFT via Bubblegum to user's embedded wallet
    → Update collected_badges.nft_mint_address
  → iOS: receives collection response (snake_case → decoded to camelCase)
    → Show "Badge Collected!" toast
    → Update local badge state
    → NFT detail available once mint confirms
```

### Ally Shared Vision Flow

```
User A follows User B → Social Service
  → Check: does B follow A? (query follows table)
  → Yes → mutual follow → ally bond created
  → Exploration Service:
    → Query all of B's explored_regions
    → Package as ally exploration data
    → Available via GET /exploration/allies for A
  → iOS (User A):
    → Fetch ally exploration on next sync (snake_case → camelCase)
    → Render B's explored regions in distinct tint
    → Content in B's explored regions becomes visible to A
  → On ally removal:
    → Re-fog B's contributed regions (unless A explored them independently)
```

### Content Visibility Flow

```
Content request (GET /posts?bounds=)
  → Query posts within bounding box (PostGIS spatial query)
  → Filter by audience:
    → 'public' posts: include all
    → 'allies_only' posts: include if requester is author's ally
    → 'private' posts: include only if requester is author
  → Filter by blocks: exclude posts from users in blocks table
  → Filter by fog: exclude posts in areas not explored by requester or allies
  → Filter by moderation: exclude flagged/removed content (reports.status)
  → Return filtered set (snake_case JSON)
```
