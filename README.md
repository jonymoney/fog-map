# FOW

FOW is a gamified social exploration app for iOS. The world starts hidden under a fog of war and reveals itself as you physically move through it — inspired by the fog-of-war mechanic in Age of Empires.

Every walk, hike, drive, or snowboard run permanently lights up the map. Explore new territory, collect badges at real-world locations, claim territory as the first explorer, leave hand-drawn stamps in guestbooks, and share your map with allies who grant shared vision.

## Core Concepts

- **Fog of War** — The entire world map is covered by a hex-grid fog. As you move, cells clear permanently, revealing the terrain and content underneath.
- **Badges** — Collectible achievements tied to geographic zones. Complete tasks (visit, photo, scan, quiz) to collect them. Minted as Solana compressed NFTs.
- **Guestbook Stamps** — Every place has a guestbook. Draw a freehand stamp with your finger to leave your mark when you visit.
- **Territory Claims** — Be the first to explore a named area for a permanent "discovered by" tag. Claim grid cells and defend them from challengers.
- **Allies** — Mutual follows create an ally bond that shares fog-of-war vision, like shared line of sight in an RTS.
- **Posts** — Geotagged photo, video, or text posts pinned to the map. Ephemeral (24h) or permanent.
- **No Feed** — All content is discovered spatially on the map. There is no traditional feed, timeline, or tab bar.

## Tech Stack

| Layer | Technology |
|---|---|
| iOS | SwiftUI, MapKit, SwiftData, iOS 26+ |
| State | `@Observable` macro |
| Auth | Sign in with Apple |
| Backend | Node.js / TypeScript |
| Database | PostgreSQL + PostGIS |
| Cache | Redis |
| Blockchain | Solana Compressed NFTs (Metaplex Bubblegum) |
| Wallets | Openfort Swift SDK (embedded, gas-sponsored) |
| Media | S3 + CloudFront CDN |
| NFT Storage | IPFS / Arweave |

## Project Structure

```
SPEC.md              Product specification (27 features)
CLAUDE.md            Project conventions and stack decisions
specs/
  contracts.md       API shapes, DB schemas, shared types
  app.md             Screen-by-screen breakdown and component boundaries
  backend.md         Service boundaries and data flow
```

## Status

Spec phase — no implementation code yet. All product decisions are captured in the spec documents above.
