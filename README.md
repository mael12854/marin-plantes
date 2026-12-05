# Marin & Plantes

One person's gardening service: Marin plants, waters, and tends a plant for a client in his
grandparents' garden; the client follows it in a live journal (and a shared garden camera feed)
and can come visit. React + TypeScript + Vite front end, Supabase for auth and data.

## Structure

- `src/pages/` — the public site: `Landing`, `Order` (commander), `Auth` (connexion/inscription),
  `ClientDashboard` (mon-jardin), `PlantDetail` (plante/:id, journal + shared camera feed).
- `src/pages/admin/` — Marin's space: `AdminDashboard` (confirm/decline requests, list plants,
  link to the camera page), `AdminPlant` (add journal entries, delete a plant), `AdminCamera`
  (upload a photo manually, or start the auto-capture "Diffusion en direct").
- `src/pages/BrandGuidelines.tsx` — the internal brand reference at `/charte`, built from the
  design handoff (`design_handoff_marin_brand/`). Not linked from the public nav.
- `src/tokens.ts`, `src/sections/`, `src/components/ImageSlot.tsx`, `TweakPanel.tsx` — design
  tokens and the section components the guidelines page is assembled from.
- `src/components/ui/` — shared Button/Field primitives for product screens, following the brand
  rules (no border radius, no shadows/gradients, mono uppercase labels) without copying the
  guidelines page's layout.
- `src/components/CameraPanel.tsx` — the shared garden camera, read-only display (used on both
  client and admin plant pages). `src/components/LiveBroadcast.tsx` — captures and uploads a
  frame automatically every 20s from whatever device has it open (e.g. an old phone propped in
  the garden). `src/lib/useCameraState.ts` — polls the shared camera state.
- `src/lib/supabase.ts` — Supabase client. `src/lib/AuthContext.tsx` — session + profile (role)
  state. `src/lib/types.ts` — DB row types.

## Data model (Supabase project `marin+plantes`)

- `profiles` — one row per authenticated user, `role` is `client` or `marin`. Created
  automatically on signup by the `handle_new_user` trigger, which seeds Marin's own account as
  `marin` by email and everyone else as `client`.
- `plant_requests` — the public order form, anyone can insert, only Marin can list/update.
- `plants` — created by Marin when confirming a request (`request_id`). A client sees a plant
  once its request's email matches their own login email — no separate "claim" step needed.
- `journal_entries` — append-only actions on a plant (`planned` flag for not-yet-done rows).
- `visit_requests` — a client can ask to visit their plant; Marin confirms/declines.
- `camera_state` — a single shared row (one camera, one feed for the whole garden, not per
  plant): `frame_url`/`taken_at`, public read, marin-only write. Backed by a public
  `camera-frames` Storage bucket.

All tables have row-level security: clients only ever see their own data (matched by
`owner_id` or by their request's email), Marin sees everything. See the migrations applied to
the Supabase project for the exact policies.

## Develop

```sh
cp .env.example .env.local   # fill in the Supabase anon key
npm install
npm run dev
```

```sh
npm run build   # type-check + production build
npm run lint     # oxlint
```
