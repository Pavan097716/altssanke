# SnakeAtlas

A worldwide snake encyclopedia, identification trainer and learning academy.
Next.js 15 (App Router) · TypeScript · React 19 · Tailwind CSS · Supabase · deployable on Vercel.

**Design principle: nothing scientific is invented or hard-coded.** Species, photographs, recordings, distribution and
descriptive text are fetched live from public scientific services and cached. Where a service has no data (for example a species
with no recordings), the site says so instead of filling the gap.

## What's in it

| Area | What it does | Data source |
| --- | --- | --- |
| **Species explorer** `/species` | Search by common or scientific name; filter by family, venom group (family-level) and any country/state/region; paginated | iNaturalist taxonomy |
| **Species page** `/species/[id]` | Classification, multiple credited photographs (taxon photos + community-verified observation photos, different animals and angles), IUCN status, Wikipedia-sourced description sorted into physical characteristics / habitat / diet / behaviour / reproduction / venom / conservation, continent + country + India state distribution, real recordings, look-alikes, bookmark and favourite | iNaturalist, Wikipedia, GBIF |
| **Compare** `/compare` | Two species side by side: photo sets, family, venom family guide, IUCN, top countries, shared range, text snippets, identification checklist | iNaturalist, GBIF, Wikipedia |
| **India database** `/india` | "Big Four" cards, all-India / Telangana / Hyderabad views, a selector for all 28 states and 8 UTs, venom-group filter, local record counts | iNaturalist research-grade records |
| **Academy** `/academy` | 7 courses, 22 lessons (beginner → advanced): anatomy, identification, India, behaviour and ecology, classification and evolution, venom science and first aid, conservation. Lesson progress saved per user | Written for this project |
| **Training** `/train` | Photo quiz (3 difficulty levels, 10 live questions each), audio quiz (real recordings only), 24-question exam bank (beginner / intermediate / advanced / progressive mix), results review, score saving | iNaturalist, written exam bank |
| **Accounts** `/login`, `/dashboard` | Email + password, sign-up, or emailed sign-in link; dashboard with scores, per-quiz averages, academy progress, bookmarks and favourites | Supabase |
| **Site** | Responsive layouts, light/dark mode, live search suggestions, loading / error / empty states everywhere | — |

## Honest limits (read before relying on it)

* **"All species"** means every snake species in iNaturalist's taxonomy, with a live count on the home page. It can differ slightly from the
  [Reptile Database](https://reptile-database.reptarium.cz), the standard reference; every species page links there for cross-checking.
* **Venom status is family-level only** (e.g. Elapidae, Viperidae = venomous families; Pythonidae = non-venomous). It is labelled as such in the UI.
  A per-species venom database does not exist as an open API, and I did not invent one. Do not use this site to decide whether a bite is dangerous.
* **The India list is not an official checklist.** It shows snake species with research-grade iNaturalist records in the chosen state/region, ordered by
  number of local records. Species that are rarely photographed will be missing.
* **Audio is scarce.** Snakes are rarely recorded. The audio quiz needs recordings of at least three species and shows an empty state otherwise.
  Recordings are attached to research-grade observations; they may contain background noise.
* **Descriptive text** comes from each species' Wikipedia article. Many species have short articles; missing categories are listed as "not documented"
  rather than guessed. Wikipedia text is CC BY-SA 4.0 and is attributed on the page.
* **Photographs** are openly licensed (CC) iNaturalist photos, each shown with its credit and licence.
* IUCN status is whatever iNaturalist reports from the IUCN Red List. No IUCN API token is needed.

## Verification status

This code was written and checked in an environment **without internet access**, so `npm install` and `next build` could **not** be run there.
What *was* verified:

* every file parses cleanly (TypeScript syntax check, 56 files);
* every project import resolves to a real file and a real export;
* a type-check with stubbed third-party packages found no errors in project code;
* the quiz generators, Wikipedia section parser, GBIF aggregation and all content (exam bank, academy, slugs) were executed against mocked API responses: 33 checks pass.

What was **not** verified, so please do these on first run (a few minutes):

```bash
npm install
npm run typecheck   # full type-check with real React/Next/Supabase types
npm run build       # production build
npm run dev         # then click through the smoke-test list at the bottom
```

Live API assumptions to eyeball on first run (each has a graceful fallback, none can crash a page):
iNaturalist's `photo_license` filter and `/identifications/similar_species` endpoint (fall back to taxon photos / same-genus species),
and iNaturalist place display names used to resolve Indian states (shows "Could not find place" if unresolved).

## Requirements

* Node.js 20+ (Vercel's default works)
* A free [Supabase](https://supabase.com) project (optional — without it the whole site works except accounts, saving and the dashboard)

## Local setup

```bash
npm install
cp .env.example .env.local     # then fill in the values
npm run dev                    # http://localhost:3000
```

### 1. Database (Supabase)

1. Create a project at supabase.com.
2. Apply the migration — either:
   * open **SQL Editor**, paste the contents of `supabase/migrations/20260101000000_init.sql` and run it; or
   * with the Supabase CLI: `supabase link --project-ref YOUR_REF && supabase db push`.
3. It creates `profiles`, `bookmarks`, `quiz_attempts` and `lesson_progress`, enables **Row Level Security** on all of them (users can only read and
   write their own rows) and removes access for anonymous visitors. Species data is *not* stored in the database.
4. **Project Settings → API**: copy the *Project URL* and the *anon public* key into `.env.local`.
5. **Authentication → URL Configuration**:
   * *Site URL*: your production URL (e.g. `https://snakeatlas.vercel.app`; `http://localhost:3000` for local work).
   * *Redirect URLs*: add `https://YOUR-DOMAIN/auth/callback` and `http://localhost:3000/auth/callback`
     (for Vercel preview deployments also add `https://*-YOUR-TEAM.vercel.app/auth/callback`).
6. **Authentication → Providers → Email**: leave on. Keep "Confirm email" enabled for production; disable it only for quick local testing.

### 2. Environment variables

| Variable | Required | Notes |
| --- | --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | for accounts | Project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | for accounts | The anon key is designed to be public; RLS protects the data. **Never add the `service_role` key to this app.** |
| `SNAKEATLAS_USER_AGENT` | recommended | Identifies your deployment to iNaturalist / GBIF / Wikipedia, e.g. `SnakeAtlas/1.0 (https://your-domain; you@example.com)` |

No other keys are needed: iNaturalist, GBIF and Wikipedia are used through their open, key-free APIs. Nothing secret is hard-coded or sent to the browser.

## Deploy to Vercel

1. Push this folder to a GitHub/GitLab/Bitbucket repository.
2. In Vercel: **Add New → Project**, import the repository. The framework preset is detected as **Next.js**; leave build settings as they are.
3. Under **Environment Variables**, add the three variables above for *Production*, *Preview* and *Development*.
4. Click **Deploy**.
5. Copy the deployed URL into Supabase **Authentication → URL Configuration** (Site URL and Redirect URLs, step 5 above), and redeploy if you changed variables.

CLI alternative: `npm i -g vercel && vercel` (preview) then `vercel --prod`.

Why it is Vercel-safe: no local database or file writes, no native dependencies, every dependency is pure JavaScript, secrets come from environment variables,
all upstream data is fetched on the server and cached by the Next.js data cache (24 h for taxonomy, 6 h for media), and pages that depend on live data render per
request so a temporary upstream outage is never cached as HTML. The first load of an uncached page can take a second or two while data is fetched.

## Smoke-test checklist (after deploy)

1. Home shows a live species count and a "species of the day" photo.
2. `/species`: search "cobra", pick a family, choose a venom group, type "India" in the place box and select it; paginate.
3. Open a species: gallery arrows work, distribution bars load, recordings or an honest "none found" note appear, "Often confused with" links to Compare.
4. `/compare?a=Naja%20naja&b=Ptyas%20mucosa` renders two profiles and a range-overlap note.
5. `/india`: Big Four load; switch to Telangana and Hyderabad; pick a state; try the venom-group chips.
6. `/academy`: open a lesson (works signed out).
7. `/train/photo` (each level), `/train/audio` (quiz or empty state), `/train/exam` (each level + mix).
8. Sign up, confirm by email, sign in. Bookmark and favourite a species, complete a lesson, finish a quiz, then check `/dashboard` and remove an item.
9. Toggle dark mode; resize to a phone width; test the mobile menu.

## Project structure

```
src/
  app/                  routes (App Router) + API route handlers (search, places, quiz, auth callback)
  components/           UI (server components by default; 'use client' only where state is needed)
  lib/
    inat.ts             iNaturalist client (taxonomy, photos, sounds, places, similar species)
    gbif.ts             GBIF distribution (continent / country / Indian states)
    wiki.ts             Wikipedia article → categorised sections
    quiz.ts             photo + audio quiz generators
    taxonomy.ts         family-level venom guide, IUCN labels, Indian states
    content/            academy courses and exam bank
    supabase/           browser client, server client, useUser hook
supabase/migrations/    SQL schema + RLS policies
```

## Security notes

* No secrets in the repository; `.env*` files are git-ignored; only public-by-design keys reach the browser.
* All user data is protected by RLS; the app never uses the service-role key.
* API route inputs are length-limited and validated; `next` redirect targets are sanitised against open redirects; Wikipedia fetches are restricted to
  `*.wikipedia.org`; no `dangerouslySetInnerHTML` is used; security headers are set in `next.config.mjs`.
* Recommended next hardening: a Content-Security-Policy tuned to your domain, and rate limiting (for example Vercel's WAF) on `/api/*`.

## Attribution obligations

Keep the credits that the UI shows: photographer and licence for every photograph and recording (iNaturalist), "Text from Wikipedia, CC BY-SA 4.0"
on species text, and GBIF as the source of occurrence counts.

## Extending

* Per-species venom data: add a table of curated records with citations (for example from the WHO venomous snake database) and read it in `taxonomy.ts`.
* An authoritative India checklist: import a licensed checklist into Supabase and show it alongside the live iNaturalist view.
* More audio: the same `SoundClip` pipeline can be extended with additional open archives, as long as each recording is real and credited.
