# Contracts — API Shapes, DB Schemas, Shared Types

This document defines the data contracts between the iOS app, backend services, and persistence layer.

**Naming convention:**
- API JSON fields & DB columns: `snake_case`
- iOS Swift properties & enum cases: `camelCase`
- iOS uses `JSONDecoder.keyDecodingStrategy = .convertFromSnakeCase` to bridge

---

## Shared Enums & Types

Each enum shows the **wire format** (snake_case, used in API JSON and DB) and the **Swift case** (camelCase, used in iOS code).

### BadgeCategory
| Wire (snake_case) | Swift (camelCase) |
|---|---|
| `landmark` | `.landmark` |
| `nature` | `.nature` |
| `culture` | `.culture` |
| `food` | `.food` |
| `hidden` | `.hidden` |

### BadgeRarity
| Wire | Swift |
|---|---|
| `common` | `.common` |
| `rare` | `.rare` |
| `epic` | `.epic` |
| `legendary` | `.legendary` |

### BadgeTaskType
| Wire | Swift |
|---|---|
| `visit` | `.visit` |
| `photo` | `.photo` |
| `scan` | `.scan` |
| `quiz` | `.quiz` |

### PlaceVisibility
| Wire | Swift |
|---|---|
| `public` | `.public` |
| `private` | `.private` |
| `unlisted` | `.unlisted` |
| `proximity_only` | `.proximityOnly` |

### PostAudience
| Wire | Swift |
|---|---|
| `public` | `.public` |
| `allies_only` | `.alliesOnly` |
| `private` | `.private` |

### PostType
| Wire | Swift |
|---|---|
| `ephemeral` | `.ephemeral` |
| `permanent` | `.permanent` |

### MediaVisibility
| Wire | Swift |
|---|---|
| `public` | `.public` |
| `allies_only` | `.alliesOnly` |
| `private` | `.private` |

### SyncState
| Wire | Swift |
|---|---|
| `local` | `.local` |
| `syncing` | `.syncing` |
| `synced` | `.synced` |
| `failed` | `.failed` |

### LocationSource
| Wire | Swift |
|---|---|
| `core_location` | `.coreLocation` |
| `strava` | `.strava` |
| `health_kit` | `.healthKit` |

### FollowStatus
| Wire | Swift |
|---|---|
| `none` | `.none` |
| `following` | `.following` |
| `followed_by` | `.followedBy` |
| `mutual` | `.mutual` |

### AccountStatus
| Wire | Swift |
|---|---|
| `active` | `.active` |
| `deactivated` | `.deactivated` |
| `pending_deletion` | `.pendingDeletion` |
| `deleted` | `.deleted` |

### ClaimType
| Wire | Swift |
|---|---|
| `first_explorer` | `.firstExplorer` |
| `active_claim` | `.activeClaim` |

### LeaderboardScope
| Wire | Swift |
|---|---|
| `global` | `.global` |
| `allies_only` | `.alliesOnly` |
| `regional` | `.regional` |

### LeaderboardPeriod
| Wire | Swift |
|---|---|
| `all_time` | `.allTime` |
| `monthly` | `.monthly` |
| `weekly` | `.weekly` |

### LeaderboardCategory
| Wire | Swift |
|---|---|
| `area_explored` | `.areaExplored` |
| `badges_collected` | `.badgesCollected` |
| `places_stamped` | `.placesStamped` |
| `countries_visited` | `.countriesVisited` |
| `explorer_score` | `.explorerScore` |

### ChallengeType
| Wire | Swift |
|---|---|
| `weekly` | `.weekly` |
| `seasonal` | `.seasonal` |
| `community` | `.community` |

### UnlockableType
| Wire | Swift |
|---|---|
| `cosmetic` | `.cosmetic` |
| `functional` | `.functional` |

### PlaceSource
| Wire | Swift |
|---|---|
| `apple_mapkit` | `.appleMapkit` |
| `google_places` | `.googlePlaces` |
| `user_created` | `.userCreated` |
| `backend` | `.backend` |

### MediaType
| Wire | Swift |
|---|---|
| `photo` | `.photo` |
| `video` | `.video` |

---

## Domain Models (iOS SwiftData)

All Swift models use **camelCase** properties. `CodingKeys` or `.convertFromSnakeCase` handles API mapping.

### User
```swift
@Model class User {
    var id: String                    // Apple ID or backend UUID
    var appleUserID: String
    var username: String
    var displayName: String
    var avatarURL: String?
    var stampImageURL: String?        // Custom guestbook stamp
    var level: Int
    var currentXP: Int
    var xpToNextLevel: Int
    var title: String                 // "Scout", "Pathfinder", etc.
    var currency: Int                 // In-app currency balance
    var memberSince: Date
    var accountStatus: AccountStatus
    var deletionRequestedAt: Date?
    var solanaWalletAddress: String?  // Openfort embedded wallet
    var allyLimit: Int               // Current max allies (expandable)
    var createdAt: Date
    var updatedAt: Date
}
```

### ExploredRegion
```swift
@Model class ExploredRegion {
    var id: String
    var userID: String
    var polygonCoordinates: Data      // Encoded [CLLocationCoordinate2D]
    var areaKm2: Double
    var exploredAt: Date
    var source: LocationSource
}
```

### LocationRecord
```swift
@Model class LocationRecord {
    var id: String
    var latitude: Double
    var longitude: Double
    var accuracy: Double              // meters
    var altitude: Double?
    var speed: Double?                // m/s — used for reveal radius scaling
    var source: LocationSource
    var timestamp: Date
}
```

### Badge
```swift
@Model class Badge {
    var id: String
    var title: String
    var descriptionText: String
    var category: BadgeCategory
    var rarity: BadgeRarity
    var xpReward: Int
    var tasks: [BadgeTask]            // Encoded JSON
    var zoneType: ZoneType            // circle or polygon
    var zoneCenterLat: Double?
    var zoneCenterLng: Double?
    var zoneRadius: Double?           // meters (for circle zones)
    var zonePolygon: Data?            // Encoded [CLLocationCoordinate2D]
    var isSpecialEdition: Bool
    var editionName: String?
    var editionSupplyCap: Int?
    var editionMintedCount: Int?
    var editionStartDate: Date?
    var editionEndDate: Date?
    var artworkURL: String
    var createdAt: Date
}
```

### BadgeTask
```swift
struct BadgeTask: Codable {
    var id: String
    var type: BadgeTaskType
    var title: String
    var descriptionText: String
    var isCompleted: Bool
    var completedAt: Date?
}
```

### CollectedBadge
```swift
@Model class CollectedBadge {
    var id: String
    var badgeID: String
    var userID: String
    var collectedAt: Date
    var collectionLatitude: Double
    var collectionLongitude: Double
    var userLevelAtCollection: Int
    var userTitleAtCollection: String
    var serialNumber: Int             // e.g. "Explorer #4,217"
    var nftMintAddress: String?       // Solana cNFT address (nil if mint pending)
    var nftMintStatus: SyncState
    var isSpecialEdition: Bool
    var editionNumber: Int?           // e.g. "#237 of 500"
}
```

### Place
```swift
@Model class Place {
    var id: String
    var name: String
    var descriptionText: String?
    var category: String
    var latitude: Double
    var longitude: Double
    var visibility: PlaceVisibility
    var discoveryRadius: Double?      // meters (for proximityOnly)
    var creatorID: String?            // nil for third-party / backend places
    var source: PlaceSource           // .appleMapkit | .googlePlaces | .userCreated | .backend
    var externalProvider: String?     // "apple_mapkit" | "google_places" — nil for user/backend
    var externalID: String?           // Provider's unique ID (MKMapItem ID, Google Place ID)
    var syncState: SyncState
    var createdAt: Date
    var updatedAt: Date
}
```

### GuestbookStamp
```swift
@Model class GuestbookStamp {
    var id: String
    var placeID: String
    var userID: String
    var stampImageURL: String
    var avatarURL: String?
    var message: String?              // max 280 chars
    var userLevel: Int
    var userTitle: String
    var visitDate: Date
    var isHidden: Bool                // User can hide own stamps
    var syncState: SyncState
}
```

### Post
```swift
@Model class Post {
    var id: String
    var authorID: String
    var text: String
    var photoURLs: [String]           // Encoded JSON
    var videoURL: String?
    var latitude: Double
    var longitude: Double
    var postType: PostType
    var audience: PostAudience
    var expiresAt: Date?              // 24h from creation for ephemeral
    var currencyCost: Int             // 0 for ephemeral
    var editWindowClosesAt: Date?     // 5 min from creation
    var syncState: SyncState
    var createdAt: Date
    var updatedAt: Date
}
```

### Reaction
```swift
@Model class Reaction {
    var id: String
    var postID: String
    var userID: String
    var emoji: String
    var createdAt: Date
}
```

### Comment
```swift
@Model class Comment {
    var id: String
    var postID: String
    var authorID: String
    var text: String
    var syncState: SyncState
    var createdAt: Date
}
```

### PlaceCollection
```swift
@Model class PlaceCollection {
    var id: String
    var name: String
    var descriptionText: String?
    var ownerID: String
    var placeIDs: [String]            // Encoded JSON
    var createdAt: Date
    var updatedAt: Date
}
```

### Follow
```swift
@Model class Follow {
    var id: String
    var followerID: String
    var followeeID: String
    var createdAt: Date
}
```

### TerritoryCell
```swift
@Model class TerritoryCell {
    var id: String                    // H3 cell identifier
    var gridX: Int
    var gridY: Int
    var claimedByUserID: String?
    var claimedAt: Date?
    var xpAccumulated: Double         // Passive XP trickle, capped
    var xpCap: Double
}
```

### FirstExplorerClaim
```swift
@Model class FirstExplorerClaim {
    var id: String
    var placeID: String
    var userID: String
    var claimedAt: Date
}
```

### ExplorationRoute
```swift
@Model class ExplorationRoute {
    var id: String
    var name: String
    var descriptionText: String?
    var creatorID: String?            // nil for official curated routes
    var isOfficial: Bool
    var waypoints: Data               // Encoded [Waypoint]
    var pathCoordinates: Data         // Encoded [CLLocationCoordinate2D]
    var corridorRadius: Double        // meters (default 50m for "following" detection)
    var bonusXP: Int
    var createdAt: Date
}
```

### Challenge
```swift
@Model class Challenge {
    var id: String
    var type: ChallengeType
    var title: String
    var descriptionText: String
    var targetValue: Double           // e.g. 5.0 km², 3 parks
    var currentProgress: Double
    var bonusXP: Int
    var startsAt: Date
    var endsAt: Date
    var creatorID: String?            // nil for system-generated
    var allyGroupID: String?          // For community challenges
    var isCompleted: Bool
}
```

### Unlockable
```swift
@Model class Unlockable {
    var id: String
    var name: String
    var descriptionText: String
    var type: UnlockableType
    var subtype: String               // "fogStyle", "mapTheme", "revealRadius", etc.
    var requiredLevel: Int?
    var requiredBadgeID: String?
    var isUnlocked: Bool
    var isEquipped: Bool
    var metadata: Data?               // Type-specific config JSON
}
```

### PendingSync
```swift
@Model class PendingSync {
    var id: String
    var entityType: String            // "post", "place", "stamp", etc.
    var entityID: String
    var action: String                // "create", "update", "delete"
    var payload: Data                 // JSON blob of the action
    var retryCount: Int
    var maxRetries: Int               // 5
    var nextRetryAt: Date?
    var createdAt: Date
}
```

### MediaEntry
```swift
@Model class MediaEntry {
    var id: String
    var localAssetID: String          // PHAsset identifier
    var mediaType: MediaType          // .photo | .video
    var latitude: Double
    var longitude: Double
    var capturedAt: Date
    var durationSeconds: Double?      // Video duration (nil for photos)
    var visibility: MediaVisibility
    var thumbnailURL: String?
    var fullResolutionURL: String?    // Cloud storage URL
    var syncState: SyncState
    var addedAt: Date
}
```

---

## API Endpoints

Base URL: `https://api.jizo.app/v1`

Auth: All endpoints require `Authorization: Bearer <jwt>` header unless noted.

All JSON request/response fields use **snake_case**.

### Auth

| Method | Path | Description |
|---|---|---|
| POST | `/auth/apple` | Exchange Apple ID token for Jizo JWT |
| POST | `/auth/refresh` | Refresh expired JWT |
| DELETE | `/auth/session` | Sign out (invalidate token) |

#### POST /auth/apple
```json
// Request
{
  "identity_token": "string",
  "authorization_code": "string",
  "full_name": "string?",
  "email": "string?"
}

// Response 200
{
  "access_token": "string",
  "refresh_token": "string",
  "user": User,
  "is_new_user": true
}
```

### Users

| Method | Path | Description |
|---|---|---|
| GET | `/users/me` | Get current user profile |
| PATCH | `/users/me` | Update profile |
| DELETE | `/users/me` | Request account deletion (30-day grace) |
| POST | `/users/me/reactivate` | Cancel deletion within grace period |
| GET | `/users/:id` | Get public user profile |
| GET | `/users/search?q=` | Search users by username |

#### PATCH /users/me
```json
// Request
{
  "display_name": "string?",
  "username": "string?",
  "avatar_url": "string?",
  "stamp_image_url": "string?"
}

// Response 200
User
```

#### GET /users/me (Response shape)
```json
{
  "id": "uuid",
  "apple_user_id": "string",
  "username": "string",
  "display_name": "string",
  "avatar_url": "string?",
  "stamp_image_url": "string?",
  "level": 12,
  "current_xp": 4500,
  "xp_to_next_level": 6000,
  "title": "Explorer",
  "currency": 350,
  "member_since": "2026-01-01T00:00:00Z",
  "account_status": "active",
  "solana_wallet_address": "string?",
  "ally_limit": 50,
  "created_at": "2026-01-01T00:00:00Z",
  "updated_at": "2026-02-20T10:00:00Z"
}
```

### Social / Follows

| Method | Path | Description |
|---|---|---|
| POST | `/follows` | Follow a user |
| DELETE | `/follows/:followee_id` | Unfollow a user |
| GET | `/follows/followers` | List my followers |
| GET | `/follows/following` | List who I follow |
| GET | `/follows/allies` | List mutual follows (allies) |
| POST | `/blocks` | Block a user |
| DELETE | `/blocks/:user_id` | Unblock a user |
| GET | `/blocks` | List blocked users |

#### POST /follows
```json
// Request
{ "followee_id": "string" }

// Response 200
{ "follow_status": "following | mutual" }
```

### Exploration

| Method | Path | Description |
|---|---|---|
| POST | `/exploration/sync` | Upload explored region polygons |
| GET | `/exploration/allies` | Get ally explored regions (for shared vision) |
| GET | `/exploration/stats` | Get exploration stats (area, countries, etc.) |
| GET | `/exploration/heatmap?bounds=` | Get community heatmap data for map bounds |

#### POST /exploration/sync
```json
// Request
{
  "regions": [
    {
      "id": "string",
      "polygon_coordinates": [[lat, lng], ...],
      "area_km2": 0.5,
      "explored_at": "2026-01-15T10:30:00Z",
      "source": "core_location"
    }
  ]
}

// Response 200
{ "synced_count": 5 }
```

### Badges

| Method | Path | Description |
|---|---|---|
| GET | `/badges?bounds=` | Get badges within map bounds |
| GET | `/badges/:id` | Get badge detail |
| POST | `/badges/:id/collect` | Collect a badge (triggers mint) |
| GET | `/badges/collected` | List user's collected badges |
| GET | `/badges/editions/active` | List active special editions |

#### POST /badges/:id/collect
```json
// Request
{
  "latitude": 37.7749,
  "longitude": -122.4194,
  "completed_tasks": ["task-id-1", "task-id-2"],
  "photo_proof_urls": ["string?"],
  "quiz_answers": [{ "task_id": "string", "answer": "string" }]
}

// Response 200
{
  "collected_badge": CollectedBadge,
  "xp_awarded": 500,
  "nft_mint_status": "pending",
  "new_level": 5,
  "new_title": "Pathfinder"
}
```

### Places

| Method | Path | Description |
|---|---|---|
| GET | `/places?bounds=` | Get places within map bounds (our DB only — third-party queried client-side) |
| GET | `/places/:id` | Get place detail |
| POST | `/places` | Create a user place |
| POST | `/places/resolve` | Resolve a third-party POI to a shadow record (create-if-not-exists) |
| PATCH | `/places/:id` | Update own place |
| DELETE | `/places/:id` | Delete own place |
| GET | `/places/search?q=&lat=&lng=` | Search places by name near location |

#### POST /places (user-created)
```json
// Request
{
  "name": "string",
  "description": "string?",
  "category": "string",
  "latitude": 37.7749,
  "longitude": -122.4194,
  "visibility": "public",
  "discovery_radius": 100
}

// Response 201
Place
```

#### POST /places/resolve (third-party POI → shadow record)
Called when a user interacts with a third-party POI (stamp, claim, post, add-to-collection). Returns the existing shadow record or creates one.
```json
// Request
{
  "external_provider": "apple_mapkit",
  "external_id": "MKMapItem-abc123",
  "name": "Blue Bottle Coffee",
  "category": "cafe",
  "latitude": 37.7749,
  "longitude": -122.4194
}

// Response 200 (existing) or 201 (created)
Place
```

### Guestbook

| Method | Path | Description |
|---|---|---|
| GET | `/places/:id/stamps` | Get guestbook stamps for a place |
| POST | `/places/:id/stamps` | Leave a stamp |
| PATCH | `/stamps/:id/hide` | Hide own stamp |

#### POST /places/:id/stamps
```json
// Request
{
  "stamp_image_url": "string",
  "message": "string?",
  "latitude": 37.7749,
  "longitude": -122.4194
}

// Response 201
{
  "stamp": GuestbookStamp,
  "xp_awarded": 50
}
```

### Posts

| Method | Path | Description |
|---|---|---|
| GET | `/posts?bounds=` | Get posts within map bounds |
| GET | `/posts/:id` | Get post detail with reactions/comments |
| POST | `/posts` | Create a post |
| PATCH | `/posts/:id` | Edit post (within 5-min window) |
| DELETE | `/posts/:id` | Delete own post |
| POST | `/posts/:id/reactions` | Add reaction |
| DELETE | `/posts/:id/reactions` | Remove reaction |
| GET | `/posts/:id/comments` | List comments |
| POST | `/posts/:id/comments` | Add comment |
| DELETE | `/comments/:id` | Delete own comment |

#### POST /posts
```json
// Request
{
  "text": "string",
  "photo_urls": ["string"],
  "video_url": "string?",
  "latitude": 37.7749,
  "longitude": -122.4194,
  "post_type": "ephemeral",
  "audience": "public"
}

// Response 201
{
  "post": Post,
  "currency_deducted": 0,
  "remaining_currency": 150
}
```

### Collections

| Method | Path | Description |
|---|---|---|
| GET | `/collections` | List user's collections |
| POST | `/collections` | Create collection |
| PATCH | `/collections/:id` | Update collection |
| DELETE | `/collections/:id` | Delete collection |
| POST | `/collections/:id/places` | Add place to collection |
| DELETE | `/collections/:id/places/:place_id` | Remove place |

### Territory

| Method | Path | Description |
|---|---|---|
| GET | `/territory/claims?bounds=` | Get active claims in bounds |
| POST | `/territory/claim` | Claim a cell or named place |
| POST | `/territory/contest` | Contest someone's claim |
| GET | `/territory/first-explorers?bounds=` | Get first-explorer tags in bounds |

#### POST /territory/claim
```json
// Request
{
  "cell_id": "string?",
  "place_id": "string?",
  "latitude": 37.7749,
  "longitude": -122.4194
}

// Response 200
{
  "claim": TerritoryCell | FirstExplorerClaim,
  "xp_awarded": 100
}
```

### Routes

| Method | Path | Description |
|---|---|---|
| GET | `/routes?bounds=` | Get routes within map bounds |
| GET | `/routes/:id` | Get route detail |
| POST | `/routes` | Create a route |
| DELETE | `/routes/:id` | Delete own route |
| POST | `/routes/:id/complete` | Mark route as completed (for XP) |

### Challenges

| Method | Path | Description |
|---|---|---|
| GET | `/challenges/active` | Get active challenges (weekly + seasonal) |
| GET | `/challenges/:id` | Get challenge detail |
| POST | `/challenges` | Create community challenge |
| POST | `/challenges/:id/progress` | Update challenge progress |

### Leaderboards

| Method | Path | Description |
|---|---|---|
| GET | `/leaderboards?category=&scope=&period=` | Get leaderboard |
| GET | `/leaderboards/me?category=&scope=&period=` | Get user's rank |

#### GET /leaderboards
```json
// Response 200
{
  "entries": [
    {
      "rank": 1,
      "user_id": "string",
      "username": "string",
      "display_name": "string",
      "avatar_url": "string?",
      "level": 42,
      "value": 150.5,
      "title": "Cartographer"
    }
  ],
  "user_rank": 237,
  "total_entries": 10000
}
```

### NFT / Wallet

| Method | Path | Description |
|---|---|---|
| GET | `/wallet` | Get wallet info (address, balance) |
| GET | `/wallet/nfts` | List user's badge NFTs |
| GET | `/wallet/nfts/:mint_address` | Get NFT detail |
| POST | `/wallet/export` | Initiate NFT export to external wallet |

### Media Upload

| Method | Path | Description |
|---|---|---|
| POST | `/media/upload-url` | Get presigned upload URL |
| POST | `/media/confirm` | Confirm upload completed |

#### POST /media/upload-url
```json
// Request
{
  "content_type": "image/jpeg",
  "purpose": "post | stamp | avatar | photo"
}

// Response 200
{
  "upload_url": "https://s3.../presigned",
  "public_url": "https://cdn.jizo.app/...",
  "expires_at": "2026-01-15T10:35:00Z"
}
```

### Moderation

| Method | Path | Description |
|---|---|---|
| POST | `/reports` | Report content or user |
| GET | `/moderation/queue` | Admin: get flagged content |
| POST | `/moderation/:id/action` | Admin: approve/remove/ban |

#### POST /reports
```json
// Request
{
  "target_type": "post | place | stamp | user",
  "target_id": "string",
  "reason": "spam | harassment | inappropriate | other",
  "details": "string?"
}
```

### Notifications

| Method | Path | Description |
|---|---|---|
| POST | `/devices` | Register device push token |
| DELETE | `/devices/:token` | Unregister device |
| GET | `/notifications/preferences` | Get notification preferences |
| PATCH | `/notifications/preferences` | Update preferences |

### Sharing

| Method | Path | Description |
|---|---|---|
| POST | `/share/card` | Generate share card image |
| POST | `/invites` | Generate single-use invite link |

---

## Common Response Envelope

All API responses follow this structure:

```json
// Success
{
  "data": { ... },
  "meta": {
    "page": 1,
    "per_page": 50,
    "total": 230
  }
}

// Error
{
  "error": {
    "code": "BADGE_NOT_IN_RANGE",
    "message": "You must be within the badge zone to collect it.",
    "details": { ... }
  }
}
```

## Pagination

List endpoints use cursor-based pagination:

```
GET /posts?bounds=...&cursor=abc123&limit=50
```

Response includes `meta.next_cursor` (null if no more results).

## Error Codes

| Code | HTTP | Description |
|---|---|---|
| `AUTH_INVALID_TOKEN` | 401 | Invalid or expired JWT |
| `AUTH_APPLE_FAILED` | 401 | Apple ID token verification failed |
| `USER_NOT_FOUND` | 404 | User does not exist |
| `USER_DEACTIVATED` | 403 | Account is deactivated/pending deletion |
| `BADGE_NOT_IN_RANGE` | 422 | Not within badge zone |
| `BADGE_TASKS_INCOMPLETE` | 422 | Not all tasks completed |
| `BADGE_ALREADY_COLLECTED` | 409 | Badge already collected by this user |
| `EDITION_SOLD_OUT` | 410 | Special edition supply exhausted |
| `STAMP_COOLDOWN` | 429 | Must travel 5km before re-stamping |
| `POST_EDIT_WINDOW_CLOSED` | 403 | 5-minute edit window has expired |
| `POST_INSUFFICIENT_CURRENCY` | 402 | Not enough currency for permanent post |
| `TERRITORY_MUST_CONTEST` | 422 | Cell already claimed; must use contest endpoint |
| `ALLY_LIMIT_REACHED` | 403 | Maximum ally count reached |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Server error |
