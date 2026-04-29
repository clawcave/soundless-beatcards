# Soundless Beatcards

A playful rhythm-builder where users create "silent" beat loops by arranging cards (kick, snare, hat, clap, rest) onto a 16-step grid, then press Play to see an animated cursor and on-beat visual pulses—no audio required. Include quick templates, tempo control, swing toggle, and a shareable encoded URL plus localStorage saving for personal beat libraries. The app is split into clear components: Beat Grid editor, Playback/Transport bar, Pattern Library panel, Template picker, and a Visualizer that renders satisfying animations on each step.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
