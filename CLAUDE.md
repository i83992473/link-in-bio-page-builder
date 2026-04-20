# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **Status:** Pre-scaffold. The directory currently contains only planning artifacts (`.claude/PRD.md`, `memory/`, `.agents/plans/`). No `package.json` yet. Commands and structure below describe the intended state once Phase 1 scaffolding lands; update this file as reality catches up to the plan.

## Project coordinates

- **GitHub repo:** https://github.com/i83992473/link-in-bio-page-builder.git
  - Repo display name: `link-in-bio-page-builder` (legacy — matches the parent project folder name)
  - Package name / code slug / AWS resource prefix: `rhubarb-random` (set in `package.json` and in all AWS resource names)
  - Branch strategy: `main` auto-deploys to Amplify Hosting prod; feature branches via PR. PR preview builds disabled.
- **AWS profile:** `admin-general` — **all** local Amplify CLI commands (`npx ampx sandbox`, `sandbox secret set`, `generate outputs`, etc.) must use this profile. Set `export AWS_PROFILE=admin-general` in your dev shell, or pass `--profile admin-general` where the command supports it.

---

## Project Overview

**Rhubarb.Random** is a Linktree-style bio page builder for solo musicians. Artists sign up, upload images and short audio previews, add links to DSPs/social, theme their page from curated presets, and share a public URL. The homepage at `/` features a randomized, admin-approved artist showcase as a discovery surface.

**Display name:** `Rhubarb.Random` (with the period — it's a brand element)
**Code slug:** `rhubarb-random` (use in repo names, package names, AWS resources, env vars, folders)

The complete product spec lives in [`.claude/PRD.md`](./.claude/PRD.md). **Read it before making architectural decisions.**

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **Next.js 15+** (App Router) | Frontend + SSR + route handlers |
| **TypeScript** (strict) | All code |
| **Tailwind CSS v4** | Styling (CSS-first config via `@theme`, no `tailwind.config.js`) |
| **shadcn-ui** | Base UI primitives |
| **AWS Amplify Gen 2** | Backend-as-code (`@aws-amplify/backend`) |
| **AWS Cognito** | Auth (User Pool + Identity Pool, Hosted UI, email + Google) |
| **AWS AppSync + DynamoDB** | Data layer via Amplify Data (`a.schema({...})`) |
| **AWS S3 + CloudFront** | Media storage + CDN (OAC via CDK L2 in `backend.ts`) |
| **AWS Lambda** (Node 20) | Handle reservation, image processing, audio transcode, OG image render, showcase pool refresh, publish-page |
| **AWS Amplify Hosting** | Deploys Next.js (`WEB_COMPUTE` platform) |
| **react-hook-form** + **zod** | Forms + validation (shared schemas client/server) |
| **@dnd-kit/sortable** | Drag-and-drop module reorder in editor |
| **react-easy-crop** | Avatar/hero image cropping |
| **culori** | WCAG contrast enforcement in theme color picker |
| **qrcode** | QR generation |
| **react-lite-youtube-embed** + **@luwes/lite-vimeo-embed** | Lazy video embed facades |
| **satori** + **@resvg/resvg-js** | OG image rendering (in Lambda at publish time) |
| **sonner** | Toast notifications |

---

## Commands

> Once Phase 1 scaffolding is in place, these will be:

```bash
# Required for every Amplify CLI command in this project
export AWS_PROFILE=admin-general

# Dev — Next.js
npm run dev

# Dev — Amplify sandbox (personal AWS stack, watch-deploy)
npx ampx sandbox

# Tear down sandbox (do this when not actively developing)
npx ampx sandbox delete

# Set secrets in your sandbox (Google OAuth, etc.)
npx ampx sandbox secret set GOOGLE_CLIENT_ID
npx ampx sandbox secret set GOOGLE_CLIENT_SECRET

# Generate amplify_outputs.json from a deployed branch
npx ampx generate outputs --branch main --app-id <APP_ID>

# Build
npm run build

# Type check
npx tsc --noEmit

# Lint
npm run lint

# Test (Vitest)
npm test

# CI deploy (runs from amplify.yml)
npx ampx pipeline-deploy --branch $AWS_BRANCH --app-id $AWS_APP_ID
```

---

## Project Structure

> Intended layout once scaffolded (see PRD §6 for rationale):

```
rhubarb-random/
├── amplify/
│   ├── auth/resource.ts            # defineAuth — email + Google
│   ├── data/resource.ts            # Schema + custom mutations
│   ├── storage/resource.ts         # public/{entity_id}/* access rules
│   ├── functions/
│   │   ├── reserve-handle/
│   │   ├── process-image/
│   │   ├── transcode-audio/        # container Lambda (FFmpeg)
│   │   ├── render-og-image/
│   │   ├── refresh-showcase-pool/
│   │   └── publish-page/
│   └── backend.ts                  # defineBackend + CloudFront CDK escape hatch
├── app/                            # Next.js App Router
│   ├── layout.tsx
│   ├── page.tsx                    # Public homepage (/)
│   ├── [handle]/page.tsx           # Public artist page
│   ├── (auth)/                     # signup, login, claim-handle
│   ├── dashboard/                  # Artist-only, auth-gated
│   ├── admin/                      # Cognito Admins group only
│   └── api/                        # Route handlers (analytics beacons, QR, showcase/pick, report)
├── components/
│   ├── editor/                     # PageEditor, ModuleList, MobilePreview
│   ├── modules/                    # LinkButton, AudioPreview, VideoEmbed, Bio, Socials
│   ├── theme/                      # ThemeProvider, PresetPicker, ColorPicker
│   ├── media/                      # ImageUploader, AudioUploader, Cropper
│   └── ui/                         # shadcn-style primitives
├── lib/
│   ├── amplify-server.ts           # runWithAmplifyServerContext wrapper
│   ├── auth.ts                     # currentUser / isAdmin helpers
│   ├── contrast.ts                 # culori WCAG checks
│   ├── themes.ts                   # 10-preset catalog
│   └── analytics-pings.ts          # Client beacon helpers
├── public/
├── amplify.yml                     # Build spec (backend: + frontend: phases)
├── next.config.mjs
├── package.json                    # "name": "rhubarb-random"
└── .gitignore                      # MUST include amplify_outputs*, .env*
```

---

## Architecture

**Frontend** — Next.js App Router deployed on Amplify Hosting (`WEB_COMPUTE` platform, Node runtime only — no edge runtime). Public `/[handle]` pages use time-based ISR (`revalidate: 30`) because Amplify Hosting does **not** support on-demand ISR / `revalidatePath` / `revalidateTag`. Publish flow bumps `Artist.publishedVersion` and artists are told changes take up to ~60s to propagate.

**Backend** — Amplify Gen 2 defines everything in TypeScript. Auth, Data, Storage, and Functions are wired together in `amplify/backend.ts`. CloudFront in front of the media bucket is added via CDK L2 (`S3BucketOrigin.withOriginAccessControl`) using `backend.createStack(...)` and surfaced via `backend.addOutput({ custom: { mediaCdnDomain: ... } })`.

**Auth boundaries.**
- Owner-scoped mutations: `allow.owner()` on `Artist`, `Page`, `Link`, `MediaAsset`.
- Public reads: `allow.guest().to(['read'])` — via Cognito Identity Pool, **not** `publicApiKey` (no expiry, no rotation).
- Admin ops: `allow.groups(['Admins'])` — Cognito User Group populated manually via Console for MVP.

**Random showcase flow.**
1. Artist toggles opt-in → `Artist.showcaseStatus = PENDING`.
2. Admin approves → `showcaseStatus = APPROVED`, triggers `refresh-showcase-pool` Lambda.
3. Lambda rewrites `approved-pool.json` in S3 (list of artist IDs + minimal summary).
4. Homepage shell is cached; client-side fetch to `/api/showcase/pick` reads pool (Next `fetch` cache `revalidate: 60`) and returns one random pick.

**Publish flow.**
1. Artist clicks Publish → server action calls `publishPage` mutation.
2. `publish-page` Lambda: flips `Page.status = PUBLISHED`, bumps `Artist.publishedVersion`, invokes `render-og-image`.
3. `render-og-image` Lambda: satori → PNG → writes to `public/{artistId}/og.png` in S3 (served via CloudFront).
4. Public `/[handle]` is on time-based ISR; fresh version is visible within the revalidate window.

---

## Code Patterns

### Naming conventions

| Kind | Convention | Example |
|---|---|---|
| Files / folders | `kebab-case` | `page-editor.tsx`, `amplify-server.ts` |
| React components | `PascalCase` | `PageEditor`, `ModuleList` |
| Variables / functions | `camelCase` | `reserveHandle`, `currentUser` |
| Amplify models | `PascalCase` singular | `Artist`, `Page`, `Link` |
| Enum values | `UPPER_SNAKE_CASE` | `DRAFT`, `PUBLISHED`, `SUSPENDED` |
| Env vars | `UPPER_SNAKE_CASE` | `NEXT_PUBLIC_SITE_URL`, `MEDIA_CDN_DOMAIN` |
| AWS resources | `rhubarb-random-*` slug form |  |
| User-facing strings | `Rhubarb.Random` (with period) | `<h1>Welcome to Rhubarb.Random</h1>` |

### File organization

- **Server actions** live alongside the feature they serve (`app/dashboard/_actions.ts`), not in a central `actions/` directory.
- **Shared zod schemas** live in `lib/schemas/` — used by both client validation (react-hook-form) and server validation (server action entry points).
- **Theme token propagation** — server-rendered page emits an inline `<style>` block with CSS custom properties for that page's theme. No CSS-in-JS runtime.
- **Module components** are dual-purpose: same `LinkButton` used in both the editor (wrapped with edit affordances) and the public page (pure render).

### Error handling

- **Route handlers** return typed JSON: `{ ok: true, data }` or `{ ok: false, error }` with appropriate HTTP status. Never bubble raw errors to the client.
- **Server actions** throw on unexpected errors (Next's error boundary catches); return typed `{ error: string }` for expected user-facing failures (validation, conflicts).
- **Amplify errors** get caught at the boundary and mapped to friendly messages. Never surface raw GraphQL error strings to the UI.

### Amplify SSR rules (critical)

- Always import from `aws-amplify/auth/server` and `aws-amplify/data/server` in Server Components / Server Actions — **never** `aws-amplify/auth` or `aws-amplify/data`.
- Wrap every server-side Amplify call in `runWithAmplifyServerContext({ nextServerContext: { cookies }, operation: (ctx) => ... })`. Forgetting the wrapper is the most common Gen 2 SSR bug.
- Configure the client-side Amplify singleton once in an `'use client'` `Providers` component mounted inside `app/layout.tsx`.

### Storage access pattern

- Uploads go directly to S3 via pre-signed URLs from `uploadData(...)` — **never** proxy bytes through a Lambda.
- Access rules live in `amplify/storage/resource.ts`:
  - `public/{entity_id}/*` — owner read/write/delete, guest + authenticated read
  - `private/{entity_id}/*` — owner only
- `{entity_id}` = Cognito Identity Pool identity ID, substituted at runtime.

---

## Testing

- **Framework:** Vitest for unit tests, Playwright for E2E (optional for MVP).
- **Test location:** `*.test.ts` adjacent to source; Playwright specs in `e2e/`.
- **Integration:** Amplify sandbox + local Next.js is the integration test environment for MVP. No automated end-to-end Amplify tests before Phase 4.

---

## Validation

Run before committing:

```bash
npm run lint
npx tsc --noEmit
npm test
```

---

## Key Files

| File | Purpose |
|------|---------|
| `.claude/PRD.md` | **Canonical product spec.** Read before any architectural decision. |
| `memory/project_mvp_decisions.md` | Locked v1 scope + stack + pre-coding decisions. Source of truth for scope disputes. |
| `memory/MEMORY.md` | Memory index. |
| `amplify/backend.ts` | All backend resources wired together + CloudFront CDK escape hatch. |
| `amplify/data/resource.ts` | Data schema + custom mutations (`reserveHandle`, `publishPage`, `approveShowcase`). |
| `amplify/auth/resource.ts` | Cognito config (email + Google). |
| `amplify/storage/resource.ts` | S3 access rules. |
| `app/[handle]/page.tsx` | Public artist page — SSR + time-based ISR. |
| `app/page.tsx` | Public homepage with random showcase shell. |
| `app/api/showcase/pick/route.ts` | Random artist JSON picker. |
| `amplify.yml` | Amplify Hosting build spec. |
| `.gitignore` | Must include `amplify_outputs*`, `.env*`. |

---

## On-Demand Context

| Topic | File |
|-------|------|
| Full product requirements | `.claude/PRD.md` |
| Locked MVP decisions | `memory/project_mvp_decisions.md` |
| Implementation plans (forthcoming) | `.agents/plans/` |

---

## Notes / Gotchas

### Platform limits (Amplify Hosting, 2026)

- **No edge runtime.** Never `export const runtime = 'edge'` in a route handler.
- **No on-demand ISR.** `revalidatePath` / `revalidateTag` do not propagate. Use time-based `revalidate: N` + a version-bump pattern (see `Artist.publishedVersion`).
- **No streaming responses.** Don't rely on Next 15's streaming or `unstable_after`.
- **Middleware runs as Node Lambda**, not edge. No edge middleware.
- **Sharp auto-installs on Amplify Hosting** — don't add it as a runtime dependency unless Lambdas need it directly.

### Amplify Gen 2 traps (old tutorials will mislead)

- There is **no** `amplify/cli.json`, `team-provider-info.json`, or `aws-exports.js`. Anything that says `amplify push`, `amplify add auth`, or imports `./aws-exports` is Gen 1 — do not copy.
- GraphQL directives (`@model`, `@auth`, `@hasMany`) are Gen 1. Gen 2 uses `a.schema({...})` in TypeScript.
- Sandbox is **per-developer**, not per-environment. Each dev gets their own full AWS stack.
- `defineFunction` defaults to Node 18 in early 2026 — always pass `runtime: 20` explicitly.
- Prefer `allow.guest()` (identity pool) over `allow.publicApiKey()`.

### Naming reminders

- **Display vs slug.** Any string a user sees → `Rhubarb.Random` (with the period). Any code/infra identifier → `rhubarb-random`. Never `RhubarbRandom`, `rhubarbrandom`, or `rhubarb_random`.
- **GitHub repo name is different from the package name.** Repo = `link-in-bio-page-builder` (legacy folder name); package / AWS resource slug = `rhubarb-random`. Don't "fix" this mismatch by renaming one to match the other.
- **Canonical URL for MVP** is the Amplify-assigned `*.amplifyapp.com` hostname. Custom domain is v2.

### Scope discipline

- v2 deferrals live in `memory/project_mvp_decisions.md`. If a request implies mailing list, tour dates, merch, custom domains, paid tier, bands/labels, self-hosted full audio/video, or scheduled publishing — flag it as out-of-scope rather than silently implementing.
- Content policy (PRD §15.5): prohibit illegal / hate / doxxing / sexually explicit / copyright-infringing content. AI-generated content is **not** prohibited in v1 (no disclosure required).

### Admin provisioning

- The `Admins` Cognito User Group is populated manually via the AWS Console for MVP. There is no self-service admin promotion and no admin-management UI.

### Secrets and outputs

- `amplify_outputs.json` is generated — never commit it. `.gitignore` must include `amplify_outputs*`.
- Google OAuth credentials are Amplify secrets: `npx ampx sandbox secret set GOOGLE_CLIENT_ID` for dev, Amplify Console → App Settings → Secrets for prod.
- SES sandbox blocks Cognito verification emails to non-verified addresses by default. Request production SES access at the start of Phase 4.
