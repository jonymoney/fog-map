# Jizo — App Specification

## Overview

Jizo is a gamified social exploration app. The world starts hidden — covered in fog of war — and reveals itself as the user physically moves through it. The core experience is the thrill of uncovering new territory, inspired by the fog-of-war mechanic in Age of Empires. Every walk, hike, drive, or snowboard run permanently lights up the map.

Users level up through exploration, collect badges at geographic locations, claim territory as first explorers, follow curated routes, and share it all with allies who grant shared vision of the map. Everything is discovered spatially on the map — there is no traditional feed. The app is designed for offline use in remote areas.

**Platform:** iOS 26+
**Target devices:** iPhone, iPad
**Languages:** English, Spanish (localization-ready architecture via NSLocalizedString for future languages)

---

## Core Features

### 1. Fog of War (Primary Feature)

The map starts fully obscured. As the user moves, the fog clears in a radius around their path, permanently revealing the terrain underneath.

- The entire world map is covered by a dark, semi-transparent overlay (the "fog")
- As the user travels, the fog is removed in a radius around each recorded location point
- Revealed areas are permanent — they never fog back over
- The reveal radius is based on the location accuracy and a configurable base radius (upgradeable via unlockables)
- Revealed paths stitch together into a continuous explored region (not isolated dots)
- Smooth, organic edges on the revealed area (not hard circles)
- The fog is visible at all zoom levels, from street level to the full globe
- At globe zoom, users can see which continents/countries they've explored vs. unexplored
- Exploration data is stored locally and persists across app launches
- Stats tracked: total area explored (km²), countries/regions touched, longest single exploration session

**Reveal mechanics:**
- Base reveal radius: 100 meters (configurable, upgradeable through unlockables)
- Speed affects reveal radius — at higher speeds (driving, etc.), the reveal radius scales down to reward slower, intentional exploration (walking/hiking get full radius)
- Fog style: default is solid dark overlay; unlockable styles available (parchment, mist, terrain tints) as cosmetic rewards

**Shared vision (allies):**
- Users can follow other users (one-way follow model — see Allies section)
- A mutual follow (both users follow each other) creates an ally bond that enables shared vision
- An ally's explored area is also visible on your map, rendered in a distinct tint (e.g. a different fog-clear color or subtle highlight) so you can tell your exploration apart from theirs
- Allies' revealed areas count as visible — badges, places, and posts inside an ally's explored zone are discoverable to you, just like your own explored territory
- This is the AoE "shared line of sight" mechanic: adding an ally instantly lights up every area they've ever explored on your map
- Ally exploration updates sync when online; cached locally for offline viewing
- Removing an ally re-fogs their contributed areas (unless you've also explored them yourself)
- Only mutual allies can see your explored areas — exploration data is private by default

**Territory claims (two tiers):**

*First explorer (permanent):*
- The first user to explore a named area (parks, landmarks, neighborhoods, POIs) gets a permanent "discovered by" tag visible to others
- This is historical credit — it can never be taken away
- Visible as a subtle label when viewing the area
- Granularity: named areas only (not raw grid cells) — meaningful geographic features

*Active claim (contestable):*
- Any user can claim a territory by being physically present
- The world is divided into a grid of fixed-size cells (~50m x 50m) — each cell is independently claimable
- Named places (parks, landmarks, POIs) are special high-value claims on top of the grid
- To take over someone else's active claim, you must physically visit AND complete a challenge
- Initial challenge type: simple check-in (confirm presence); future: auto-generated challenges (photo tasks, quizzes about the area)
- Simply walking through is not enough to steal — you must actively contest it
- Holding an active claim gives:
  - Passive XP trickle over time while you hold it (capped per cell to prevent XP farming)
  - Your name/avatar displayed on that area of the map, visible to anyone who visits
- Active claims have no expiration — you hold it until someone contests and wins it
- Allies can see each other's claimed territories on the map
- XP multipliers for hard-to-reach or remote places; bonus XP when exploring far from the user's home area

### 2. Map

- Full-screen standard map (not satellite) with realistic elevation
- Supports full globe zoom-out (3D globe view)
- Custom floating overlay controls (profile, layers, create post, create place, locate user)
- All content types rendered as map annotations/overlays on top of the fog layer
- MapKit with custom annotations and geofences
- Fog of war rendered as the topmost visual layer — content beneath fog is hidden until explored
- Community heatmap layer: anonymized aggregate of most-explored areas across all users
- "Unexplored nearby" suggestions: hints on the map edge or in a discovery panel showing interesting unexplored areas close to the user

### 3. Badges

- Badges are collectible achievements tied to geographic zones
- Each badge has a title, description, category, rarity tier, and one or more tasks to complete
- Badge zones can be **circles** (center + radius) or **polygons** (array of coordinates)
- Zones rendered on map as semi-transparent colored overlays with stroke
- Pulsing annotation at zone centroid
- Badge zones in unexplored (fogged) areas are hidden — the user must explore the area first to discover them
- Category colors: landmark = orange, nature = green, culture = purple, food = red, hidden = blue
- Collected badges show green fill + checkmark
- Tap a badge zone to open its detail sheet with progress bar, task list, and collect button
- Badge is collectible only after all tasks are completed

**Badge task types:**
- Visit location
- Take photo
- Scan (QR code)
- Quiz

**Badge categories:** landmark, nature, culture, food, hidden

**Badge rarity tiers:**
- Common — basic exploration achievements
- Rare — requires more effort or specific conditions
- Epic — significant accomplishments, hard-to-reach locations
- Legendary — exceptional feats, one-of-a-kind locations

Rarity is **fixed per badge based on location and difficulty** — not random. A "Golden Gate Bridge" badge is always Epic for every user. Rarity affects XP reward, visual flair (glow, animation), and display in collection.

**Special editions:**
- Time-limited badge runs tied to events (e.g. "Winter Olympics 2026", "Sakura Season Tokyo", "Day of the Dead Mexico City")
- Each special edition has a **capped supply** — once all copies are minted, no more can be collected
- Within a special edition, multiple rarity tiers exist with their own sub-caps:
  - Example: "Winter Olympics 2026 — Chamonix" edition: 10,000 Common, 2,500 Rare, 500 Epic, 50 Legendary
  - Rarity is assigned by collection order or random roll at mint time (configurable per edition)
- Once the special edition supply is exhausted, the badge reverts to its **standard permanent version** (always available, standard rarity, no cap)
- Special edition NFTs are visually distinct (unique artwork, border, animation) and marked as limited edition in metadata
- Special editions appear on the map during their event window only — standard badges remain after the event ends
- Collectors can see edition number (e.g. "#237 of 500 Epic") on their NFT

### 4. Places

- Users can discover places (POIs) and create their own
- Place sources: Apple MapKit POIs, Google (future), user-created, backend (future)
- Search powered by Apple MKLocalSearch, behind an abstraction layer for future swap
- Places in unexplored areas are not visible until the user explores nearby

**Place visibility levels:**
- **Public** — visible to everyone on the map (within explored areas)
- **Private** — only visible to the creator
- **Unlisted** — visible to creator + users in shared list; can be shared further by those with access
- **Proximity-only** — discoverable when nearby (within configurable radius); can be saved to collections but cannot be shared

- Users can create places with name, description, category, and visibility settings
- Proximity-only places have a configurable discovery radius

### 5. Guestbook (POI Stamps)

Every POI has a guestbook — a permanent, visual record of everyone who has been there. When a user visits a place, they can leave a stamp: a personal mark proving they were there.

**What a stamp contains:**
- User's custom stamp image (uploaded or designed personal logo/mark)
- Avatar / profile picture
- Short text message (max 280 characters, like signing a guestbook)
- Date of visit
- User's level and title at time of visit

**Display:**
- Stamps are shown as a visual wall/collage at each POI — overlapping stamps like a real guestbook page or passport stamps
- Opening a place detail shows the guestbook wall with all stamps left there
- The more visitors a place has, the more layered and rich the wall becomes
- For popular POIs with many stamps: show recent stamps + ally stamps prioritized; older stamps accessible by scrolling

**Stamping rules:**
- User must be physically present at the POI to stamp
- One stamp per visit — to stamp again, the user must travel at least 5 km away from the POI and return (distance-only, no time cooldown)
- This prevents spam and ensures each stamp represents a genuine separate visit
- Stamps are permanent and cannot be deleted by others
- Own stamps: users can hide their own stamps (not fully delete — preserved for data integrity)
- Stamping a POI grants XP

**Stamp moderation:**
- Blocked users: their stamps are hidden from you only (personal block)
- Banned users: their stamps are removed for everyone (admin action)

**Stamp design:**
- Users create or upload their personal stamp during onboarding or in profile settings
- The stamp is their signature mark — used at every POI they visit
- Future: unlock stamp frames, effects, or styles through leveling/achievements

### 6. Place Collections

- Users can create named collections (lists) of places
- Collections can contain a mix of user-created places and discovered POIs
- Add/remove places from collections
- Each collection has a name, optional description, and belongs to an owner

### 7. Posts

- Users can create geotagged posts at their current location
- Posts appear on the map and in a horizontally-scrollable feed overlay at the bottom
- Post content: text, photo URLs, optional video URL (max 60 seconds)
- Reactions (emoji) and text comments on posts
- Each post tracks sync state: local, syncing, synced, failed
- Posts work fully offline — queued for sync when connectivity returns
- Posts and comments in unexplored (fogged) areas are hidden — fog-gated visibility

**Post types:**
- **Ephemeral posts** — disappear after 24 hours (default, free)
- **Permanent posts** — persist forever; cost in-app currency to create

**Post audience:**
- Configurable per post: allies only, everyone (public), or private
- Audience setting chosen at creation time

**Post editing:**
- Posts can be deleted by the author at any time
- 5-minute edit window after creation for text corrections
- No editing after the window closes

**Media in posts:**
- Photos and videos uploaded to cloud storage (CloudKit/S3)
- Video maximum duration: 60 seconds
- Media is available to other users based on post audience settings

### 8. Photos & Media

- On app open, detect new photos in the user's photo library taken near tracked locations
- Detection scans photos taken since the last app open, with a cap of 30 days back
- Detection uses GPS coordinates + timestamp matching
- Present a popup showing detected photos as a selectable thumbnail grid
- Selected photos and videos are added to the map as thumbnail annotations
- Tap a photo/video annotation to see full detail (preview, date, location, sync state)
- Visibility is configurable per media item (public, allies-only, private)
- Users can remove their own media from the map at any time
- Media uploaded to cloud storage (CloudKit/S3) for sharing with other users

### 9. Map Layers

- Manual toggle for each content layer:
  - Fog of war
  - Ally explored areas
  - Community heatmap
  - Badges
  - Photos
  - Posts
  - User places
  - Points of interest
  - Exploration routes
- Toggle panel accessible from floating overlay button
- Future: context-inferred layer visibility

### 10. Location Tracking

- Background location via significant location changes (battery-friendly)
- Location data stored as history records with source, accuracy, and timestamp
- Every location record contributes to fog-of-war reveal
- Location provider is abstracted — future sources: Strava activity GPS tracks, HealthKit workout routes
- Location aggregator combines multiple providers into a unified history stream
- History queries: "was user within X meters of coordinate Y in last Z hours?"

### 11. XP and Leveling

- Users earn XP for actions:
  - Exploring new area (XP per km² — exploration-heavy weighting, this is the primary XP source)
  - Collecting badges (XP scales with rarity: common < rare < epic < legendary)
  - Creating posts
  - Discovering places
  - Stamping POI guestbooks
  - Completing challenges
  - Holding territory claims (passive XP trickle, capped per cell)
- XP accumulates into levels with named titles:
  - Scout, Pathfinder, Explorer, Trailblazer, Cartographer, Wayfarer, Pioneer, Legend (and more)
- **No maximum level** — levels continue indefinitely with increasing XP requirements
- Level displayed on profile and visible to allies
- Leveling up unlocks cosmetic and functional rewards

### 12. Unlockables

Earned through leveling up, completing challenges, or collecting specific badges.

**Cosmetic:**
- Map themes (dark mode, parchment, terrain styles)
- Custom fog colors (choose the tint of your revealed area)
- Custom fog styles (mist, parchment overlay, terrain tints)
- Avatar frames and profile flair
- Badge display effects (glow, shimmer)
- Stamp frames, effects, and styles

**Functional:**
- Larger fog reveal radius
- Additional map layers or data overlays
- Extended offline cache range
- Expanded ally limit (soft limit increases with level)

### 13. Challenges

**Weekly/seasonal challenges:**
- Seasonal events are curated by the Jizo team with themed badges and bonus XP
- Weekly challenges are auto-generated from templates (e.g. "explore 5 km² this week", "visit 3 parks", "collect 2 rare badges")
- Time-limited — miss it and wait for the next cycle

**Community challenges:**
- Users can create ally-group challenges visible only to their ally group
- Collaborative goals within the group: "together explore all of Golden Gate Park by Saturday"
- Progress bar visible to all participants in the group
- Group rewards unlocked when the goal is met

### 14. Exploration Routes

- Curated official routes: guided paths through interesting areas with waypoints and descriptions
- User-created routes: users can trace a path, add waypoints, name it, and share it
- Routes are **fully visible even in fogged areas** — they serve as guides to encourage exploration of new territory
- Routes visible as a dashed line on the map with start/end markers
- Following a route grants bonus XP
- "Following" is detected by staying within a 50-meter corridor of the route line — GPS tracking checks proximity to the route path
- Routes can be saved to collections

### 15. Allies and Social

- **No feed** — all social content is discovered spatially on the map
- Allies are the core social unit (like AoE allies sharing line of sight)

**Social model:**
- One-way follow system (like Twitter/Instagram) — you can follow anyone
- Mutual follow creates an ally bond (shared fog of war vision requires mutual follow)
- Following someone lets you see their public content on the map
- Ally bond (mutual follow) additionally shares fog of war vision

**Ally limits:**
- Soft limit on number of allies (e.g. 50 initial)
- When approaching the limit, a warning is shown but the user can exceed it by a small buffer (+5)
- Hard block at the buffer limit — must level up or remove existing allies
- Expandable through leveling up (unlockable increased ally slots)

**Finding allies:**
- Username search
- QR code scan (in person) — static QR encoding the username; user can view/share their QR from profile
- Phone contacts import
- Shareable invite link (iMessage, WhatsApp, etc.) — single-use links; each link works once, user generates a new link per invite

**Ally features:**
- Shared fog of war vision (mutual follows only)
- See ally posts, places, photos, and guestbook stamps within revealed areas
- View ally exploration stats and level
- Allies list in profile: manage, add, remove

**Blocking:**
- Blocking a user hides everything: their posts, places, stamps, explored areas, claims — completely invisible to you
- Blocked users cannot follow you or see your content

**Exploration privacy:**
- Explored areas visible to allies only — not public by default
- Territory claims ("discovered by") are public

### 16. Leaderboards

- Multiple leaderboard categories:
  - Total area explored (km²)
  - Badges collected
  - Places stamped
  - Countries/regions visited
  - Composite "Explorer Score" (weighted combination of all metrics)
- Leaderboard scopes: global, allies-only, regional
- Regional leaderboards are city-level, determined by reverse geocoding the user's most-explored area
- Time periods: all-time, monthly, weekly

### 17. External Sharing

- Generate a styled share card image for achievements (badge earned, milestone reached, area explored)
- Deep link included — opens Jizo to that badge, place, or area
- Shareable to any app via iOS share sheet

### 18. Notifications

- Minimal push notifications, not spammy:
  - Badge nearby (within 1 km) when the user is walking/exploring
  - Milestone achievements (new level, area milestone, first country)
- No social notifications (no "X reacted to your post") — discovery happens on the map

### 19. Content Moderation

- On-device content classification using Apple's NaturalLanguage framework for text sentiment/toxicity detection
- Flagged content held for manual review before becoming visible
- Users can report posts, places, and other users
- Users can block other users (hides all their content — see Blocking under Allies)
- Manual review queue for flagged and reported content

### 20. User Profile

- Display name, username, avatar placeholder, member-since date
- Custom stamp image (personal logo/mark used at guestbooks)
- Current level and XP progress bar
- Stats: total area explored, badges collected, places stamped, posts created, places created, photos added
- Exploration summary (most explored cities/regions)
- Badge collection view (grid grouped by category, filterable by rarity)
- Stamp history: list of all POIs the user has stamped
- Allies list: see current allies, add/remove allies, view each ally's exploration stats
- Unlockables inventory: equipped cosmetics, earned items
- Personal QR code for ally discovery
- Sign out
- Delete account

### 21. Onboarding

- Guided walkthrough on first launch:
  1. Explain the fog of war — "the world is hidden, go explore it"
  2. First steps — walk outside and watch the fog clear
  3. Discover your first badge
  4. Create your personal stamp
  5. Add an ally — show the shared vision mechanic
  6. Overview of XP, levels, and challenges
- Progressive disclosure — don't overwhelm, reveal features as the user naturally encounters them

### 22. Authentication

- Sign in with Apple (ASAuthorizationAppleIDProvider)
- One-tap sign in on first launch; token refresh on subsequent launches
- User identity linked to Apple ID — no passwords to manage
- Protocol-based authentication layer for potential future providers
- Session persistence via Keychain
- Automatic re-authentication on app launch

### 23. Offline Support

- Auto-cache nearby content (badges, places, posts) within 25 km radius
- Re-fetch on significant movement (>1km)
- Offline action queue: user actions (create post, create place, etc.) saved locally with pending sync entries
- Sync service monitors connectivity via NWPathMonitor
- On connectivity restored: flush queue FIFO with exponential backoff (1s, 2s, 4s, 8s, 16s), max 5 retries per item
- Failed items after max retries: kept in queue, user can manually retry from a sync status indicator
- Cached entities stored as JSON blobs in SwiftData
- Fog-of-war exploration data stored locally — works fully offline

### 24. In-App Currency

- Earned through exploration, challenges, and milestones
- Spent on: permanent posts, future cosmetic items
- Cannot be purchased with real money (for now — potential future IAP)
- Displayed in profile and on post creation screen

### 25. Account Management

- Account deletion with 30-day grace period
- User requests deletion from profile settings
- Account is immediately deactivated (hidden from other users, cannot sign in)
- After 30 days, all user data is permanently purged (posts, stamps, places, exploration data, profile)
- User can cancel deletion and reactivate within the 30-day window by signing in again
- Required for Apple App Store compliance

### 26. Badge NFTs (Solana Compressed NFTs)

Collected badges are minted as NFTs on the Solana blockchain using Compressed NFTs (cNFTs). This gives users verifiable, ownable digital proof of their exploration achievements. The blockchain layer is invisible to casual users — no crypto knowledge required.

**Chain:** Solana (Compressed NFTs via Metaplex Bubblegum)
- cNFTs use Merkle tree state compression — 100K mints cost under $5 in gas
- Sub-second finality (~400ms)
- Proof of Stake (low energy)

**User experience:**
- When a user collects a badge, a cNFT is minted automatically in the background
- The user sees "Badge Collected!" — no blockchain terminology in the default UI
- An optional "View on blockchain" detail shows the NFT: on-chain proof, Solana explorer link, ownership history
- Power users can export NFTs to an external Solana wallet (Phantom, Backpack, etc.) from profile settings
- Users who don't care about NFTs never see or interact with the blockchain layer

**Wallet strategy:**
- Embedded wallet created automatically on account creation via Openfort Swift SDK (or Crossmint API)
- Wallet is tied to the user's Apple ID sign-in — no seed phrases, no wallet setup
- Openfort handles gas sponsorship (user never pays gas fees)
- Optional: connect an external Solana wallet to transfer/export NFTs

**NFT metadata (stored on-chain + IPFS/Arweave):**
- Badge title and description
- Category and rarity tier
- GPS coordinates of collection (proof of location)
- Timestamp of collection
- Badge artwork (generated or curated per badge)
- User's level and title at time of collection
- Unique serial number (e.g. "Explorer #4,217 to collect this badge")

**Minting flow:**
1. User completes all badge tasks and taps "Collect"
2. App sends collection request to Jizo backend
3. Backend calls Metaplex Bubblegum program (or Crossmint API) to mint cNFT
4. cNFT is minted to the user's embedded Solana wallet
5. Metadata (JSON) is uploaded to IPFS/Arweave for permanence
6. App confirms collection and displays the badge with an optional NFT indicator
7. If minting fails (network issue), badge is still collected locally and mint is queued for retry

**Rarity and uniqueness:**
- Each badge NFT has a unique serial number based on collection order
- Rarity tier (Common, Rare, Epic, Legendary) is encoded in NFT attributes
- Standard badges: unlimited supply, fixed rarity per location
- Special edition badges: capped supply with multiple rarity tiers and sub-caps (e.g. 500 Epic, 50 Legendary)
- Once a special edition's supply is exhausted, only the standard version remains mintable
- Special edition NFTs have distinct artwork and are marked as limited edition in on-chain metadata
- First explorer of a named area receives a special "Discovery Edition" NFT variant

**Secondary marketplace (future):**
- Badge NFTs are standard Metaplex cNFTs — tradeable on Magic Eden, Tensor, and other Solana marketplaces
- Jizo does not take royalties initially; potential future creator royalty (2-5%) on secondary sales
- Trading and sales happen externally — the app links to marketplaces but does not process payments
- Per Apple's post-May 2025 rules: external payment links are allowed in the U.S. App Store; NFT ownership does not gate in-app features

**Infrastructure:**
- Solana RPC via Helius (cNFT indexing and DAS API for reading NFT data)
- Metaplex Bubblegum program for minting
- Openfort Swift SDK for embedded wallets and gas sponsorship
- IPFS (via Pinata or nft.storage) or Arweave for metadata permanence
- Backend minting service: Node.js/TypeScript service calling Bubblegum — no blockchain code in the iOS app

**Cost estimate (at scale):**
- 100K mints/month: ~$4 gas + ~$80 one-time Merkle tree setup (holds 1M+ leaves)
- Metadata storage (IPFS/Arweave): ~$5-20/month
- Openfort/Crossmint wallet infrastructure: varies by plan
- Total self-managed: ~$50-100/month for 100K mints

**Apple App Store compliance:**
- Badges are free to collect — no purchase involved, no commission owed
- NFT ownership does not unlock additional app features (badges work the same with or without the NFT layer)
- External marketplace links allowed in U.S. App Store (post-May 2025 Epic v. Apple ruling)
- Other regions: no marketplace links, but minting free collectibles is permitted everywhere

### 27. Accessibility

- Dynamic Type support throughout the app (text scales with system settings)
- VoiceOver and colorblind-safe modes deferred to future release
- All interactive elements meet minimum tap target size (44pt)

---

## Architecture

### Navigation
- Full-screen map as the primary view
- All detail views presented as sheets/overlays from the map
- No tab bar or navigation stack — map is always visible

### Data Flow
- Repository protocol pattern for all entity types (badges, posts, places, users, collections)
- Mock implementations loading from bundled JSON for development
- SwiftData for local persistence and offline cache

### Media Storage
- Photos and videos uploaded to cloud storage (CloudKit or S3)
- Local thumbnails cached for offline viewing
- Full-resolution media fetched on demand
- Upload queue integrated with offline sync service

### Blockchain Layer
- Minting handled entirely server-side (Node.js/TypeScript backend service)
- iOS app communicates with Jizo backend API — no Solana SDK in the app binary
- Openfort Swift SDK embedded in app for wallet creation and management only
- Helius RPC for Solana cNFT indexing and read queries (DAS API)
- Metaplex Bubblegum program for cNFT minting on Solana
- IPFS/Arweave for permanent NFT metadata storage

### Dependency Injection
- Single `AppContainer` object holding all repositories and services
- Injected via SwiftUI `.environment()` at the app root
- `@Observable` for reactive state throughout

### Persistence (SwiftData)
- `StoredLocationRecord` — location history entries
- `StoredPhotoEntry` — selected photo entries
- `CachedBadge`, `CachedPost`, `CachedPlace` — cached entities as JSON blobs
- `PendingSync` — offline action queue entries with retry tracking
- Fog-of-war explored regions — stored as coordinate paths or polygon geometry

---

## Permissions

| Permission | Usage |
|---|---|
| Location (when in use) | Reveal fog of war, show nearby badges and places |
| Location (always) | Continue revealing fog during background activity, track journey |
| Photo library | Detect new photos near tracked locations, display on map |
| Camera | Take photos for badge tasks, posts, stamps |
| Contacts (optional) | Find friends already on Jizo |
| Notifications (optional) | Badge proximity alerts, milestone achievements |

---

## Monetization

- To be decided after product-market fit
- No ads
- Architecture supports future cosmetic IAP (map themes, fog colors, avatar items, profile flair)
- In-app currency initially earned only (no purchase) — potential future IAP

---

## Future / Deferred

- HologramKit holographic card design for collected badges (custom art per badge)
- Google Places integration (behind existing abstraction)
- Backend API integration (behind existing repository protocols)
- Strava location provider (import activity GPS tracks — retroactively reveal fog for past activities)
- HealthKit location provider (import workout routes — retroactively reveal fog)
- Context-inferred map layer visibility (auto-show/hide based on activity)
- Ally real-time location sharing (opt-in live position on map, like AoE unit visibility)
- Time-lapse replay of exploration history
- Auto-generated claim challenges (photo tasks, quizzes about the area)
- Route ratings and reviews
- Apple Watch companion app
- Home screen widgets (exploration stats, challenge progress)
- VoiceOver full support and colorblind-safe palettes
- Additional authentication providers (Google, etc.)
- Additional languages beyond English and Spanish
- NFT secondary marketplace royalties (2-5% creator fee on trades)
- Limited-edition seasonal badge NFTs with fixed supply caps
- NFT badge artwork: curated/generated unique art per badge
- External wallet connection UI (Phantom, Backpack) for NFT export
- NFT collection gallery view (on-chain badges with rarity filters)
