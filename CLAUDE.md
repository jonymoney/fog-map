# Jizo

Jizo is a gamified social exploration app for iOS. The world starts hidden under fog of war and reveals as the user physically moves through it — inspired by Age of Empires.

## Project Status

**Spec-only phase.** No code exists yet. All product decisions are captured in `SPEC.md`.

## Key Files

- `SPEC.md` — Complete product specification (27 features, architecture, NFT/blockchain layer)
- `specs/contracts.md` — API shapes, DB schemas, shared types
- `specs/app.md` — Screen-by-screen breakdown and component boundaries
- `specs/backend.md` — Service boundaries and data flow

## Tech Stack

| Layer | Technology | Rationale |
|---|---|---|
| Platform | iOS 26+, SwiftUI, MapKit | Native performance for map-heavy app; MapKit for fog overlay compositing |
| Persistence | SwiftData | Apple-native ORM, offline-first, integrates with SwiftUI |
| State | `@Observable` macro | Modern replacement for ObservableObject; less boilerplate, better performance |
| DI | `AppContainer` via `.environment()` | Single injection point; testable via protocol swapping |
| Auth | Sign in with Apple (ASAuthorizationAppleIDProvider) | Privacy-first, no password management, App Store requirement met |
| Blockchain | Solana Compressed NFTs (Metaplex Bubblegum) | Sub-cent minting cost at scale; sub-second finality |
| Wallets | Openfort Swift SDK | Embedded wallets with gas sponsorship; no seed phrases for users |
| Media | CloudKit/S3 | Photo/video upload with CDN delivery |
| Offline | NWPathMonitor + SwiftData sync queue | Full offline support with FIFO retry and exponential backoff |
| Backend | Node.js/TypeScript | Handles minting, leaderboards, social graph, moderation |
| NFT Storage | IPFS (Pinata/nft.storage) or Arweave | Permanent metadata; Helius DAS API for indexing |
| Search | Apple MKLocalSearch | POI search, abstracted for future Google Places swap |
| Moderation | Apple NaturalLanguage framework | On-device text toxicity classification |
| Localization | NSLocalizedString | English + Spanish at launch; architecture supports future languages |

## Build Settings

- Xcode 26, iOS 26 deployment target
- `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` — everything MainActor by default, use `nonisolated` where needed
- `PBXFileSystemSynchronizedRootGroup` — Xcode auto-discovers files, no manual pbxproj edits for new files

## Architecture Conventions

### Navigation
- Full-screen map is the **only** view — all detail views are sheets/overlays
- No tab bar, no NavigationStack
- Sheets: `.sheet`, `.fullScreenCover`, `.popover` for all secondary UI

### State Management
- All view models and services use `@Observable` (never `ObservableObject`)
- No Combine publishers for UI state — use `@Observable` + SwiftUI bindings
- Combine is acceptable for non-UI pipelines (network, location streams)

### Dependency Injection
- Single `AppContainer` object holds all repositories and services
- Injected at app root via `.environment(AppContainer.self)`
- All dependencies accessed through `@Environment(AppContainer.self)` in views
- Protocol-based repositories — swap real/mock implementations for testing

### Repository Pattern
- Every entity type has a repository protocol: `BadgeRepository`, `PostRepository`, `PlaceRepository`, `UserRepository`, `CollectionRepository`, etc.
- Mock implementations load from bundled JSON for development/preview
- Real implementations hit the backend API + local SwiftData cache

### Offline-First
- All user actions write to local SwiftData first, then enqueue a `PendingSync` entry
- `SyncService` monitors connectivity via NWPathMonitor
- Flush queue FIFO with exponential backoff (1s, 2s, 4s, 8s, 16s), max 5 retries
- Failed items stay in queue for manual retry

### Fog of War
- Fog is the topmost visual layer on the map
- Explored regions stored as coordinate polygon geometry in SwiftData
- Ally explored regions cached locally with distinct tint rendering
- Content beneath fog is hidden — badges, posts, places, photos are fog-gated

### Blockchain
- **No Solana SDK in the iOS binary** — all minting is server-side
- iOS app calls Jizo backend API for mint requests
- Openfort Swift SDK handles wallet creation/management only
- Helius DAS API for reading NFT data (read-only from app)

## Code Style

### Naming

**Mobile (iOS) — camelCase:**
- Types: `PascalCase` (e.g. `BadgeDetailSheet`, `ExplorationService`)
- Properties/methods: `camelCase` (e.g. `displayName`, `avatarURL`, `isSpecialEdition`)
- Enum cases: `camelCase` (e.g. `.alliesOnly`, `.proximityOnly`, `.coreLocation`)
- Protocols: noun or adjective (e.g. `BadgeRepository`, `Syncable`)
- View files: `*View.swift`, `*Sheet.swift`, `*Overlay.swift`
- Service files: `*Service.swift`
- Repository files: `*Repository.swift`
- Model files: match the model name (e.g. `Badge.swift`, `Post.swift`)

**Backend (API + DB) — snake_case:**
- API JSON fields: `snake_case` (e.g. `display_name`, `avatar_url`, `is_special_edition`)
- API enum wire values: `snake_case` (e.g. `allies_only`, `proximity_only`, `core_location`)
- Database columns: `snake_case` (e.g. `created_at`, `user_id`, `nft_mint_address`)
- Backend functions/methods: `snake_case` (e.g. `mint_badge_nft`, `create_wallet`)
- Error codes: `SCREAMING_SNAKE_CASE` (e.g. `BADGE_NOT_IN_RANGE`)

**Bridging:** iOS uses `JSONDecoder.keyDecodingStrategy = .convertFromSnakeCase` (or explicit `CodingKeys`) to map between API snake_case and Swift camelCase.

### File Organization (planned)
```
Jizo/
  App/
    JizoApp.swift
    AppContainer.swift
  Models/              # SwiftData models + domain types
  Repositories/        # Protocol definitions + implementations
  Services/            # Business logic (location, sync, fog, XP)
  Views/
    Map/               # Main map view, overlays, annotations
    Sheets/            # All sheet presentations
    Components/        # Reusable UI components
    Onboarding/        # Onboarding flow
  Resources/
    Localizable.xcstrings
    MockData/          # Bundled JSON for mock repositories
```

### Patterns to Follow
- All strings through `NSLocalizedString` (English + Spanish)
- Minimum 44pt tap targets on all interactive elements
- Dynamic Type support on all text
- Repository protocols with async/throws methods
- `Result` type or async throws — no callback-based APIs
- Errors as typed enums conforming to `LocalizedError`

### Patterns to Avoid
- No `ObservableObject` / `@Published` — use `@Observable`
- No UIKit unless absolutely necessary (e.g. camera capture)
- No Combine for UI state binding
- No direct Solana/blockchain code in the iOS app
- No tab bars or NavigationStack
- No manual pbxproj edits (Xcode file sync handles it)
