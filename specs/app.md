# App Architecture — Screens, Components, and Boundaries

This document defines every screen/sheet in the iOS app, the components within each, and how they compose together. The app has **one root view** (the map) — everything else is a sheet or overlay.

Items marked with **[NEEDS DESIGN]** require custom visual design, illustration, or animation work before implementation.

---

## View Hierarchy

```
JizoApp
 └─ AppContainer (injected via .environment)
     └─ MapRootView                          ← always on screen
         ├─ MapView (MapKit)
         │   ├─ HexFogOverlay               ← topmost map layer (hex cell grid)
         │   ├─ BadgeAnnotations
         │   ├─ PlaceAnnotations             ← category-specific icons (coffee, park, etc.)
         │   ├─ PostAnnotations              ← user profile pic in story-style ring
         │   ├─ MediaAnnotations
         │   ├─ RouteOverlays
         │   ├─ TerritoryOverlays
         │   ├─ AllyExplorationOverlay
         │   └─ HeatmapOverlay
         ├─ FloatingControlsOverlay
         │   ├─ ProfileButton (top-left)
         │   ├─ LayerToggleButton (top-right)
         │   ├─ CreatePostButton (bottom-right)
         │   ├─ CreatePlaceButton (bottom-right)
         │   └─ LocateUserButton (bottom-right)
         └─ UnexploredSuggestionsPanel (collapsible)
```

---

## 1. MapRootView

The single always-visible view. Contains the map, all overlays, and floating controls. There is **no feed** — all content is discovered spatially by interacting with map annotations.

### Responsibilities
- Host MapKit map with all annotation/overlay layers
- Manage map camera (zoom, pan, rotation, 3D globe)
- Coordinate hex-grid fog-of-war rendering with exploration data
- Route tap events to appropriate detail sheets
- Show/hide layers based on user toggle state

### State
- `mapCamera: MapCameraPosition`
- `visibleLayers: Set<MapLayer>`
- `selectedAnnotation: MapAnnotation?`
- `isTrackingUser: Bool`

### Child Components

#### HexFogOverlay
**[NEEDS DESIGN]** — Hex cell visual style, reveal animation, fog texture variants, ally tint colors.

The fog is rendered as a grid of **hexagonal cells** (H3-based). Each hex cell is independently revealed or fogged.

- The world is tiled in hexagonal cells at a fixed resolution (~50m per cell, H3 resolution 10)
- Fogged cells render as a dark semi-transparent hex fill — collectively forming a continuous fog layer
- When the user explores a cell, it transitions from fogged to revealed with a **dissolve/fade animation**
- Revealed cells show the map terrain underneath; fogged cells hide everything (annotations, content)
- Ally explored cells render in a **distinct tint** (different hex fill color or subtle highlight) to distinguish from user's own exploration
- Fog style is configurable via unlockables (solid dark, parchment, mist, terrain tints) — each style changes the hex fill appearance
- At zoomed-out levels, individual hexes are not visible — they merge into a smooth fog region
- At street/neighborhood zoom, the hex grid edges become subtly visible, giving a game-like aesthetic
- Updates in real-time as new location records arrive

**[NEEDS DESIGN]:** Hex reveal animation (dissolve, burn-away, or sweep), fog texture assets for each unlockable style, ally tint color palette, zoom-level blending behavior (hex edges visible vs smooth).

#### FloatingControlsOverlay
**[NEEDS DESIGN]** — Button icons, layout spacing, pressed states.

- Floating buttons positioned over the map
- Not part of the map — SwiftUI overlay on top
- Buttons: profile, layers, create post, create place, locate me
- Buttons should feel native but distinct — custom icons with subtle backdrop blur

**[NEEDS DESIGN]:** Custom icon set for each button (profile silhouette, layers stack, post pen, place pin, locate arrow). Pressed/active states. Consider glow or pulse on the create buttons.

#### PostAnnotations (Story-Style Bubbles)
**[NEEDS DESIGN]** — Ring gradient colors, frame shape, ephemeral vs permanent visual distinction, seen/unseen states.

Post annotations on the map display as the **author's profile picture inside a circular frame with a colored ring**, similar to Instagram story bubbles.

- Circle frame with the author's avatar photo
- Colored ring around the frame indicates post state:
  - **Unseen post:** vibrant gradient ring (e.g. purple-to-orange)
  - **Seen post:** muted/gray ring
  - **Ephemeral post:** ring animates with a subtle pulse or shimmer to convey urgency
  - **Own post:** ring uses a distinct accent color
- Tap opens PostDetailSheet as a full-screen presentation
- Multiple posts at the same location cluster into a stack with a count badge
- Fog-gated: only visible in explored areas

**[NEEDS DESIGN]:** Ring gradient colors and animation for each state. Clustering visual (stacked circles with count). Ephemeral pulse/shimmer animation. Size at different zoom levels.

#### PlaceAnnotations
Regular POIs (coffee shops, restaurants, parks, etc.) are **not** badges. They display as simple map annotations with a category-specific icon — just like a standard maps app.

- Category icons: coffee cup, fork/knife, tree, shopping bag, etc. (SF Symbols or custom)
- Small, unobtrusive — should not compete visually with badge annotations
- Tap opens PlaceDetailSheet (guestbook, details, actions)
- User-created places use the same annotation style with a subtle "user" indicator
- Fog-gated: only visible in explored areas

Badge annotations are visually distinct — larger, with category color, pulsing glow, and rarity-tier flair. See BadgeAnnotations below.

#### BadgeAnnotations
**[NEEDS DESIGN]** — Badge zone overlay visuals, pulsing centroid animation, rarity glow effects.

- Badge zones rendered as semi-transparent colored overlays (circle or polygon) with stroke
- Pulsing annotation at zone centroid
- Category colors: landmark = orange, nature = green, culture = purple, food = red, hidden = blue
- Collected badges show green fill + checkmark
- Rarity affects visual flair: Common = no glow, Rare = subtle glow, Epic = bright glow, Legendary = animated glow + particles

**[NEEDS DESIGN]:** Badge zone overlay style per category. Pulsing animation at centroid. Rarity-tier glow/particle effects (especially Epic and Legendary). Collected state checkmark design.

#### UnexploredSuggestionsPanel
- Collapsible panel showing "interesting unexplored areas nearby"
- Hints at badges, popular areas, routes just outside explored territory
- Tap centers the map on the suggestion

---

## 2. Sheets

All detail views are presented as `.sheet` or `.fullScreenCover` from MapRootView.

### 2.1 ProfileSheet

**Trigger:** Tap profile button (top-left floating control)

```
ProfileSheet
 ├─ ProfileHeaderView
 │   ├─ Avatar + DisplayName + Username
 │   ├─ Level badge + Title
 │   ├─ XP progress bar
 │   └─ Currency balance
 ├─ StatsGridView
 │   ├─ Area explored (km²)
 │   ├─ Badges collected
 │   ├─ Places stamped
 │   ├─ Posts created
 │   ├─ Places created
 │   └─ Photos added
 ├─ ExplorationSummaryView
 │   └─ Most explored cities/regions
 ├─ BadgeCollectionView (navigable)
 │   └─ Grid grouped by category, filterable by rarity
 ├─ StampHistoryView (navigable)
 │   └─ Chronological list of stamped POIs
 ├─ AlliesListView (navigable)
 │   └─ Ally rows with stats, follow/unfollow
 ├─ UnlockablesInventoryView (navigable)
 │   └─ Equipped cosmetics, earned items
 ├─ QRCodeView
 │   └─ Personal QR for ally discovery
 ├─ SettingsSection
 │   ├─ Edit profile (name, username, avatar, stamp)
 │   ├─ Notification preferences
 │   ├─ Wallet / NFT settings
 │   ├─ External wallet connection (future)
 │   ├─ Sign out
 │   └─ Delete account
 └─ InviteLinkButton
```

**[NEEDS DESIGN]:** Badge collection grid layout (card design per rarity tier). Stamp history visual (passport-style timeline?). Unlockables inventory presentation (equipped vs earned vs locked).

### 2.2 BadgeDetailSheet

**Trigger:** Tap badge annotation on map

```
BadgeDetailSheet
 ├─ BadgeHeaderView
 │   ├─ Artwork image                       [NEEDS DESIGN: per-badge artwork]
 │   ├─ Title + Category color tag
 │   ├─ Rarity badge (Common/Rare/Epic/Legendary)
 │   └─ XP reward label
 ├─ ZoneMapPreview
 │   └─ Small map showing the badge zone (circle/polygon)
 ├─ TaskListView
 │   └─ Checklist of tasks with completion state
 │       ├─ VisitTaskRow (location check)
 │       ├─ PhotoTaskRow (camera capture)
 │       ├─ ScanTaskRow (QR scanner)
 │       └─ QuizTaskRow (question + answer input)
 ├─ ProgressBarView
 │   └─ X of Y tasks completed
 ├─ SpecialEditionBanner (conditional)
 │   └─ Edition name, supply counter, time remaining
 ├─ CollectButton (enabled when all tasks complete)
 └─ NFTDetailView (conditional, post-collection)
     ├─ Serial number
     ├─ Mint address
     ├─ "View on blockchain" link
     └─ Export to wallet option
```

**[NEEDS DESIGN]:** Badge artwork for every badge (curated or generated). Rarity badge visual (color, shape, shimmer for Legendary). Collect button animation (celebratory burst on tap). Special edition banner with scarcity urgency styling. NFT detail card visual.

### 2.3 PlaceDetailSheet

**Trigger:** Tap place annotation on map (any place — POI or user-created, with or without a badge)

```
PlaceDetailSheet
 ├─ PlaceHeaderView
 │   ├─ Name + Category icon
 │   ├─ Visibility badge (if user-created)
 │   ├─ Distance from user
 │   └─ First explorer tag (if claimed)
 ├─ GuestbookWallView                       [NEEDS DESIGN: stamp collage layout]
 │   ├─ StampCollageView (visual wall of overlapping stamps)
 │   │   └─ StampView (drawn stamp image, avatar, message, date, level)
 │   ├─ "Leave a stamp" button (if in range)
 │   └─ Scroll for older stamps
 ├─ PlaceActionsView
 │   ├─ Add to collection
 │   ├─ Claim territory
 │   ├─ Share
 │   └─ Report
 └─ NearbyContentView
     └─ Posts and photos near this place
```

Note: This sheet is the same for all places. A coffee shop shows the same structure as a landmark — the difference is that badges are a separate layer on the map. Places and badges are independent concepts.

**[NEEDS DESIGN]:** Guestbook stamp collage/wall layout — stamps should overlap and layer like a real physical guestbook or passport page. The more visitors, the richer and more layered the wall looks. Visual treatment for "first explorer" tag.

### 2.4 StampCreationSheet

**Trigger:** Tap "Leave a stamp" in PlaceDetailSheet

**[NEEDS DESIGN]** — Full drawing canvas UX, color palette, brush styles, stamp frame options.

```
StampCreationSheet
 ├─ DrawingCanvasView                        [NEEDS DESIGN: full drawing UX]
 │   ├─ Freeform finger drawing area
 │   ├─ ColorPaletteBar (selectable colors)
 │   ├─ BrushSizePicker (thin, medium, thick)
 │   ├─ EraserTool
 │   ├─ UndoButton / RedoButton
 │   └─ ClearCanvasButton
 ├─ StampPreview (live preview of what the stamp will look like)
 ├─ MessageInput (max 280 chars, optional)
 └─ ConfirmButton ("Leave Stamp")
```

The user draws their stamp **freehand with their finger** each time they visit. This is not a pre-uploaded image — every stamp is a unique hand-drawn mark.

- Drawing canvas uses PencilKit or a custom Canvas view
- Color palette: curated set of colors (8-12) + optional custom picker
- Brush sizes: at least 3 options (fine, medium, bold)
- Eraser tool to fix mistakes
- Undo/redo support
- Live preview shows the stamp as it will appear on the guestbook wall (with the user's avatar and frame)
- Future: unlock additional brush styles, stamp frames, and effects through leveling/achievements

**[NEEDS DESIGN]:** Color palette (which colors, arrangement). Brush tip styles. Canvas size/aspect ratio. How the final stamp is rendered on the guestbook wall (circular crop? square? raw shape?). Stamp frame variants for unlockables. The overall UX of the drawing experience — should feel fun and quick, not laborious.

### 2.5 PostDetailSheet

**Trigger:** Tap post story-bubble annotation on map

Presented as `.fullScreenCover`. The presentation adapts based on post content type:

```
PostDetailSheet (.fullScreenCover)
 ├─ [If photo/video post]:
 │   ├─ FullScreenMediaView                  [NEEDS DESIGN: transition animation]
 │   │   ├─ PhotoGalleryView (swipeable full-screen photos)
 │   │   └─ VideoPlayerView (full-screen, auto-play, max 60s)
 │   ├─ OverlayHeader (author avatar + name + timestamp, over media)
 │   ├─ CaptionOverlay (text caption at bottom, over media)
 │   └─ OverlayActions (reactions, comments toggle, share — bottom bar)
 │
 ├─ [If text/article post]:
 │   ├─ PostHeaderView
 │   │   ├─ Author avatar + name + level
 │   │   ├─ Timestamp + post type badge (ephemeral/permanent)
 │   │   └─ Audience indicator
 │   ├─ TextContentView (scrollable article-style text)
 │   └─ ActionsView (reactions, comments, share)
 │
 ├─ ReactionBarView
 │   └─ Emoji reaction buttons with counts
 ├─ CommentsDrawer (slide-up drawer over content)
 │   ├─ Comment rows (author avatar, text, date)
 │   └─ CommentInputView
 ├─ ExpiryBanner (ephemeral only — countdown to disappearance)
 └─ PostActionsMenu
     ├─ Edit (within 5-min window, author only)
     ├─ Delete (author only)
     ├─ Share
     └─ Report
```

**[NEEDS DESIGN]:** Full-screen media presentation (transition from story-bubble to full-screen — zoom/expand animation like Instagram stories). Overlay text styling on top of media (gradient scrim for readability). Comments drawer slide-up animation. Ephemeral expiry countdown visual. Swipe-to-dismiss gesture.

### 2.6 PostCreationSheet

**Trigger:** Tap create post floating button

```
PostCreationSheet
 ├─ PostTypePicker (photo/video or text)
 ├─ [If photo/video]:
 │   ├─ CameraView (capture photo/video directly)
 │   └─ MediaPickerView (select from library, multi-select for photos)
 ├─ [If text]:
 │   └─ TextInputView (article-style rich text)
 ├─ CaptionInput (optional text to accompany media)
 ├─ PostDurationSelector (ephemeral / permanent)
 │   └─ Currency cost display for permanent
 ├─ AudienceSelector (public / allies / private)
 ├─ LocationPreview (current location)
 └─ SubmitButton
```

### 2.7 PlaceCreationSheet

**Trigger:** Tap create place floating button

```
PlaceCreationSheet
 ├─ NameInput
 ├─ DescriptionInput (optional)
 ├─ CategoryPicker
 ├─ VisibilitySelector (public / private / unlisted / proximityOnly)
 │   └─ DiscoveryRadiusSlider (proximityOnly only)
 ├─ LocationPreview (current location or draggable pin)
 └─ CreateButton
```

### 2.8 LayerToggleSheet

**Trigger:** Tap layer button (top-right floating control)

```
LayerToggleSheet (.popover or small sheet)
 └─ LayerToggleList
     ├─ Toggle: Fog of war
     ├─ Toggle: Ally explored areas
     ├─ Toggle: Community heatmap
     ├─ Toggle: Badges
     ├─ Toggle: Photos
     ├─ Toggle: Posts
     ├─ Toggle: User places
     ├─ Toggle: Points of interest
     └─ Toggle: Exploration routes
```

### 2.9 RouteDetailSheet

**Trigger:** Tap route on map

```
RouteDetailSheet
 ├─ RouteHeaderView
 │   ├─ Name + creator
 │   ├─ Official badge (if curated)
 │   ├─ Distance + estimated time
 │   └─ Bonus XP
 ├─ RouteMapPreview
 │   └─ Dashed line with start/end markers and waypoints
 ├─ WaypointListView
 │   └─ Ordered list of waypoints with descriptions
 ├─ StartRouteButton
 └─ SaveToCollectionButton
```

### 2.10 ChallengeSheet

**Trigger:** Notification or discovery panel

```
ChallengeSheet
 ├─ ChallengeHeaderView
 │   ├─ Title + type badge (weekly/seasonal/community)
 │   ├─ Time remaining
 │   └─ Bonus XP reward
 ├─ ProgressView
 │   └─ Progress bar + current/target values
 ├─ ParticipantsView (community challenges)
 │   └─ Ally avatars + group progress
 └─ ChallengeDescriptionView
```

### 2.11 MediaDetectionPopup

**Trigger:** App open, if new photos/videos detected near tracked locations

```
MediaDetectionPopup (.sheet)
 ├─ HeaderView ("We found media from your explorations!")
 ├─ MediaGridView
 │   └─ Selectable thumbnail grid (multi-select, photos + videos)
 ├─ VisibilityPicker (default for selected media)
 ├─ AddToMapButton
 └─ DismissButton
```

### 2.12 MediaDetailSheet

**Trigger:** Tap media annotation on map (photo or video)

```
MediaDetailSheet
 ├─ FullImageView / VideoPlayerView
 ├─ MetadataView (date, location, sync state)
 ├─ VisibilityPicker
 └─ RemoveFromMapButton
```

### 2.13 ShareCardSheet

**Trigger:** "Share" action from badge, place, or milestone

**[NEEDS DESIGN]** — Share card template designs per achievement type.

```
ShareCardSheet
 ├─ ShareCardPreview (styled image)             [NEEDS DESIGN: card templates]
 │   └─ Achievement art, stats, deep link QR
 └─ ShareButton (iOS share sheet)
```

**[NEEDS DESIGN]:** Share card templates for each type (badge collected, level-up, area milestone, first explorer). Branded visual style with Jizo identity. Deep link QR placement.

### 2.14 AllyProfileSheet

**Trigger:** Tap an ally in AlliesListView or ally annotation on map

```
AllyProfileSheet
 ├─ ProfileHeaderView (their profile)
 ├─ StatsGridView (their stats)
 ├─ FollowStatusButton (follow / unfollow)
 ├─ ExplorationOverlapView
 │   └─ "You've both explored X km²"
 └─ BlockButton
```

### 2.15 QRScannerSheet

**Trigger:** "Scan QR" from ally discovery or badge task

```
QRScannerSheet
 ├─ CameraPreviewView
 ├─ ScanOverlayView (viewfinder frame)
 └─ ResultHandler (navigate to ally profile or complete badge task)
```

---

## 3. Onboarding Flow

**[NEEDS DESIGN]** — Entire onboarding requires illustration, animation, and copy.

Presented as `.fullScreenCover` on first launch. Progressive disclosure — not all screens shown immediately.

```
OnboardingFlow
 ├─ Step 1: WelcomeView                         [NEEDS DESIGN: hero illustration]
 │   └─ "The world is hidden. Go explore it."
 ├─ Step 2: FogExplanationView                   [NEEDS DESIGN: animated demo]
 │   └─ Animated demo of fog clearing as a path is walked
 ├─ Step 3: FirstExplorationView (deferred — shown contextually)
 │   └─ Prompt to walk outside and watch fog clear (live)
 ├─ Step 4: FirstBadgeView (deferred — shown contextually)
 │   └─ Guide to nearby badge, explain task completion
 ├─ Step 5: StampCreationView                    [NEEDS DESIGN: intro to drawing UX]
 │   └─ Create your first stamp using the drawing canvas
 ├─ Step 6: AllyIntroView
 │   └─ Explain shared vision, invite first ally
 └─ Step 7: XPOverviewView
     └─ Quick XP, levels, challenges overview
```

Steps 3–4 are deferred — shown contextually when the user actually explores, not forced during initial onboarding.

**[NEEDS DESIGN]:** Welcome hero illustration/animation. Fog demo animation (could be a looping video or Lottie). Copy for each step. Transition animations between steps. Step 5 needs an intro to the drawing canvas that feels fun and approachable.

---

## 4. Component Library

Reusable components shared across multiple sheets/views.

| Component | Used In | Description | Needs Design? |
|---|---|---|---|
| `UserAvatarView` | Profile, Stamps, Allies | Avatar image with optional level frame | |
| `PostStoryBubble` | Map post annotations | Profile pic in colored ring (story-style) | **YES** — ring gradients, states |
| `XPProgressBar` | Profile, Badge collection, Level-up toast | Horizontal bar showing XP toward next level | |
| `RarityBadge` | Badge detail, Collection grid, NFT view | Colored label (Common/Rare/Epic/Legendary) | **YES** — per-rarity visual style |
| `CategoryTag` | Badge, Place annotations | Colored pill with category name | |
| `PlaceAnnotationIcon` | Map place annotations | Category-specific icon (coffee, park, etc.) | |
| `SyncStateIndicator` | Posts, Places, Photos, Stamps | Icon showing local/syncing/synced/failed | |
| `VisibilityPicker` | Place creation, Post creation, Photos | Segmented control for visibility level | |
| `AudiencePicker` | Post creation | Segmented control for post audience | |
| `CurrencyDisplay` | Profile, Post creation | In-app currency icon + amount | **YES** — currency icon |
| `CountdownTimer` | Ephemeral posts, Special editions, Challenges | Live countdown to expiry | |
| `EmptyStateView` | All list views | Illustration + message when no content | **YES** — illustrations |
| `StampView` | Guestbook wall | Single stamp rendering (drawn image, text, metadata) | **YES** — stamp frame/presentation |
| `DrawingCanvasView` | Stamp creation, Onboarding | PencilKit/Canvas finger drawing with colors | **YES** — full UX |
| `LevelUpToast` | Map overlay (global) | Celebratory overlay when user levels up | **YES** — animation |
| `BadgeCollectedToast` | Map overlay (global) | Animated overlay when badge is collected | **YES** — animation |
| `MediaThumbnailView` | Media grid, Post gallery, Detection popup | Thumbnail with selection state + video duration badge | |
| `HexCellView` | Fog overlay | Single hex cell render (fogged/revealed/ally) | **YES** — cell visual styles |

---

## 5. Services (iOS-side)

Services are `@Observable` objects held by `AppContainer`. They manage business logic separate from views.

| Service | Responsibility |
|---|---|
| `LocationService` | Core Location tracking, background updates, accuracy management |
| `LocationAggregator` | Combines location sources (CL, Strava, HealthKit) into unified stream |
| `FogOfWarService` | Converts location records to H3 hex cell reveals, manages fog state |
| `ExplorationStatsService` | Calculates area explored, countries touched, session stats |
| `SyncService` | Monitors connectivity (NWPathMonitor), flushes PendingSync queue |
| `CacheService` | Auto-caches nearby content (25km radius), refreshes on movement |
| `XPService` | Calculates XP awards, level-ups, title changes |
| `AuthService` | Sign in with Apple, JWT management, session persistence |
| `WalletService` | Openfort SDK wrapper for embedded wallet lifecycle |
| `ModerationService` | On-device NaturalLanguage text classification |
| `MediaDetectionService` | Scans photo library for geotagged photos and videos near tracked locations |
| `NotificationService` | Local + push notification management |
| `ShareService` | Generate share cards, deep links, invite links |
| `TerritoryService` | H3 hex cell management, claim/contest logic |

---

## 6. Deferred Features

These features are specced in `SPEC.md` but deferred to a later implementation phase.

| Feature | Reason | Spec Reference |
|---|---|---|
| **Route Creation** | Needs GPS tracking mechanism (record-your-walk), waypoint editor, and route-following detection. More complex than display-only routes. | SPEC.md §14 |
| **Leaderboards** | Secondary social feature. Requires backend aggregation pipeline, ranking jobs, and regional geocoding. Implement after core exploration loop is solid. | SPEC.md §16 |

Route viewing (RouteDetailSheet) and following existing routes remain in scope — only creation is deferred.

---

## 7. Design Work Summary

Consolidated list of everything that requires design/animation/illustration work before or during implementation.

### Critical (blocks core experience)

| Item | Type | Description |
|---|---|---|
| Hex fog cell visuals | **Art + Animation** | Fogged/revealed/ally cell appearances, per-style variants (solid, parchment, mist), zoom-level blending |
| Hex reveal animation | **Animation** | Transition when a cell changes from fogged to revealed (dissolve, burn-away, sweep) |
| Post story bubbles | **Design** | Profile pic ring gradients per state (unseen, seen, ephemeral pulse, own post), clustering visual |
| Stamp drawing canvas UX | **UX + Design** | Color palette, brush options, canvas aspect ratio, overall feel |
| Guestbook wall layout | **Design + Animation** | Overlapping stamp collage that grows richer with more visitors |
| Badge artwork | **Art** | Unique artwork per badge (curated or generative pipeline) — this is a large ongoing effort |
| Post detail transitions | **Animation** | Story-bubble to full-screen expand (photo/video). Swipe-to-dismiss. Comments drawer slide-up |

### Important (blocks polished experience)

| Item | Type | Description |
|---|---|---|
| Badge rarity effects | **Animation** | Glow, shimmer, and particle effects for Epic and Legendary badges on map and in detail |
| Badge collect celebration | **Animation** | Burst/confetti animation when user collects a badge |
| Level-up toast | **Animation** | Celebratory overlay with level number, new title, particle effects |
| Onboarding illustrations | **Art + Animation** | Hero illustration, fog demo animation, step transition animations |
| Share card templates | **Design** | Branded card templates per achievement type (badge, level, milestone, first explorer) |
| Floating control icons | **Design** | Custom icon set for map overlay buttons (profile, layers, post, place, locate) |
| Currency icon | **Design** | In-app currency visual identity |

### Nice-to-have (can launch without, polish later)

| Item | Type | Description |
|---|---|---|
| Empty state illustrations | **Art** | Unique illustrations for empty lists (no badges, no stamps, no allies, etc.) |
| Stamp frame unlockables | **Design** | Visual frame variants earned through leveling |
| Map theme unlockables | **Design** | Dark mode, parchment, terrain style map overlays |
| Fog style unlockable variants | **Art** | Mist, parchment, terrain tint fog textures |
| Special edition badge art | **Art** | Unique artwork per seasonal/event edition |
| QR code style | **Design** | Branded QR code with Jizo identity |
