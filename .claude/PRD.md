# Rhubarb.Random — Product Requirements Document

**Status:** Draft v1 (MVP)
**Last updated:** 2026-04-17
**Owner:** Ian Riley (iriley@magazinemanager.com)
**Code slug:** `rhubarb-random` | **Display name:** `Rhubarb.Random`

---

## 1. Executive Summary

**Rhubarb.Random** is a Linktree-style bio page builder designed specifically for solo musicians. Artists sign up for a free account, upload short audio previews and images, embed video from YouTube/Vimeo, add links to streaming services and social platforms, theme their page from a curated preset library, and share a public URL (`ourdomain.com/artistname`) that they can print on merch or post in their Instagram bio.

The public homepage at the root domain (`/`) doubles as a discovery surface: a randomized artist showcase pulls from an admin-approved, artist-opted-in pool and gives visitors a way to stumble onto new music. This makes Rhubarb.Random both a utility (bio link management) and a small-scale discovery platform — a differentiator from Linktree, Beacons, and Carrd.

**MVP goal.** Ship a focused, shippable v1 that lets a single solo musician create, theme, publish, and share a bio page, while giving them basic analytics and the option to be featured on the homepage. All on AWS with minimal ongoing ops burden, well inside AWS free-tier thresholds at <1,000 artists.

---

## 2. Mission

**Mission statement.** Give independent musicians a single home on the internet that's fast to build, costs nothing to run, looks professional by default, and helps them get discovered.

**Core principles.**

1. **Artist-first defaults.** Every default should protect the artist's reputation and earnings — e.g., previews-not-full-tracks pushes listens to DSPs where artists actually earn.
2. **Opinionated, not infinite.** We ship presets and constraints, not blank canvases. Artists succeed faster and pages don't embarrass the platform.
3. **Mobile-first, in-app-browser-first.** Most traffic comes from Instagram/TikTok in-app browsers. Everything is designed and tested there before desktop.
4. **Cheap to run, honest about it.** We embed video, host audio previews only, cap storage, and cache aggressively. The platform stays economically viable at zero marginal revenue per artist.
5. **Moderation is a first-class concern.** Opt-in plus admin approval for the homepage showcase is non-negotiable — UGC on the front door gets a gate.

---

## 3. Target Users

### Primary persona: the indie solo musician

- **Role.** Self-releasing solo artist, bedroom producer, touring singer-songwriter, hobbyist who occasionally gigs. Often juggling day jobs.
- **Technical comfort.** Mixed. Comfortable enough to have Spotify/SoundCloud/Bandcamp profiles and post to IG/TikTok daily. Not comfortable configuring DNS, writing HTML/CSS, or managing cloud infrastructure.
- **Devices.** Primarily uploads and edits from a laptop; previews and shares from a phone. Traffic *to* their page is 80%+ mobile, mostly from in-app browsers.
- **Key needs.**
  - One URL that holds "everything I want fans to find" — tracks, merch, socials, tour dates (future), mailing list (future).
  - Something that looks like *them* without requiring design skills.
  - Something that loads instantly on a bad phone connection in a TikTok in-app browser.
  - A way to know whether fans actually click through.
- **Pain points with existing tools.**
  - Linktree feels generic and has ads on the free tier.
  - Building a real website is overkill and expensive.
  - Bandcamp/SoundCloud aren't *landing pages* — they're content platforms.
  - Custom Squarespace/Wix sites require ongoing maintenance and monthly fees.

### Secondary persona: the curious visitor / fan

- **Role.** Someone who tapped a link in an Instagram story or a QR code on a show poster. Goal: listen to a 30-second clip and decide whether to follow.
- **Technical comfort.** N/A — they don't know they're on our platform, and that's fine.
- **Key needs.** Load fast, show me the music, give me one button to follow on my platform of choice.

### Tertiary persona: the platform admin (us)

- **Role.** Internal operator reviewing showcase opt-ins and content reports.
- **Key needs.** Minimal UI that makes "approve / reject" and "review reported page" fast. Should not require SSH or console access for routine ops.

---

## 4. MVP Scope

### ✅ In Scope — Core Functionality

- ✅ Email + password auth (via Cognito Hosted UI)
- ✅ Google sign-in (via Cognito Hosted UI)
- ✅ Handle (URL slug) claim flow with first-come-first-served + reserved-name blocklist
- ✅ One page per artist with **draft / publish** states
- ✅ Page editor with live side-by-side mobile preview
- ✅ Modules in v1: **link buttons** (auto-detected DSP/social icons), **audio preview player** (30–90s), **YouTube/Vimeo embeds**, **bio text block**, **social icon row**
- ✅ Theming: 8–12 curated presets + constrained color/font swap with enforced WCAG AA contrast
- ✅ Image upload with in-editor cropping (1:1 avatar, 16:9 hero) and automatic AVIF/WebP conversion
- ✅ Audio upload with 90-second maximum enforcement and transcoding to 128 kbps MP3
- ✅ Public artist page at `/[handle]` (SSR + time-based ISR)
- ✅ Auto-generated OG image per page (1200×630, rendered at publish time)
- ✅ Public marketing homepage at `/` with hero, **random artist showcase (opt-in + admin-approved)**, 3-step "how it works," footer
- ✅ Showcase "Report" button (public) and admin queue for reviewing reports
- ✅ Copy link button + QR code download (PNG and SVG) in dashboard
- ✅ Minimal built-in analytics: page views, link clicks per button, audio plays; includes `homepage_referral` as a distinct source
- ✅ 3–5 seeded demo artist pages as showcase fallback and design reference

### ✅ In Scope — Technical / Operational

- ✅ Next.js App Router on Amplify Hosting (SSR + time-based ISR)
- ✅ AWS Amplify Gen 2 backend (auth, data, storage, functions)
- ✅ CloudFront in front of the media S3 bucket (via CDK L2 in `backend.ts`)
- ✅ Amplify sandbox per developer + one production branch
- ✅ Single AWS account (no separate dev/staging/prod accounts for MVP)
- ✅ Cognito User Group `Admins` for admin gating
- ✅ Server-side analytics counters (cookieless)
- ✅ `amplify_outputs.json` generated at build, gitignored in source
- ✅ Placeholder `*.amplifyapp.com` URL for v1 (no custom domain)

### ❌ Out of Scope — Deferred to v2 or later

- ❌ Bands / multi-member accounts
- ❌ Labels / roster management
- ❌ Paid tiers (Stripe, plan gating, billing UI)
- ❌ Custom domains (ACM cert provisioning, CNAME verification UX)
- ❌ Multiple pages per artist (release-specific landing pages)
- ❌ Scheduled publishing (release-day drops)
- ❌ Self-hosted full-length audio tracks
- ❌ Self-hosted video (YouTube/Vimeo embed only)
- ❌ Mailing list signup modules (Mailchimp/Klaviyo/ConvertKit integrations)
- ❌ Tour / event date modules (Bandsintown sync)
- ❌ Merch modules (Shopify embeds)
- ❌ Contact / booking form modules
- ❌ Pre-save smart links for upcoming releases
- ❌ Press / EPK download sections
- ❌ Gallery / lookbook carousels
- ❌ Apple / TikTok / Instagram social sign-in
- ❌ Subdomain URLs (`artist.ourdomain.com`)
- ❌ Custom CSS escape hatch
- ❌ Advanced analytics (geo breakdown, referrer drill-down, audience profiles)
- ❌ GA4 / Plausible / third-party analytics integration
- ❌ GDPR consent banner (cookieless analytics avoids most of this for v1, but full compliance work is v2)
- ❌ On-demand ISR / programmatic revalidation (blocked by Amplify Hosting — time-based only)
- ❌ Edge runtime for any route (blocked by Amplify Hosting)
- ❌ Multi-region / multi-AZ concerns
- ❌ Organization-level AWS accounts or SSO (Identity Center)

---

## 5. User Stories

### Primary artist stories

**US-1: Sign up and claim a handle.**
> As a solo musician, I want to create an account and reserve my artist name as a handle, so that I can secure `rhubarb-random.com/myname` before someone else does.

*Example:* Jenn signs up with Google, is shown a handle-claim step, types `jennstarr`, sees "available," and confirms. Her public URL is now reserved.

**US-2: Build my page quickly.**
> As a musician with limited time, I want a page editor that shows me what my page looks like on mobile while I edit, so that I can put together something publishable in one sitting.

*Example:* Jenn uploads an avatar (crops it to 1:1), writes a two-line bio, pastes her Spotify + Instagram + Bandcamp URLs — each becomes a button with the right icon — and uploads a 45s clip of her new single.

**US-3: Pick a look without being a designer.**
> As a non-designer, I want to choose from a handful of good-looking themes and make minor color/font tweaks, so that my page reflects my aesthetic without looking broken.

*Example:* Jenn picks the "Editorial Serif" preset, swaps the accent color to deep red, and the system warns her the red doesn't meet WCAG AA against the background — she picks a slightly darker shade that does.

**US-4: Publish safely.**
> As an artist who doesn't want fans seeing unfinished work, I want an explicit Publish button that flips my page live, so that edits in progress stay private.

*Example:* Jenn edits her bio, sees "Draft — unsaved" indicator, hits "Publish" — page goes live and she sees a "Published" indicator with a "View live" link.

**US-5: Share the page everywhere.**
> As an artist about to release a single, I want to grab a copy-able link and download a QR code, so that I can put the link in my IG bio and the QR on a show poster.

*Example:* Jenn opens the dashboard, clicks "Copy link," pastes it in her IG bio; clicks "Download QR (SVG)," drops it into the Canva poster she's building.

**US-6: Know if anyone's paying attention.**
> As an artist, I want to see how many people visited my page, which buttons got clicked, and how many previews played, so that I know whether the link in my IG bio is worth anything.

*Example:* After a show, Jenn opens the dashboard's Analytics tab and sees "214 views, 37 Spotify clicks, 8 audio plays, top referrer: Instagram."

**US-7: Opt into being discovered.**
> As an artist who wants more reach, I want the option to appear on the Rhubarb.Random homepage showcase, so that random visitors might discover my music.

*Example:* Jenn ticks "Feature my page on the Rhubarb.Random homepage" in settings. She's told she's now pending review. A day later she gets an "approved" status and starts seeing `homepage_referral` traffic in her analytics.

### Primary visitor / fan stories

**US-8: Land and listen fast.**
> As a visitor tapping a link from Instagram, I want the page to load instantly and let me tap play on a preview without fighting the UI, so that I can decide in 10 seconds whether to follow this artist.

**US-9: Stumble onto something new.**
> As a visitor landing on the Rhubarb.Random homepage, I want to see a randomly featured artist each visit, so that I have a reason to come back.

### Admin stories

**US-10: Approve or reject showcase opt-ins.**
> As an admin, I want a queue of artists pending showcase approval with a quick "approve" or "reject with reason" action, so that I can keep the homepage pool clean without it becoming a full-time job.

**US-11: Triage reports.**
> As an admin, I want a queue of content reports with the reporting reason and a link to the reported page, so that I can decide to dismiss or remove within minutes.

---

## 6. Core Architecture & Patterns

### High-level architecture

```
┌───────────────────────────────────────────────────────────────┐
│                       Amplify Hosting                          │
│  Next.js 15 App Router (SSR + time-based ISR, Node runtime)    │
│  Routes: / , /[handle] , /dashboard/** , /admin/** , /api/**   │
└───────────────────────────────────────────────────────────────┘
         │                      │                       │
         ▼                      ▼                       ▼
   ┌──────────┐         ┌──────────────┐        ┌───────────────┐
   │ Cognito  │         │ AppSync      │        │ S3 (media)    │
   │ User Pool│         │ (Amplify     │        │ + CloudFront  │
   │ + ID Pool│         │  Data)       │        │   (OAC)       │
   │ + Hosted │         │     │        │        │               │
   │ UI       │         │     ▼        │        └───────┬───────┘
   └──────────┘         │ DynamoDB     │                │
                        │ (per model)  │                │
                        └──────┬───────┘                │
                               ▼                        │
                        ┌───────────────┐               │
                        │ Lambdas       │◀──────────────┘
                        │ - reserve     │  (S3 ObjectCreated)
                        │   handle      │
                        │ - image       │
                        │   process     │
                        │ - audio       │
                        │   transcode   │
                        │ - og-image    │
                        │   render      │
                        │ - refresh-    │
                        │   pool        │
                        │ - publish-    │
                        │   page        │
                        └───────────────┘
```

### Repo layout

```
rhubarb-random/
├── amplify/
│   ├── auth/resource.ts            # Cognito config (email + Google)
│   ├── data/resource.ts            # Schema, custom mutations
│   ├── storage/resource.ts         # S3 access rules
│   ├── functions/
│   │   ├── reserve-handle/         # Atomic handle claim
│   │   ├── process-image/          # Sharp, thumbnails, AVIF/WebP
│   │   ├── transcode-audio/        # FFmpeg via container Lambda
│   │   ├── render-og-image/        # satori → PNG in S3
│   │   ├── refresh-showcase-pool/  # Rebuild approved-pool.json
│   │   └── publish-page/           # Flip DRAFT → PUBLISHED
│   └── backend.ts                  # Wires all resources + CloudFront CDK
├── app/
│   ├── layout.tsx                  # Root layout (Providers, fonts)
│   ├── page.tsx                    # Public homepage (/)
│   ├── [handle]/page.tsx           # Public artist page
│   ├── api/
│   │   ├── showcase/pick/route.ts  # Random-artist JSON endpoint
│   │   ├── qr/[handle]/route.ts    # QR PNG/SVG generator
│   │   ├── report/route.ts         # Report submission
│   │   └── analytics/
│   │       ├── view/route.ts
│   │       ├── click/route.ts
│   │       └── play/route.ts
│   ├── (auth)/
│   │   ├── signup/
│   │   ├── login/
│   │   └── claim-handle/
│   ├── dashboard/
│   │   ├── page.tsx                # Editor
│   │   ├── analytics/
│   │   ├── settings/
│   │   └── layout.tsx              # Auth-gated
│   └── admin/
│       ├── showcase/               # Approval queue
│       ├── reports/                # Report triage
│       └── layout.tsx              # Admin-group-gated
├── components/
│   ├── editor/                     # PageEditor, ModuleList, MobilePreview
│   ├── modules/                    # LinkButton, AudioPreview, VideoEmbed, Bio, Socials
│   ├── theme/                      # ThemeProvider, PresetPicker, ColorPicker
│   ├── media/                      # ImageUploader, AudioUploader, Cropper
│   └── ui/                         # Primitives (Button, Card, Toast — shadcn-style)
├── lib/
│   ├── amplify-server.ts           # runWithAmplifyServerContext helper
│   ├── auth.ts                     # Current user / admin check helpers
│   ├── contrast.ts                 # culori WCAG checks
│   ├── themes.ts                   # Preset catalog
│   └── analytics-pings.ts          # Client beacon helpers
├── public/
├── amplify.yml                     # Build spec
├── next.config.mjs
├── package.json                    # name: "rhubarb-random"
└── .gitignore                      # includes amplify_outputs*
```

### Key patterns

**Naming.**
- Files/folders: `kebab-case` (`page-editor.tsx`).
- React components: `PascalCase` (`PageEditor`).
- Variables/functions: `camelCase`.
- Amplify resources: `PascalCase` models (`Artist`, `Page`, `Link`).
- Env vars: `UPPER_SNAKE_CASE`.
- Display-facing strings use `Rhubarb.Random` (with the period). Everything else uses `rhubarb-random`.

**Server-rendered theming.** Per-page CSS custom properties are inlined in a `<style>` block in the server-rendered artist page shell, so the first byte already has correct colors. Tailwind v4 reads them via `@theme` + `var(...)`.

**SSR auth.** All server-side Amplify calls are wrapped in `runWithAmplifyServerContext(...)` using `@aws-amplify/adapter-nextjs` + `aws-amplify/auth/server` and `aws-amplify/data/server` (never the client-side `aws-amplify/auth` imports in Server Components).

**Random showcase.** A scheduled Lambda rebuilds `approved-pool.json` in S3 whenever an approval/rejection/removal happens. The homepage renders a cached static shell; client-side JS hits `/api/showcase/pick` which fetches the pool from S3 (Next `fetch` cache with `revalidate: 60`) and returns a single random artist summary. Card swaps into the shell after first paint.

**Publish revalidation (workaround for no on-demand ISR).** Public pages use time-based ISR with `revalidate: 30` and a short CloudFront TTL. The publish action additionally writes a bumped `publishedVersion` to the Artist record; the `/[handle]` page includes the version in the `Cache-Control` vary or uses a version-stamped URL for cache-busted shares. Artists are told publish takes up to ~60 seconds to go fully live.

**OG image generation.** Generated by the `render-og-image` Lambda at publish time (satori → PNG), written to `public/{artistId}/og.png` in S3, referenced via CloudFront URL in the artist page metadata. Never rendered per-request.

---

## 7. Tools / Features (detailed)

### 7.1 Auth + handle claim

- Cognito Hosted UI with email + Google.
- Post-confirmation Lambda creates an `Artist` stub row (`handle: null`).
- Onboarding route `/claim-handle` blocks access to dashboard until handle set.
- Handle uniqueness enforced via a `Handle` DynamoDB model (handle = PK) + `reserveHandle` custom mutation backed by a Lambda that does a conditional write + blocklist check. Blocklist is a hardcoded array in the Lambda source (e.g., `['admin','api','login','signup','dashboard','settings','help','support','legal','privacy','terms','about','home','root','www','mail','static','assets','og','qr','report']`).
- Only one handle per artist, case-insensitive, 3–30 chars, `[a-z0-9_-]`, cannot start/end with `-` or `_`.
- **Age confirmation.** At signup (step between Cognito confirmation and handle claim), artist must check "I confirm I am at least 13 years old" and agree to the TOS. Stored as `Artist.ageConfirmedAt` timestamp. Required for US COPPA compliance. Does not restrict public page visitors.

### 7.2 Page editor

- Left: ordered module list (Bio, Link buttons, Audio preview, Video embeds, Socials). `@dnd-kit/sortable` for reorder.
- Right: live phone-frame preview (device-style chrome, fixed width 375px, scrollable).
- Autosave drafts every 800ms (`react-hook-form` + debounced server action).
- Explicit "Publish" button in top-right; shows dirty/published state, "View live" link when published.
- Validation: zod schemas shared client/server.

### 7.3 Modules (v1)

- **Bio text block.** Plain text + minimal markdown (bold, italic, link). Max 500 chars.
- **Link button.** Label + URL. Platform auto-detection maps hostnames (`spotify.com`, `music.apple.com`, `bandcamp.com`, `youtube.com`, `soundcloud.com`, `instagram.com`, `tiktok.com`, `x.com`/`twitter.com`, generic fallback) to a curated SVG icon set.
- **Audio preview.** Artist uploads a clip; `transcode-audio` Lambda clips to max 90s, transcodes to 128 kbps MP3, writes to `public/{artistId}/media/audio/`. Rendered via hand-rolled `<audio>` player with play/pause button (no autoplay). `preload="metadata"`.
- **Video embeds.** Artist pastes a YouTube or Vimeo URL. Lazy-loaded facade via `react-lite-youtube-embed` and `lite-vimeo-embed` web component.
- **Socials row.** Icon-only compact row — IG, TikTok, X, YouTube, threads, BlueSky, Bandcamp, SoundCloud, Spotify. Same platform-detection as link buttons.

### 7.4 Theming

- **Preset catalog** of 8–12 themes in `lib/themes.ts`. Each preset is `{ id, name, palette: { bg, surface, text, accent, muted }, fonts: { display, body }, buttonShape: 'pill'|'rounded'|'square', spacing: 'tight'|'normal'|'airy' }`.
- **Font pairs** limited to ~10 vetted Google Fonts combos (Inter/Fraunces, Space Grotesk/Instrument Serif, etc.).
- **Color swap** restricted to palette roles. On change, `culori.wcagContrast(accent, bg)` runs; if `< 4.5`, UI shows warning and blocks save until resolved (or artist picks an auto-suggested nearest-compliant shade).
- **Applied at render** via CSS custom properties inlined in the server-rendered artist page `<style>` block.

### 7.5 Image upload

- Drop zone + click-to-select.
- Max 10MB raw upload, rejects files above.
- Client-side `react-easy-crop` at the correct aspect ratio (1:1 avatar, 16:9 hero) before upload.
- After crop, canvas blob uploaded to S3 via `uploadData({ path: ({ identityId }) => 'public/{identityId}/media/...' })`.
- `process-image` Lambda triggers on S3 ObjectCreated, produces AVIF + WebP + JPEG-fallback variants at 1x and 2x, writes to sibling keys, records the asset in `MediaAsset`.

### 7.6 Audio upload

- Drop zone + click-to-select. MP3, WAV, FLAC accepted.
- Max 50MB raw upload.
- `transcode-audio` Lambda (container image with FFmpeg) truncates to 90s, transcodes to 128 kbps MP3, writes output to `public/{artistId}/media/audio/`.
- Records `MediaAsset` row with duration, S3 key.

### 7.7 Share features

- **Copy link** — button in dashboard. Writes `https://<hosting-domain>/<handle>` to clipboard; toast confirmation.
- **QR code** — dashboard button opens a modal with PNG and SVG download, both served from `/api/qr/[handle]`. PNG via `qrcode` (Node runtime). SVG via `qrcode.toString`.
- **OG image** — generated at publish by `render-og-image` Lambda, stored in S3 at `public/{artistId}/og.png`, referenced in page metadata.

### 7.8 Homepage + random showcase

- **Sections:** header (logo, Sign up, Log in), hero (headline + tagline + primary CTA), random artist showcase card (skeleton → swaps in), 3-step "How it works" visual, footer (TOS, privacy, contact).
- **Showcase card** (post-swap): artist hero image (16:9), artist display name, one-line bio, "See [display_name]'s page →" CTA, small "Report" button.
- **Rotation:** per page load. Static shell, client-side fetch to `/api/showcase/pick`. Pool refreshed by `refresh-showcase-pool` Lambda on approve/reject/remove.
- **Empty state:** if pool is empty, route handler returns a randomly selected demo artist.

### 7.9 Analytics

- **Events recorded:**
  - `page_view` — on `/[handle]` mount. Client beacon to `/api/analytics/view`. Referrer bucketed: `homepage_referral` | `direct` | `instagram` | `tiktok` | `x` | `search` | `other`.
  - `link_click` — on link button tap. Beacon to `/api/analytics/click` with link ID.
  - `audio_play` — on audio `play` event, sent once per session per asset. Beacon to `/api/analytics/play`.
- **Counters** stored in DynamoDB with atomic increments; per-artist-per-day partitions.
- **Dashboard view** shows last 7/30 days with per-link and per-audio-asset breakdowns.
- **No cookies**, no PII, no third-party scripts.

### 7.10 Admin tooling

- `/admin/showcase` — queue of `PENDING` showcase requests. Actions: Approve, Reject (with reason). Audit log in a separate table.
- `/admin/reports` — queue of reports. Actions: Dismiss, Remove from showcase, Suspend page (sets `Page.status = SUSPENDED` → public page returns 410 Gone).
- Access gated by Cognito User Group `Admins`. Admins are provisioned manually in the Cognito console for MVP (no self-service admin promotion).

### 7.11 Demo artists

- 3–5 demo artist accounts created before launch.
- Flag `isDemo: true` on `Artist` record.
- Rendered via real pages end-to-end (they dogfood the product).
- Included in the showcase pool whenever it would otherwise be empty.

---

## 8. Technology Stack

### Runtime / platform

- **Cloud:** AWS (single account).
- **Hosting:** AWS Amplify Hosting, `WEB_COMPUTE` platform (Node runtime; edge runtime is unsupported).
- **Backend-as-code:** AWS Amplify Gen 2 (`@aws-amplify/backend`, `@aws-amplify/backend-cli`).
- **Auth:** Amazon Cognito (User Pool + Identity Pool, Hosted UI).
- **Data:** AWS AppSync (GraphQL) + DynamoDB, provisioned via Amplify Data.
- **Storage:** Amazon S3 + CloudFront (Origin Access Control).
- **Compute:** AWS Lambda (Node 20 for most, container Lambda for FFmpeg transcode).

### Frontend

- **Framework:** Next.js 15+ (App Router).
- **Language:** TypeScript (strict).
- **Styling:** Tailwind CSS v4 (CSS-first config via `@theme`).
- **UI primitives:** shadcn-ui components (Button, Card, Dialog, Tabs, Toast).
- **Toasts:** `sonner`.
- **Forms + validation:** `react-hook-form` + `zod` + `@hookform/resolvers/zod`.
- **Drag-and-drop:** `@dnd-kit/core` + `@dnd-kit/sortable`.
- **Image cropping:** `react-easy-crop`.
- **YouTube/Vimeo facades:** `react-lite-youtube-embed`, `@luwes/lite-vimeo-embed`.
- **Color/contrast:** `culori` (tree-shakable; `culori.wcagContrast`).
- **OG generation:** `satori` + `@resvg/resvg-js` (invoked from Lambda at publish; also usable via `next/og` in Node route handlers if needed for fallback).
- **QR codes:** `qrcode`.
- **Amplify client:** `aws-amplify` + `@aws-amplify/adapter-nextjs`.

### Backend / Lambda

- **Node 20 runtime** for Lambdas defined via `defineFunction({ runtime: 20 })`.
- **Image processing:** `sharp` (installed automatically by Amplify Hosting; explicit in Lambda layer for `process-image`).
- **Audio transcoding:** FFmpeg via container Lambda (ECR image) or Lambda Layer.
- **CDK escape hatch:** `aws-cdk-lib` for CloudFront + S3 OAC (`S3BucketOrigin.withOriginAccessControl`).

### Tooling

- **Package manager:** `npm` (matches Amplify defaults and `amplify.yml` cache paths).
- **Lint/format:** ESLint + Prettier (`next lint` config).
- **Type checking:** `tsc --noEmit` in CI.
- **Testing:** Vitest (unit), Playwright (E2E, optional for MVP).
- **CI:** Amplify Hosting auto-builds main branch; PR previews disabled to stay under free build minutes.

### Third-party integrations (v1)

- **Google OAuth.** Client ID + secret configured in Google Cloud Console, stored as Amplify secrets.
- *(No other third-party integrations in v1.)*

---

## 9. Security & Configuration

### Authentication / authorization

- **End users (artists):** Cognito User Pool via Hosted UI. Sessions via HTTP-only cookies managed by `@aws-amplify/adapter-nextjs`.
- **Public reads:** Cognito Identity Pool guest role (IAM-authenticated unauthenticated identities) — preferred over `publicApiKey` because there's no 30-day expiry and no key rotation.
- **Admin gating:** Cognito User Group `Admins`. All `/admin/**` routes and admin-only server actions check group membership server-side.
- **Model-level auth:** `allow.owner()` for mutations on artist-owned records; `allow.guest().to(['read'])` for public fields; `allow.groups(['Admins'])` for admin-scoped operations like approving showcase entries.
- **Resource-level auth (S3):** `public/{entity_id}/*` owner-write + guest-read; `private/{entity_id}/*` owner-only.

### Configuration management

- **Amplify secrets** (for deploy-time-bound values): `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`. Set per-sandbox via `npx ampx sandbox secret set <NAME>` and per-branch in the Amplify Console → App Settings → Secrets.
- **Environment variables** (for runtime): `NEXT_PUBLIC_SITE_URL` (absolute URL used in OG tags, QR codes, emails), `MEDIA_CDN_DOMAIN` (CloudFront domain, pulled from `amplify_outputs.json` under `custom.mediaCdnDomain`).
- **`amplify_outputs.json`** is gitignored. Regenerated in CI via `npx ampx pipeline-deploy`; developers get it from `npx ampx sandbox`.

### Security in scope for MVP

- Cognito-managed password policies and MFA opt-in.
- HTTPS everywhere (Amplify Hosting auto-provisions certs).
- CSRF protection via Next.js Server Actions (built in for form posts; all `/api/**` mutations require session cookie).
- S3 bucket not publicly listable; CloudFront OAC ensures origin isn't directly reachable.
- Secrets never committed; `.gitignore` includes `amplify_outputs*`, `.env*`.
- Rate limiting on `/api/report` via simple token-bucket keyed by IP (Lambda or middleware).

### Security explicitly out of scope for MVP

- ❌ Formal WAF / DDoS rules beyond CloudFront defaults.
- ❌ Penetration testing.
- ❌ SOC 2 / compliance program.
- ❌ GDPR right-to-erasure tooling beyond account deletion.
- ❌ End-to-end encryption of uploaded media.
- ❌ Automated malware scanning of uploads.
- ❌ Advanced IAM hardening (per-Lambda least-privilege audit beyond Amplify defaults).

### Deployment considerations

- **Prod branch:** `main`. Auto-deployed by Amplify Hosting on push.
- **Dev sandboxes:** per-developer via `npx ampx sandbox`. Torn down with `npx ampx sandbox delete` when not in use.
- **Build minutes:** PR preview builds disabled; stay under 1,000 free minutes/month.
- **Budget alerts:** AWS Budgets alarm at $20 and $50/month for MVP.
- **SES sandbox.** Cognito uses SES for verification emails. Production SES access must be requested via support ticket 48h before any public launch.

---

## 10. API Specification

APIs in Rhubarb.Random are a mix of **AppSync-generated GraphQL** (for CRUD via Amplify Data) and **Next.js route handlers** (for beacons, random picks, QR, reports, OG image fetches).

### 10.1 Data models (Amplify Data → AppSync + DynamoDB)

```typescript
// amplify/data/resource.ts (abridged)
const schema = a.schema({
  PageStatus: a.enum(['DRAFT', 'PUBLISHED', 'SUSPENDED', 'ARCHIVED']),
  ShowcaseStatus: a.enum(['NONE', 'PENDING', 'APPROVED', 'REJECTED', 'REMOVED']),
  MediaKind: a.enum(['AVATAR', 'HERO', 'AUDIO', 'OG']),
  ReportStatus: a.enum(['OPEN', 'DISMISSED', 'ACTIONED']),

  Artist: a.model({
    ownerSub: a.string().required(),       // Cognito sub
    handle: a.string(),                    // lowercase; unique via Handle model
    displayName: a.string().required(),
    bio: a.string(),
    themeId: a.string().required(),
    showcaseStatus: a.ref('ShowcaseStatus').default('NONE'),
    showcaseOptedInAt: a.datetime(),
    isDemo: a.boolean().default(false),
    publishedVersion: a.integer().default(0),
    page: a.hasOne('Page', 'artistId'),
    links: a.hasMany('Link', 'artistId'),
    media: a.hasMany('MediaAsset', 'artistId'),
  })
    .authorization((allow) => [allow.owner(), allow.guest().to(['read']), allow.groups(['Admins'])])
    .secondaryIndexes((i) => [
      i('handle').queryField('artistByHandle'),
      i('showcaseStatus').queryField('artistsByShowcaseStatus'),
    ]),

  Handle: a.model({
    handle: a.string().required(),   // PK; lowercase
    artistId: a.id().required(),
  })
    .identifier(['handle'])
    .authorization((allow) => [allow.guest().to(['read']), allow.groups(['Admins'])]),

  Page: a.model({
    artistId: a.id().required(),
    artist: a.belongsTo('Artist', 'artistId'),
    status: a.ref('PageStatus').default('DRAFT'),
    blocks: a.json(),                 // serialized module order + content
    themeOverrides: a.json(),         // palette role overrides
    ogImageKey: a.string(),
    publishedAt: a.datetime(),
  })
    .authorization((allow) => [allow.owner(), allow.guest().to(['read']), allow.groups(['Admins'])]),

  Link: a.model({
    artistId: a.id().required(),
    label: a.string().required(),
    url: a.url().required(),
    icon: a.string(),
    order: a.integer().required(),
    clickCount: a.integer().default(0),
  })
    .authorization((allow) => [allow.owner(), allow.guest().to(['read'])]),

  MediaAsset: a.model({
    artistId: a.id().required(),
    kind: a.ref('MediaKind').required(),
    s3Key: a.string().required(),
    durationMs: a.integer(),
    widthPx: a.integer(),
    heightPx: a.integer(),
  })
    .authorization((allow) => [allow.owner(), allow.guest().to(['read'])]),

  Theme: a.model({
    name: a.string().required(),
    isPreset: a.boolean().default(true),
  })
    .authorization((allow) => [allow.guest().to(['read']), allow.groups(['Admins'])]),

  DailyCounter: a.model({
    artistId: a.id().required(),
    yyyymmdd: a.string().required(),
    pageViews: a.integer().default(0),
    linkClicks: a.json(),           // { linkId: count }
    audioPlays: a.json(),           // { assetId: count }
    referrers: a.json(),            // { bucket: count }
  })
    .identifier(['artistId', 'yyyymmdd'])
    .authorization((allow) => [allow.owner().to(['read']), allow.groups(['Admins'])]),

  Report: a.model({
    targetArtistId: a.id().required(),
    reason: a.string().required(),
    reporterFingerprint: a.string(),   // coarse hash, not PII
    status: a.ref('ReportStatus').default('OPEN'),
  })
    .authorization((allow) => [allow.guest().to(['create']), allow.groups(['Admins'])]),

  // Custom mutations
  reserveHandle: a.mutation()
    .arguments({ handle: a.string().required() })
    .returns(a.ref('Artist'))
    .authorization((allow) => [allow.authenticated()])
    .handler(a.handler.function(reserveHandle)),

  publishPage: a.mutation()
    .arguments({ pageId: a.id().required() })
    .returns(a.ref('Page'))
    .authorization((allow) => [allow.authenticated()])
    .handler(a.handler.function(publishPage)),

  approveShowcase: a.mutation()
    .arguments({ artistId: a.id().required() })
    .returns(a.ref('Artist'))
    .authorization((allow) => [allow.groups(['Admins'])])
    .handler(a.handler.function(approveShowcase)),
});
```

### 10.2 Route handlers (Next.js App Router)

| Method | Path | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/showcase/pick` | Guest | Returns one randomly selected approved artist summary. Reads `approved-pool.json` from S3 (`revalidate: 60`). |
| `GET` | `/api/qr/[handle]?format=png\|svg` | Guest | Generates QR for `https://<site>/<handle>`. |
| `POST` | `/api/report` | Guest (rate-limited) | Creates a `Report` row. Body: `{ targetArtistId, reason }`. |
| `POST` | `/api/analytics/view` | Guest | Increments `DailyCounter.pageViews` + referrer bucket for `artistId`. |
| `POST` | `/api/analytics/click` | Guest | Increments click count for `linkId`. |
| `POST` | `/api/analytics/play` | Guest | Increments play count for `assetId`. |

**Response format** (example, `/api/showcase/pick`):

```json
{
  "artistId": "01HR...",
  "handle": "jennstarr",
  "displayName": "Jenn Starr",
  "bio": "Bedroom pop from Austin, TX",
  "heroImageUrl": "https://dxxx.cloudfront.net/public/01HR.../media/hero-800.avif",
  "themeId": "editorial-serif"
}
```

### 10.3 Client access pattern

```typescript
// Server Component
const { data: artist } = await runWithAmplifyServerContext({
  nextServerContext: { cookies },
  operation: (ctx) =>
    generateClient<Schema>().models.Artist.list(
      { filter: { handle: { eq: handle } } },
      { authMode: 'identityPool' }, // guest read
      ctx as any
    ),
});
```

---

## 11. Success Criteria

### MVP success definition

> A solo musician can sign up, claim a handle, build a page with links + audio preview + video + bio, pick a theme, publish, and share a URL that loads in <2.5s on 4G and renders a proper Instagram/Twitter link preview — all without the team providing any manual support. A separate, opt-in, admin-approved random artist showcase works on the homepage with report-and-moderate flow functional end-to-end.

### Functional requirements

- ✅ User can sign up via email or Google.
- ✅ User can claim a unique handle; reserved names are blocked.
- ✅ User can edit their page via a dashboard with live mobile preview.
- ✅ User can add/reorder/delete link buttons, a bio, one audio preview, and YouTube/Vimeo embeds.
- ✅ User can upload and crop avatar (1:1) and hero (16:9) images.
- ✅ User can pick from 8+ theme presets and swap colors/fonts within WCAG AA guardrails.
- ✅ User can save drafts and explicitly publish.
- ✅ Public artist page renders server-side with correct OG tags and a valid OG image.
- ✅ Homepage shows a randomly selected approved artist per page load.
- ✅ User can opt into the showcase; admin can approve/reject.
- ✅ Visitor can report a featured page; admin queue shows the report.
- ✅ User can copy their page link and download a QR code (PNG + SVG).
- ✅ User sees page views, per-link clicks, and audio plays in the dashboard.
- ✅ `homepage_referral` appears as a distinct referrer source.

### Quality indicators

- **Performance:** `/[handle]` LCP ≤ 2.5s on throttled 4G; total first-paint weight ≤ 1.5MB.
- **Accessibility:** All color combinations shown in the editor pass WCAG AA. Keyboard navigation works in dashboard.
- **Mobile UX:** Every interactive element has ≥48×48px tap target.
- **Caching:** Homepage shell and `/[handle]` both cached via CloudFront; only the showcase pick and analytics beacons hit origin per-request.
- **Cost:** Total AWS spend ≤ $50/month at <1,000 artists.

### User experience goals

- First-time artist reaches a published page in ≤10 minutes without reading documentation.
- Returning artist can make a small edit and republish in ≤2 minutes.
- Visitor on a mid-range Android over 4G sees hero image and play button in ≤3s.

---

## 12. Implementation Phases

### Phase 1 — Foundation (weeks 1–2)

**Goal.** A local-dev Next.js app talking to an Amplify sandbox with auth and a trivial data model working end-to-end.

**Deliverables.**
- ✅ `npm create amplify@latest` + Next.js 15 scaffold committed.
- ✅ Tailwind v4 + shadcn primitives + base theme tokens.
- ✅ `defineAuth` with email + Google (Google OAuth credentials in Amplify secrets).
- ✅ `defineData` with a placeholder `Artist` model, owner + guest auth.
- ✅ `defineStorage` with `public/{entity_id}/*` rules.
- ✅ `amplify_outputs.json` wiring in both client Provider and server utils.
- ✅ Hello-world signup → login → hello-user flow works.
- ✅ `amplify.yml` build spec committed; main branch connected to Amplify Hosting.

**Validation.** Sign up as a test user, see their email in a Server Component. Upload and re-fetch a test image.

### Phase 2 — Artist shell + handle claim (weeks 3–4)

**Goal.** Artists can sign up, claim a handle, and land on an (empty) dashboard. Public page renders with the right handle.

**Deliverables.**
- ✅ Full `Artist`, `Handle`, `Page`, `Link`, `MediaAsset`, `Theme`, `Report`, `DailyCounter` schema.
- ✅ `reserveHandle` Lambda + mutation.
- ✅ Post-confirmation trigger creates `Artist` stub.
- ✅ `/claim-handle` blocking onboarding page.
- ✅ Dashboard layout with nav (Editor, Analytics, Settings).
- ✅ Public `/[handle]` page with SSR + time-based ISR, empty-state layout.

**Validation.** Second sign-up can't claim a handle already taken. Public URL for a claimed handle returns 200.

### Phase 3 — Page editor + modules + theming (weeks 5–8)

**Goal.** Artists can build and theme a real page.

**Deliverables.**
- ✅ Page editor with `@dnd-kit` module list + live mobile preview.
- ✅ Bio, Link, Socials, Audio preview, Video embed modules (client + server rendering).
- ✅ Image upload with `react-easy-crop` for avatar (1:1) and hero (16:9).
- ✅ `process-image` Lambda producing AVIF/WebP/JPEG at 1x/2x.
- ✅ Audio upload with `transcode-audio` container Lambda (90s trim, 128 kbps MP3).
- ✅ Theme preset catalog in `lib/themes.ts`; preset picker UI.
- ✅ Color swap with `culori` contrast enforcement.
- ✅ Draft autosave + explicit Publish.
- ✅ `publish-page` Lambda: flip status + bump `publishedVersion` + trigger `render-og-image`.
- ✅ `render-og-image` Lambda: satori → PNG → S3.
- ✅ Public `/[handle]` renders modules with correct theme + OG tags.

**Validation.** End-to-end: sign up, claim handle, build real page with all modules, publish, load public URL on a phone, confirm IG link preview renders correctly.

### Phase 4 — Homepage, showcase, analytics, admin, launch prep (weeks 9–12)

**Goal.** Ship-ready.

**Deliverables.**
- ✅ Marketing homepage with hero + "how it works" + footer.
- ✅ `/api/showcase/pick` + static shell + client-side swap.
- ✅ Showcase opt-in toggle in Settings; admin approval queue at `/admin/showcase`.
- ✅ `refresh-showcase-pool` Lambda rebuilds S3 JSON on approve/reject/remove.
- ✅ Report button on showcase card → `/api/report` → admin queue at `/admin/reports`.
- ✅ Analytics beacons and DynamoDB counters; dashboard Analytics tab.
- ✅ Copy link + QR download (PNG + SVG).
- ✅ 3–5 demo artist accounts seeded.
- ✅ Legal: placeholder TOS, privacy policy, contact page.
- ✅ Basic rate limiting on `/api/report`.
- ✅ AWS Budgets alarm; SES production access requested.

**Validation.** Admin can approve a test artist; homepage shows them randomly. Visitor can report; admin sees the report. All analytics events visible in the artist dashboard.

---

## 13. Future Considerations

**Near-term (v2 — first quarter post-launch).**
- Custom domains (`artistname.com` via ACM + Amplify Hosting custom domain API).
- Mailing list module (Mailchimp, ConvertKit, Klaviyo integrations).
- Tour/event dates module (Bandsintown sync).
- Scheduled publishing (EventBridge-triggered state flip).
- Richer analytics: geo breakdown, time-of-day, per-referrer drill-down.
- Paid tier with Stripe (custom domain, higher storage, richer analytics).

**Medium-term.**
- Merch module (Shopify embed, Bandcamp product cards).
- Pre-save smart links.
- Press/EPK download sections.
- Bands / multi-editor accounts.
- Self-hosted full tracks (for paid tier, MediaConvert + HLS).
- Self-hosted video via MUX / Cloudflare Stream (paid tier).

**Long-term.**
- iOS / Android app with Apple sign-in.
- Labels / roster management.
- API for embedding Rhubarb.Random pages on artist Squarespace/Wix sites.
- More discovery surfaces: genre-filtered showcase, "similar artist" recommendations.
- Creator fund or tipping.

---

## 14. Risks & Mitigations

### R1 — Content / reputation risk from the random showcase

**Risk.** A featured artist uploads inappropriate content after being approved, or an approved page is vandalized. Homepage shows it to everyone.

**Mitigation.**
- Opt-in + admin pre-approval gates the initial pool.
- Visitor-facing report button with low friction; admin triage target: <24h.
- Content policy (see appendix 15.5) explicitly prohibits illegal content, hate/harassment/doxxing, sexually explicit content, and copyright infringement. TOS acceptance at signup binds artists to it.
- DMCA takedown channel via the support email; documented repeat-infringer policy.
- Admin can flip `Artist.showcaseStatus = REMOVED` instantly, or `Page.status = SUSPENDED` to blank the public page; `refresh-showcase-pool` runs on that change.
- Pool JSON is cached with `revalidate: 60`, so removal propagates within ~1 minute.

### R2 — Bandwidth / S3 egress costs at scale

**Risk.** A viral artist page blows through free tier and racks up egress charges.

**Mitigation.**
- CloudFront in front of all media (egress rate is lower, aggressive caching).
- Audio previews only (30–90s at 128 kbps = ~1–2MB per clip, not full tracks).
- Video embed-only (zero hosting egress).
- Per-artist storage cap (100–250MB).
- AWS Budgets alarm at $20 and $50/month to catch overruns early.

### R3 — Amplify Hosting platform limits blocking features

**Risk.** On-demand ISR, edge runtime, and streaming are unsupported. We might discover another limitation late.

**Mitigation.**
- Phase 1 validates the full platform (auth + data + hosting) end-to-end before we've built feature scope on top.
- Workarounds for the known limits are designed in (time-based ISR + `publishedVersion`, Node-runtime route handlers, OG images rendered at publish not per-request).
- If a new limit is hit, the backend is pure Amplify Gen 2 + CDK — we can swap Amplify Hosting for CloudFront + Lambda@Edge or Vercel without rewriting the backend.

### R4 — Cognito SES sandbox blocking sign-ups at launch

**Risk.** Cognito uses SES for verification emails; SES is in sandbox mode by default (200/day, verified recipients only) until AWS approves a support ticket (48h lead time).

**Mitigation.**
- File the SES production-access ticket at the start of Phase 4, well before any public launch.
- During private alpha, whitelist test email addresses in SES sandbox.

### R5 — User-generated theme combinations producing broken or ugly pages

**Risk.** Artists pick color combos that fail WCAG, or font choices that look bad together, dragging down perceived platform quality.

**Mitigation.**
- Presets are curated; custom swaps are constrained to palette roles with vetted font pairs.
- `culori.wcagContrast` enforces ≥4.5 on text colors; save button disabled until resolved.
- "Reset to preset defaults" button always visible.
- No raw hex entry outside the palette roles; no font upload.
- No custom CSS escape hatch.

---

## 15. Appendix

### 15.1 Related documents

- `memory/project_mvp_decisions.md` — Canonical source of MVP decisions (source of truth for scope disputes).
- `memory/MEMORY.md` — Memory index.
- Forthcoming: `.agents/plans/build-rhubarb-random-mvp.md` — step-by-step implementation plan (to be generated after PRD approval).

### 15.2 Key external references

| Topic | Link | Why |
|---|---|---|
| Amplify Gen 2 Data modeling | https://docs.amplify.aws/nextjs/build-a-backend/data/data-modeling/ | Schema syntax, auth rules |
| Amplify Gen 2 external identity providers | https://docs.amplify.aws/nextjs/build-a-backend/auth/concepts/external-identity-providers/ | Google sign-in config |
| Amplify Gen 2 Storage authorization | https://docs.amplify.aws/nextjs/build-a-backend/storage/authorization/ | `public/{entity_id}/*` rules |
| Amplify Gen 2 Functions | https://docs.amplify.aws/react/build-a-backend/functions/configure-functions/ | `defineFunction`, runtime |
| Amplify Gen 2 SSR in App Router | https://docs.amplify.aws/nextjs/build-a-backend/server-side-rendering/ | `runWithAmplifyServerContext` |
| Amplify Hosting Next.js support | https://docs.aws.amazon.com/amplify/latest/userguide/ssr-amplify-support.html | Platform limits (no edge, no on-demand ISR) |
| CloudFront OAC CDK L2 | https://aws.amazon.com/blogs/devops/a-new-aws-cdk-l2-construct-for-amazon-cloudfront-origin-access-control-oac/ | Media CDN setup |
| Next.js `ImageResponse` | https://nextjs.org/docs/app/api-reference/functions/image-response | OG image fallback path |
| Tailwind v4 upgrade guide | https://tailwindcss.com/docs/upgrade-guide | CSS-first config |
| `react-easy-crop` | https://www.npmjs.com/package/react-easy-crop | Image crop |
| `culori` | https://culorijs.org/ | Contrast checks |
| `qrcode` | https://www.npmjs.com/package/qrcode | QR generation |
| `@dnd-kit/sortable` | https://dndkit.com/concepts/sortable/ | Module reorder |

### 15.3 Naming quick reference

- **Display name (UI, marketing, emails, OG titles):** `Rhubarb.Random` (period included, exact capitalization).
- **Code / infrastructure (repo, package.json, AWS resources, env vars, folders):** `rhubarb-random`.
- **Never use:** `RhubarbRandom`, `rhubarbrandom`, `rhubarb_random`.

### 15.4 Resolved pre-coding decisions

The ten open questions surfaced in PRD drafting were resolved 2026-04-18:

| # | Question | Decision |
|---|---|---|
| 1 | Theme preset catalog | Claude drafts initial 10-preset catalog (name, palette, font pair, button shape, spacing); Ian reviews and tweaks before coding. Delivered as a brief in Phase 3 kickoff. |
| 2 | Legal text | Placeholder templates for MVP (lightweight open-source TOS/privacy templates, clearly marked as draft). Lawyer review required before opening public signups beyond alpha. |
| 3 | Content policy scope | Prohibit: illegal content, hate speech, harassment, doxxing, sexually explicit content, copyright infringement (music not owned by uploader). **Not** prohibiting AI-generated content in v1 — no disclosure requirement. See §15.5 for full policy. |
| 4 | Age gate | Checkbox at signup: "I confirm I am at least 13 years old." COPPA baseline. Stored as `Artist.ageConfirmedAt`. Does not affect public page visibility. |
| 5 | Admin identity | Ian Riley only for MVP. Provisioned manually via AWS Console into Cognito `Admins` group after first deploy. No self-service admin promotion, no domain-based auto-admin. |
| 6 | Demo artist personas | Claude drafts 3–5 fictional solo-artist personas (name, genre, bio, vibe). Content uses royalty-free Unsplash/Pexels photos and CC-licensed audio. Ian approves the briefs before Phase 4 seeding. |
| 7 | Brand identity | Claude drafts 3 wordmark/logo directions treating the `.` as a design element, plus a default color palette. Ian picks one. Neutral text wordmark acceptable for v1 if brand pass is deferred. |
| 8 | Domain name | Ship on placeholder `*.amplifyapp.com` for v1. Canonical URL for OG tags and QR codes uses the Amplify-assigned hostname. Custom domain is a v2 decision. |
| 9 | Support email | Placeholder: `iriley@magazinemanager.com` for v1 alpha (acceptable because alpha volume is zero). Cut over to `hello@<domain>` once a real domain is registered. |
| 10 | Repo location + access | Public GitHub repo at **https://github.com/i83992473/link-in-bio-page-builder.git** (Ian's personal account). Note: repo name is `link-in-bio-page-builder`; `package.json` name and all AWS resource prefixes use `rhubarb-random`. Branch strategy: `main` (auto-deployed to Amplify Hosting prod) + feature branches merged via PR. PR preview builds disabled to stay under free build minutes. |
| — | AWS profile (local) | All local Amplify CLI commands use the `admin-general` AWS profile. Set via `export AWS_PROFILE=admin-general` in the dev shell. |

### 15.5 Content policy (v1)

Artists acknowledge (via TOS at signup) that the following content is **prohibited** on Rhubarb.Random pages:

1. **Illegal content** — anything violating applicable US federal or state law.
2. **Hate speech, harassment, targeted abuse, doxxing** — content that attacks individuals or groups based on protected characteristics, or that publishes private information.
3. **Sexually explicit content** — pornographic imagery, explicit audio, or links whose primary purpose is sexually explicit content. Artistic nudity in cover art is a judgment call; when in doubt, admins err toward removal for v1.
4. **Copyright infringement** — uploading or linking to music, images, or video the artist does not own or have a license to distribute. Rhubarb.Random honors DMCA takedown notices sent to the support email, and enforces a repeat-infringer removal policy.

**Enforcement.**
- First offense (content-based): admin removes offending content, emails the artist with the reason, maintains account access.
- Second offense: page suspended (`Page.status = SUSPENDED`), account frozen pending artist response.
- Third offense or severe single offense (illegal content, repeat infringement): account terminated.
- Reported content in the showcase-featured state is reviewed within 24h target.

**Explicitly NOT prohibited in v1** — to avoid scope creep and contested moderation calls:
- AI-generated or AI-assisted music, images, or text. No disclosure required in v1. (May be revisited post-launch as the industry converges.)
- Explicit language in lyrics (separate from "sexually explicit content" above).
- Political/religious content (unless it crosses into categories 1–3).

---
