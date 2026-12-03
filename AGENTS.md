# AGENTS.md

Guidance for AI coding agents working in this repo.

## What this is

Personal landing page for Hélder Gonçalves — a single-page React + TypeScript
site that mirrors the printed CV. Deployed as static HTML to GitHub Pages at
[helderjgoncalves.github.io](https://helderjgoncalves.github.io). The home
page is pre-rendered to static markup at build time so search engines and
crawlers see real content before hydration.

## Stack

- **React 19** + **TypeScript 7** (strict; `tsc -b` is the lint step)
- **Vite 8** (dev server, client build, SSR build)
- **SASS** with the modern `@use` module system — never reintroduce `node-sass`
  or `@import` for partials
- **Inline SVG** icons via `src/components/Icon.tsx` — do not add an icon library
- **Node ≥ 24** (matches CI; `package.json` `engines.node`)

TypeScript 7 is the native compiler: `tsc` is a Go binary delivered through
per-platform `@typescript/typescript-<os>-<arch>` optional dependencies. Never
install with `--no-optional` or `--omit=optional` — that leaves no `tsc` to run,
and CI resolves `typescript-linux-x64` from the lockfile. The old JavaScript
compiler API is also gone: `import 'typescript'` now yields only version fields,
with the real surface behind `typescript/unstable/*` subpaths. Nothing here uses
it, and it shouldn't need to.

## Common commands

```bash
npm install
npm run dev      # vite dev server at http://localhost:5173 (CSR-only)
npm run build    # tsc -b → vite build → vite SSR build → prerender → dist/
npm run preview  # serve ./dist at http://localhost:4173 (matches production)
npm run lint     # tsc -b --noEmit (no ESLint configured)
npm test         # node --test scripts/dist.test.mjs — checks ./dist (after build)
npm run cards    # re-render public/og/*.jpg from scripts/og-cards/ (manual)
npm run previews # write each trip cover's blurred stand-in into photos.ts (manual)
npm run cv       # rebuild the CV PDFs from cv.ts (manual; see "Downloadable CV")
```

`npm test` asserts the *build output*, not the source: per-route agreement
between canonical, `og:url` and the path the file is served from; non-empty
pre-rendered markup; one parseable JSON-LD block per page; distinct markup per
route; `sitemap.xml` listing exactly the canonicals of the indexable pages; `robots.txt`
advertising it; and that no vendor-prefixed CSS declaration ships without its
standard counterpart (see "Styling rules" — this one is about what the *minifier*
emits, which no source-level check can see).
The domain is read from `dist/CNAME` rather than hard-coded, so
metadata is checked against the host Pages actually serves. It needs
`npm run build` to have run first. There is no unit-test runner and no ESLint —
verification is `npm run lint`, `npm run build && npm test`, and a manual
`npm run preview` check after non-trivial changes.

## Build pipeline (important)

`npm run build` runs four steps in order — preserve this order if you touch
`package.json` or `scripts/prerender.mjs`:

1. `tsc -b` — type-check the project references
2. `vite build` — client bundle into `dist/`
3. `vite build --ssr src/entry-server.tsx --outDir dist/server` — SSR bundle
4. `node scripts/prerender.mjs` — imports `dist/server/entry-server.js`,
   renders `<App />` to a string, and replaces the literal
   `<div id="root"></div>` placeholder in `dist/index.html` with the rendered
   markup, then deletes `dist/server/`

Step 4 also owns all per-route `<head>` metadata and **generates
`dist/sitemap.xml`** from its own `pages` table — that table is the single
source of truth for which routes exist, so there is no committed sitemap to
keep in step. Its tag rewrites throw if a tag they target disappears from
`index.html`, rather than silently shipping a page that describes the wrong
route. The CI checkout uses `fetch-depth: 0` because `lastmod` and the case
study's `dateModified` come from commit dates.

`src/main.tsx` checks `rootElement.hasChildNodes()` and calls `hydrateRoot`
in production (markup present) or `createRoot().render()` in dev (root empty).
Don't break that branching when editing `main.tsx`.

## Repository layout

```
src/
  App.tsx                 # routes: / home page, /cv/, /homelab/, /trips/, /trips/<slug>/, /privacy/
  main.tsx                # client entry; hydrate-or-render based on root contents
  entry-server.tsx        # SSR entry; renderToString(<App />)
  types.ts                # CvData and related interfaces
  data/cv.ts              # CV content (the /cv/ page; the home page takes the name from it)
  data/home.ts            # home page: hero, intro, hobby themes, wonders, cards and meta
  data/homelab.ts         # home-lab case study
  data/photos.ts          # every photo, described once (src, alt, caption, place, size)
  data/tripsPage.ts       # /trips/: title and meta (the cards come from trips/)
  data/privacy.ts         # /privacy/: the privacy notice (see "Privacy and licence")
  data/trips/             # one file per trip + index.ts (the list, checks and helpers)
  components/             # one component per CV section + page components (HomePage,
                          # CvPage, HomelabPage, TripsPage, TripPage), PhotoGrid, PhotoViewer,
                          # SiteNav, Hero, Icon, Section…
  hooks/useReveal.ts      # IntersectionObserver scroll-reveal
  styles/                 # SASS partials (see below)
  vite-env.d.ts
public/                   # static assets copied verbatim (favicon, portrait, og/, fonts/, robots, 404)
LICENSE.md                # content all rights reserved, Inter under the OFL, code non-commercial
scripts/prerender.mjs     # post-build SSR injection + head metadata + sitemap
scripts/dist.test.mjs     # post-build assertions on dist/ (`npm test`)
scripts/og-cards/         # HTML sources for the social cards + `npm run cards`
scripts/cover-previews.mjs # trip covers' inline previews (`npm run previews`)
scripts/cv/build.mjs      # the CV PDFs from cv.ts (`npm run cv`)
scripts/media-guard.js    # Cloudflare cron Worker capping the clips' R2 reads (dashboard, not built)
scripts/contact-worker.js # Cloudflare Worker sending the trip-tips form by email (dashboard, not built)
.github/workflows/deploy.yml  # GitHub Pages deploy on push to main
index.html                # source entry (loaded by `vite dev`); pre-rendered at build
vite.config.ts            # base = '/' (user/org GitHub Pages site)
```

`dist/` is the build output and is git-ignored. Never edit it by hand.

## Editing content

**All CV copy lives in `src/data/cv.ts`** as a single typed `CvData` object.
To update a bullet, tag, role, award, etc., edit only that file. Each other
page has its own data file in `src/data/` (see the layout above). The
components in `src/components/` are presentation-only and shouldn't carry
hard-coded copy.

### The home page and trips

The home page (`/`, `HomePage.tsx`, copy in `home.ts`) is the personal one: a
short `page-hero` with a sunrise breaking over the brand blue. The blue
heroes share three accents (`HeroAccents.tsx`): `HeroGlow` (lights drifting
slowly behind the text, held still under reduced motion), `Highlighted` (one
word of the title in the glow's colours) and `HeroJumps` (glass buttons to
the page's sections). The glow is equally strong on every hero (a softer
one on `/trips/` was tried and read as a mistake), and each theme sets how
it mixes in (`--hero-lights-*`): the dark navy lets it glow as is, while
the light theme's bright blue would turn it into a grey smudge, so light
gives it more colour and blends it hard-light. Warm (`$sunrise-*`) on the
personal pages: home and `/trips/`. Cool (`$aurora-*`) on the work ones: home lab
(glow and its title's "Home Lab") and CV (glow only; never a highlight on
the name). Jumps are the home page's alone: on the home lab they read as
more CTAs of the same weight, and neither work page is long enough to need
them. The home hero has the title with its `highlight` word in the sunrise
colours, a one-sentence `thesis` and glass `jumps` to
the sections. Keep it that brief, without a paragraph of intro, and modest:
a row of big numbers (trips, countries, highest summit, wonders seen) was
tried and read as bragging. Then an overview of hobbies —
travel, riding, photography — a few photos each, with the wonder goals
between them; it closes with cards to Trips and Home lab ("Elsewhere").
No work on it: no job, employer or CV card (the CV stays in the top bar,
which is the same on every page). Keep the hero short: a full-bleed photo hero was tried and
was too much picture before the photos. The name, portrait and contacts
(email, phone, LinkedIn…) are the CV's alone (`Hero` is only on `/cv/`); the
footer keeps GitHub and LinkedIn. Off the clock used to be its own
page, `/off-the-clock/`, behind a CV-style front page; that address is gone
and 404s. Travel is one of the hobbies, so its depth lives elsewhere: `/trips/`
(`TripsPage.tsx`) is the travel index, and each trip has its own page
(`/trips/<slug>/`, `TripPage.tsx`). Don't grow the home page's themes into a
camera roll — add the photos to a trip instead. Trips is in the top bar and
has a home-page card; the Travel section links to it too.

- **Photos** are described once, in `src/data/photos.ts`. Pages pick from that
  catalogue, so a photo shown in two places can't drift apart.
- **A trip** is a file in `src/data/trips/` registered in `trips/index.ts`
  (oldest first). That's all: routing, prerendering (with `TouristTrip`
  JSON-LD), the sitemap, the cards on `/trips/` and the home-page card's
  counts follow from the list. A bigger trip's title describes it ("From the
  glacier to the towers") and sets `place` to the name people plan by
  ("Patagonia"): that fills "Heading to …?", the viewer's trip link and the
  front of `meta.title`. The eyebrow lists countries only. Titles use "and",
  not "&".
- **One page per destination** someone would plan as a trip: a region that
  spans borders stays one page (Patagonia), while one journey through two
  rich countries becomes two (Peru, Bolivia). Trip pages don't link to each
  other; each leads back to `/trips/`.
- **Stops** are in travel order. A base with several day hikes gives each
 trail its own stop, with the base as its `area` (El Chaltén's three trails):
 the route folds consecutive trails into one ordinary card for the area
 (`Country · 3 trails`), so every card keeps the same size; below, the
 area gets one photo section with each trail under its own heading; and
 the cards on `/trips/` show only the area's name. A stop without photos still shows on the
  numbered route but gets no section. `note` and the trip's `practical` notes
  are hidden while empty — leave them empty rather than invent copy.
- **Curiosities** (a stop's `note`) are one to three per trip (up to five on a
 long one, a dozen stops or more, spread down the page), never on
 neighbouring stops: something about the place that makes people want to
  go, never logistics (those stay in the email offer). `PhotoGrid` sets one as a labelled card: on desktop in the
 two cells a last row of one photo leaves open, level with the photo's top
 edge (never in a single open cell: a note needs at least two thirds of the
 width); otherwise as a band at the middle row break when there are two or
 more rows, so it separates them; as a band under the photos after a single
 row and on phones. Facts are
  checked and the wording is fresh, like every other line.
- **Why go** (`highlights`) sits between a trip's hero and its route: about
 four short reasons to go, each a title and a sentence or two. They may cover
 places without photos (the trips went further than the photos show), and
 they follow the never-copy rule below. Hidden while absent.
- **`/trips/`** is an informative index, not another photo wall. Trips marked
  `featured` get a big card (cover, countries, title, summary, route);
  keep that to a couple. Every other trip gets a compact card under "More
  trips" — cover, countries, title — grouped by the trip's `region` (order set by `regions`
  in `trips/types.ts`; add a region there when a trip needs one), so the page
  still scans with dozens of trips. Within a region, cards follow the list.
  Cards lead with the trip's title under its countries; a place-first card
  (the place big, the title under it) was tried and stacked too many
  headings. The hero leads with the mood, not counts (a count-led line was
  tried and read like a spec sheet). The cover is the trip's own `cover` (one of its stop
  photos, with a `focus` for the 3:2 crop) — the build throws if it isn't.
 The same cover opens the trip page full-bleed (`TripHero.tsx`), with the
 title and summary on a frosted band that blurs the photo behind them; the
 band is sized by the text, so a long summary on a phone stays legible. On
 screens wider than 2.1:1 the photo stops widening and sits centred, each
 side carrying it on with a softly blurred mirror of itself (the seam's
 pixels match, so it reads as the picture continuing), so ultra-wide
 monitors don't crop a portrait cover to a thin slice. Pick a cover with its subject in the upper half, since the
 band covers the foot. On phones the hero is about the cover's own shape
 (kept short enough that the next section peeks in below it) and the band
 takes its lower half, with a shorter fade there, so a subject in the middle (Patagonia's
 Cuernos) hides behind it there; the cover's `phoneZoom` enlarges the photo
 from its foot below md, trimming sky and sides to lift the subject clear
 (1.35 for Patagonia; much more and the top of the subject goes). It applies
 to short landscape windows too: there the band covers even more, and the
 zoom trims the subject's top a little but keeps it in view. The hero
 offers the cover only up to its 2048 copy (the band covers its foot, so
 the 2880 adds little there), and until that arrives shows the cover's
 `preview`, a 32 px JPEG inlined in the page and blurred, since an AVIF
 draws nothing until it has fully downloaded. `npm run previews` writes it
 into `photos.ts`; the build throws while a cover has none, so re-run it
 when a trip's cover changes.
  The page is for people planning a trip; the **wonder goals** (the New Seven
  Wonders and the classic Seven Natural Wonders, `home.goals`) are
  personal, so they stay on the home page. Each goal's `after` names the
  photo theme it follows (Wonders after Travel, Natural Wonders after Ride),
  so photo and text sections alternate.
- **Travel** on the home page is a handful of favourites ending in an "All
  trips" link — the trips themselves live on `/trips/`, so don't rebuild a
  per-country grid there. Arrange photos by hand: wide first, similar poses
  (like the two open-arms shots) not side by side. A photo may appear only
  once per page (its tile id is the file name).
- Theme photos on the home page open the viewer in place (no navigation),
 whose caption links to the photo's trip when it has one.
- A photo can be linked: `/trips/<slug>/#<photo id>` (or the home page's, `/#<photo id>`)
 opens the viewer on it, and while the viewer is open the address names the
 photo on screen, so copying it shares that photo (`linkable` on
 `PhotoViewer`). The address is replaced, never pushed, so Back leaves the
 page. The id is the tile's own, so renaming a photo's file breaks its links.
- `/trips/` and every trip page close with `TripHelp`, a quiet offer of free
  tips by email (copy and its own address, `travel@`, in `tripsPage.help`). Trip pages
  also say it once under the route, a single line, so a long run of photos
  doesn't hide the offer. Its "just ask" and the closing "Email me" are
  mailto: links until the page's script runs; then each opens the same short
  form right where it is (`TripHelpForm`; jumping to the foot of a long trip
  page lost the reader's place). Both take the page's width (the closing
  offer's words and rule keep their narrow column above it), in two halves from md up (the message beside email and name, the second
  half starting under the route's third card), since a narrow column there
  sat stranded beside empty space. There the message box never drags shorter than its column,
  so it ends level with the name field; dragged or written taller (it grows
  with its text, up to 24rem), the extra goes under the name, never into the
  fields beside it. While open, the route's line heads it,
  with a Close pill at its end (a round × on phones, where the line wraps and
  the worded pill squeezed it; Esc closes either form; a × in the card's
  corner was tried and floated over the first row). The two places are one
  form: only one is open at a time (opening one folds the other away) and
  they share one draft. Closing keeps what was typed, so reopening either
  brings it back until the page is left; only a send that succeeds clears it. A field's error sits on its label line, and fields side
  by side share that row (subgrid), so an error never shifts the alignment. A mailto: does nothing on a computer
  without a mail app:
  email, message, and name and trip as optional fields (a trip page fills in
  its `place`), with the address under it as a link for anyone who'd rather
  use their own mail. It posts to `scripts/contact-worker.js`, a Worker
  pasted into the Cloudflare dashboard (not built) on `contact.hgoncalves.uk`,
  which turns junk away (a hidden field, a minimum fill time, a rate limit,
  a look at the message, then Turnstile in interaction-only mode, loaded
  only once the form opens) and emails the rest through Email Routing,
  replying to the visitor (an HTML letter in the site's palette, no images,
  following the mail app's light or dark theme, with a plain-text copy). The build warns while `form.siteKey` is a
  Turnstile test key. Keep it a friend's offer: nothing more in the form, no
  pricing, nothing in the top bar.
- Never copy or closely paraphrase other sites' travel copy (tour operators,
  guides, blogs), even translated. Their pages may inform which stops exist,
  never the wording or the images in it; every line here is written fresh.
- Trips carry no dates — no months, years or "last spring". Durations
  ("three weeks") are fine.
- **Sample photos** (`sample: true` in `photos.ts`, gradient JPEGs named
  `sample-*.jpg`) hold a trip's place until its real photos arrive; the
  build prints a ⚠ line listing those trips. While any remain, `/trips/`
  ends its intro with a quiet line saying a few trips still await their
  photos (not a badge by the title, which made the whole page read as
  unfinished), and those trips add "Photos soon" to their eyebrow
 (`tripsPage.wip`, `tripEyebrow`); both disappear on their own once
 the last sample is replaced. Until then such a trip's page is also
 `noindex, follow` and left out of the sitemap, since placeholder photos
 make it a thin page in search.

Each photo ships at several sizes, all made from the phone original, as AVIF
(`avifSrc`, taken through `<picture>`), plus a JPEG at 800 and 2048 px only.
The JPEGs are for Safari before macOS 13 (which can't decode AVIF), crawlers,
the JSON-LD and the no-JS link; phones and big screens all get AVIF, so the
other sizes don't need one:

| Path | Long side | Used by |
| --- | --- | --- |
| `public/photos/<trip>/800/<name>` | ≤800 px | grid tile (`src`) |
| `public/photos/<trip>/1280/<name>.avif` | 1280 px, AVIF only | viewer, phones |
| `public/photos/<trip>/2048/<name>` | 2048 px | viewer, laptops; the tile's link (`largeSrc`) |
| `public/photos/<trip>/2880/<name>.avif` | 2880 px, AVIF only | viewer, 4K/5K |

Photos are filed by trip, then by size: `<trip>` is the trip's slug, or
`other` for a photo no trip shows (the hobby shots), and each size folder is
named for its long side (`sizedSrc`). The build throws if a photo's folder
doesn't match the trip whose stops list it, so moving a photo to another trip
means moving its files too (which changes its URL). A lowRes photo or sample
keeps its one viewer copy in `2048/` even though it's smaller.

The viewer (`PhotoViewer.tsx`) offers its sizes through `srcset`
(`largeSrcSet`), so each screen fetches the one it needs. It sizes each photo
from its shape (`--aspect`), not from the file, and shows the grid tile —
usually already in the browser's cache — as the background until the full
copy arrives, so it never opens empty on a slow network. When the visitor has
turned on Save-Data (`navigator.connection.saveData`), it offers nothing over
1280 px, skips preloading the neighbours and doesn't auto-play clips. It
deliberately doesn't guess from connection speed: Safari doesn't report it,
and the estimates are unreliable.

- **JPEG:** `sips -s format jpeg -s formatOptions 82 -Z <size>`, then strip
 as below.
- **AVIF:** from a lossless PNG (`sips -s format png`, resized), encoded with
 `avifenc -q 80 -d 10 -y 444 -s 4 --ignore-exif --ignore-xmp -a tune=ssim`
 (Homebrew `libavif`). That keeps the JPEG's detail at about a third less
 size, with full-resolution colour; `avifenc` turns the Display P3 profile
 into AVIF's colour tags. ffmpeg's SVT-AV1 is built for video and keeps
 visibly less texture in stills.
- **Orientation:** iPhone HEICs often store their pixels sideways with
 `Orientation: 6`. `sips` keeps that tag while writing sideways pixels, and
 stripping drops it, so rotate with `sips -r 90` first — then strip the tag
 from the PNG too, or ffmpeg and `avifenc` will rotate it a second time.
- **Exceptions:** a photo with no original keeps the one JPEG it has in
 `2048/` and is marked `lowRes` (no AVIF, no other sizes); one whose
 original is under 2880 px sets `originalLong` and skips the 2880 copy.

The build throws if any of these copies is missing, and `npm test` fails if a
page references a `/photos/` file that isn't in `dist/`. The viewer is a native `<dialog>` with
previous/next, arrow keys, swipe and Esc — deliberately no auto-advance.
A swipe up or down closes it, the photo following the finger as the page
shows through; over a clip's showing controls only a clearly vertical drag
counts, and a sideways one is left to the scrubber. On phones that replaces
the close button, which is hidden from sight only, so Tab and screen readers
still reach it; elsewhere it stays, in a margin that costs the photo nothing.
It is laid out by the screen's shape, photo first, and nothing ever sits on
the photo (a clip's own controls would be covered), and the controls never
move from one photo to the next: the layout is chosen once for the gallery
and the screen (only a resize changes it), the caption is pinned to the
foot with the photo centred above it, and the arrows sit level with the
caption's last line, so one that wraps doesn't move them. The component picks
whichever of two layouts shows the gallery's photos bigger in total
(`chooseLayout`, set as `data-layout`): *stack* puts the arrows either side
of a two-line caption below the photo (the title with the counter, then the
place on its own line, since it's the long one), with close above it or beside it in a side
margin, and wins when width holds the photo back (phones in portrait, a wide
clip in a squarish window); *side* puts close and the arrows in the side
margins and the caption on one line, and wins when height does (phones
turned sideways, short windows, laptops). Phones in portrait let the photo
run edge to edge; from md up it keeps a margin. The photo takes whatever height the caption leaves (the
component measures it into `--caption-h`), so there's no fixed allowance to
keep in step with the caption.

**Videos** are photos with a `video` (a clip at `media('<name>.mp4')`): the
photo is the grid tile and poster, and the clip downloads only once it is the
item on screen in the viewer — never on scroll — and plays muted and on a
loop, with the sound one tap away in the controls. While it plays on its own
the controls stay off the picture; a tap, a mouse move or keyboard focus
brings them back, and they show whenever it isn't playing (loading, autoplay
blocked).
Pressing play hides them after a second, sooner than the browser's own wait. If the clip fails to load (say the
media kill switch is on), the viewer shows the still with a quiet note
(`videoUnavailable`) instead of a dead player; moving away and back retries.
A browser that can play neither copy (`canPlayType`) gets the still straight
away, with `videoUnsupported` instead, since retrying won't help.
The poster's AVIF (`avifSrc`) is HDR, cut from the clip, so it matches it.
It is the `<video>`'s background, and its `poster` everywhere but WebKit
(Safari, every iOS browser): there a clip with a poster that didn't autoplay
(a photo link opened without a tap, Low Data or Low Power Mode) runs its clock
on play but keeps the poster on screen (WebKit bug 300990). Chrome needs the
poster, since it paints a poster-less clip grey over its background.

Each clip ships twice, both made from the phone original (never from an
earlier encode) and both 1080p, 10-bit HLG HDR with the original's colour tags:

| Copy | Encoder | Plays on |
| --- | --- | --- |
| `<trip>/av1/<name>.mp4` | `libsvtav1 -preset 4 -crf 32 -svtav1-params tune=0` | Chrome, Edge, Firefox; Safari on M3+ Macs and iPhone 15 Pro+ |
| `<trip>/hevc/<name>.mp4` | `libx265 -preset slow -crf 24 -tag:v hvc1` | every Apple device, Chrome/Edge with hardware HEVC |

The viewer lists AV1 first and HEVC second as `<source>`s with codec strings,
so each browser downloads only the one it can play. Don't drop either: AV1
alone leaves M1/M2 Macs and most iPhones without the clip, and HEVC alone
leaves Firefox and many Chrome installs without it. The settings were picked
on `paine-massif` by VMAF against the original (about 95 for both, half the
phone's bitrate); the phone's own 21 Mbps encode buffered on slow
connections. Clips are 60 fps by default; drop to 30 only when Hélder asks
for it on a specific clip (so far only `paine-massif`, a slow scene). Keep a
60 fps clip's own timestamps (`-fps_mode passthrough`): iPhone clips stretch
one frame by a tick every ~217 frames, and ffmpeg's default constant-rate
output then doubles one frame and drops another, a visible stutter. When
scoring with VMAF, pair frames by number (`setpts=N/(60*TB)` on both inputs),
not by timestamp, or the scorer misaligns them and reports a false loss. Drop all metadata
(`-map_metadata -1`, video and audio streams only: iPhone clips carry GPS in
data tracks); `ffmpeg` turns sideways portrait clips upright when it
re-encodes. Dolby Vision's extra layer isn't kept; HLG is the HDR every
screen understands. `compare/originals.tsv` (local, not committed) maps every
published photo and clip to its phone original, with each clip's cut.

Clips are **not in the repo**. Cloudflare's terms forbid serving video through
its proxy unless it comes from R2, so they sit in the R2 bucket `videos`,
filed like the photos (`<trip>/<codec>/<name>.mp4`; `photo.video` is just the
name, and the trip comes from the photo's folder), served straight from the
bucket on its custom domain, `media.hgoncalves.uk`, behind Cloudflare's cache.
To add a clip, upload it to the bucket by hand (with `Content-Type:
video/mp4`). No Worker sits in front: one capped each response at 4 MB
because streams through it crawled, made every request an R2 read, and
buffered on slow connections. The `r2.dev` URL stays off; the custom domain
is the only way in, and the zone's rules on it carry the limits:

- **Cache Rule** on the media host: eligible for cache, edge TTL a month,
 browser TTL a week. A re-encode keeps its name, so purge its URLs after
 replacing one; browsers can't be purged, which is why theirs stays a week.
 Cache hits aren't R2 reads. The edge TTL covers a 404 too, so a clip
 requested before its upload (a local preview with the new entry) keeps
 answering 404 until its URL is purged: check every new URL after uploading.
- **WAF custom rule `media hotlink`** blocks requests to the media host with a
 query string, a path not shaped `/<trip>/av1|hevc/<name>.mp4` (lower case,
 no `//`), or a Referer that isn't the site or `localhost`: each odd variant
 would miss the cache and read R2. A missing Referer is let through, since
 some privacy settings strip it. A made-up name of the right shape still
 reaches R2 as a 404; the kill switch is the backstop for that. Clip names
 must stay lower case to pass.
- **WAF custom rule `media kill switch`** blocks every request to the media
 host. It rests disabled; `scripts/media-guard.js`, a cron Worker pasted into
 the dashboard (not part of the build), turns it on once the account's Class
 B reads for the billing period pass 90% of the free tier, and off when a new
 period starts. R2 has no spending cap, so this is the cap — a soft one, as
 the check runs every ten minutes on lagging analytics. The rule's
 description is how the guard finds it, so don't rename it.

Photo captions on the home page follow one format: `caption` is the place's
proper name, `place` is `Country · one short detail`. Omit `place` rather than
fill it with something else. `PhotoGrid` stretches a stranded last photo across
both columns on phones, so any count works, but desktop (three columns) reads
best when each section fills its rows — a `wide` photo counts as two.

The shape is defined in `src/types.ts` — the compiler will catch missing
fields when adding new entries. If you genuinely need a new field, update
`types.ts` first, then `cv.ts`, then the component that renders it.

### Privacy and licence

`/privacy/` (`PrivacyPage.tsx`, copy in `privacy.ts`) is a formal privacy
notice under the GDPR, naming the site's owner, a private individual in
Portugal, as controller.
It is reached from the footer and from a quiet link in the trip-tips form,
never a banner or popup: the site needs no consent, because it sets no cookies,
runs no analytics and keeps the theme choice only in the visitor's browser.
It is `noindex` and borrows the home page's social card.

The notice states what the site actually does, so it has to change with it.
Anything that sends visitors' data somewhere new (an analytics script, an
embed, a font or script from another host, a new form field) needs a line
there first, and some (analytics, embeds) would need consent, which this
site deliberately avoids. The only hosts a page may contact are its own,
GitHub Pages, Cloudflare (`media.`, `contact.` and Turnstile). That is why
Inter is self-hosted from `public/fonts/` rather than loaded from Google
Fonts, which hands every visitor's IP address to Google: don't bring that
link back. The social card templates may keep Google Fonts, since they only
run locally. The notice promises messages are deleted within
twelve months of the last exchange.

`LICENSE.md` reserves all rights to the content (photos, clips, the CV, the
written copy, name and likeness), credits Inter under the SIL Open Font License
(its text ships beside it as `public/fonts/OFL.txt`, as the OFL requires) and
puts the code under the PolyForm Noncommercial License 1.0.0: free for any
non-commercial use, never MIT or another licence that allows commercial use.
Text and data mining (AI training included) is reserved under Article 4(3) of
Directive (EU) 2019/790, which needs a machine-readable opt-out: the AI
crawlers blocked in `public/robots.txt`, `public/.well-known/tdmrep.json`
(TDMRep, covering every file, images included; the deploy sets
`include-hidden-files` so it ships) and the `tdm-reservation` meta tag in
`index.html`. Keep all three (`npm test` checks the last two).

Only search engines may crawl the site. Every AI crawler is blocked in
`robots.txt`: training crawlers, and AI search tools and their fetchers alike
(OAI-SearchBot, ChatGPT-User, Claude-User, PerplexityBot…). Add new ones as
they appear. Fetches a person triggers by pasting a link into an assistant
ignore `robots.txt`, and GitHub Pages can't block them.

### Downloadable CV (`public/helder-goncalves-cv.pdf`)

The `/cv/` hero has a "Download CV" link (`CvDownload.tsx`, `<Hero showDownload />`;
`Hero` is the CV's alone now) — a pill under the title from md up,
one more round icon in the contacts row on phones — that links to
`/helder-goncalves-cv.pdf`, served verbatim from `public/`. **`cv.ts` is the
canonical source**; the PDF is a printable mirror of it. When the content of
`cv.ts` changes in any user-visible way, run `npm run cv` and commit the new
PDF so both stay in sync. Keep the filename stable (`helder-goncalves-cv.pdf`) —
versioned names like `CV-2026-v2.pdf` would break the saved download URL.

`npm run cv` (`scripts/cv/build.mjs`) prints the PDFs with an
already-installed Chrome (override with `CHROME=/path/to/binary`), like
`npm run cards`, and deliberately sits outside `npm run build`. They are
built for applicant tracking systems: one column, real text, standard
headings, employers and schools as text rather than logos, exactly two A4
pages (the script throws otherwise), and a two-line running header atop page
2 so parsers that join pages keep the next role's title. Chrome writes
variable web fonts as Type3, which parsers can't read, so the PDFs use
Helvetica; don't add a web font. The design (a thin blue bar, the round
portrait, contact icons, hairline section headings, a left column carrying
dates and labels, a highlights strip, labelled bullets) is decoration around
real text, so it costs parsers nothing — with two traps. Chrome writes
positioned elements (`position: relative/absolute`) to the PDF after
everything else, which moved every job title to the end of the text: keep
decoration in flow. And letter-spacing over about 1pt makes extractors read
capitals as separate letters ("S U M M A R Y"), so no heading is recognised:
keep tracking under 1pt.

The script builds one PDF, the public download
`public/helder-goncalves-cv.pdf`: the site's own profile and experience
bullets, and **no phone number**. The repo
and the site are public, so the phone never goes in `cv.ts`, the script or
any committed file. The tailored versions sent to recruiters (with the phone)
live in a private copy of this repo that is never pushed; nothing of them
belongs here. A bullet's `id` is how those versions pick it; the public PDF
shows every bullet that isn't hidden.

The profile in `cv.ts` feeds both the page and the PDF. Its `highlights`
(four figures) close the page's Profile section as one card
(`Highlights.tsx`) and form the PDF's strip; a figure never wraps, so keep
each short ("~15% → ~3%" is the longest that fits a quarter of the column).
The `tagline` and the working `hours` are the PDF's alone: the hero shows
the role and a short `location` beside a pin, since a longer line there
wrapped badly.

**Hide only unique information.** An item with `hidden: true` stays on
record but renders nowhere: not on the site, not in any PDF. It is only for
information that appears nowhere else and is kept off the CV, either for
lack of space (so it isn't lost when the two-page limit forces a cut) or
because showing it would weaken the CV. Anything that restates a shown
item is deleted: a new wording replaces the old one (Git keeps the
history), so `cv.ts` never holds two versions of the same bullet.
Certifications take `hidden` too: both are real but would weaken the CV,
so both are hidden, the `/cv/` page drops its Certifications section and
the PDF's heading reads "Leadership & Awards" without them; un-hiding one
brings both back. Hide through the data, never by deleting the component
that renders it.

Awards are one list (`honours` in `cv.ts`), newest first, under one heading
(`honoursHeading`) on the page and in the PDF. Each entry is a bold title,
its context and a one-line description that starts with a name. An entry
from an event is titled by the work, its context saying what happened there
("Winner at OutSystems Open Days"); an award with no work behind it is
titled by the honour ("Top Performer Award", "OutSystems, company-wide"). A
bold "Winner" was tried and said nothing.

### Social cards (`public/og/`)

Every page has its own 1200×630 card, committed. The photo cards mirror
`TripHero`: the photo full-bleed, cropped at its `focus`, the words on the
same frosted band over its foot. CV and home lab have no photo to
lead with, so they keep their fuller copy (role, focus, stack) over a
generic blurred backdrop — soft colour light in the hero's blue, not a
photo — which gives them the photo cards' depth without inventing a picture:

| Card | Template | Page |
| --- | --- | --- |
| `home.jpg` | `photo.html` | `/` (`home.meta.card`) |
| `cv.jpg` | `home.html?eyebrow=…` | `/cv/` |
| `homelab.jpg` | `homelab.html` | `/homelab/` |
| `trips.jpg` | `photo.html` | `/trips/` (`tripsPage.meta.card`) |
| `trip-<slug>.jpg` | `photo.html` | each trip, with its `cover` |

The sources are plain HTML in `scripts/og-cards/`, rendered by `npm run
cards`, which screenshots them with an already-installed Chrome (override
with `CHROME=/path/to/binary`) and re-encodes the photo cards as JPEG with
`sips`. This is deliberately *not* part of `npm run build`: no
headless-browser dependency gets added for an asset that changes a few times
a year. Instead the build throws when a page's card is missing, so a new trip
fails until `npm run cards` has run. Re-run it when a trip's title, countries
or cover changes, too — the build can't tell a card is stale.

`photo.html` takes its copy and photo from the data files (through a
throwaway SSR bundle), so trips need nothing in the script. The home and
`/trips/` cards use photos that are never a trip's cover, so no two cards match.
Sample trips get a sample card until their photos arrive. The CV and
home-lab copy is in their templates and duplicates a little of `cv.ts` /
`homelab.ts` — when a name, role, or thesis changes there, update the
template too.

Photos under `public/photos/` are resized for display and stripped of all
metadata except the colour profile before they are committed
(`exiftool -all= -tagsfromfile @ -icc_profile`), so no GPS or camera data ships.
Then every copy, JPEG and AVIF, gets the copyright notice written back in
(`exiftool -@ scripts/copyright.args <files>`): creator, rights, a link to the
privacy page's copyright section and a PLUS data-mining prohibition, so the
notice travels with any downloaded copy. `npm run cards` does the same to the
social cards; the portrait carries it too. Sample photos don't.

## Styling rules

SASS partials in `src/styles/`:

- `_variables.scss` — raw palette + theme tokens as CSS custom properties
  (light by default, dark via `[data-theme='dark']` or `prefers-color-scheme`)
- `_mixins.scss` (media queries, gutters, the interaction families), `_reset.scss`
- Shared blocks: `_layout.scss` (`.container`), `_nav.scss` (nav, theme
 toggle, ☰ menu), `_heroes.scss` (`.page-hero` and the hero accents, which
 the CV's hero uses too), `_section.scss` (`.section` and its scroll reveal),
 `_footer.scss`, `_gallery.scss` (`PhotoGrid`), `_viewer.scss` (`PhotoViewer`)
- One partial per page for the blocks only it uses: `_cv.scss` (its `.hero`
 too), `_home.scss`,
 `_trips.scss` (`/trips/` and the trip pages), `_trip-help.scss` (the tips
 offer and its form), `_homelab.scss`
- `main.scss` — entry; uses `@use` for partials, shared ones first. The order
 is part of the cascade (`.home-hero` and `.trip-cover` override `.page-hero`
 at equal specificity), so a page partial never goes before a shared one

A new block goes in the partial of the page that uses it, or in a shared one
once a second page needs it. Don't bring back a catch-all `_components.scss`.

Conventions:

- Use `@use 'variables' as *;` at the top of partials. Do not use `@import`.
- **Never hand-write vendor prefixes.** Vite minifies with Lightning CSS and
  adds the prefixes required by `build.target` (currently chrome111, edge111,
  firefox114, safari16.4, ios16.4). Authoring a prefix yourself makes Lightning
  CSS treat the pair as one declaration and keep only the prefixed form — that
  is how `.nav`'s `backdrop-filter` shipped as `-webkit-` only, which Chromium
  does not alias, so the nav blur worked in Safari and not in Chrome. Write the
  standard property alone; `npm test` fails if a prefixed declaration reaches
  `dist/` without its standard counterpart. `-webkit-font-smoothing`,
  `-moz-osx-font-smoothing`, `-webkit-user-drag` and `-webkit-text-fill-color`
  are the exception — they have no standard form. The last keeps an autofilled
  field's text in the theme (browsers force it black on pale yellow). The last one is what stops Safari dragging a link;
  `draggable="false"` is enough for an image, and Safari ignores it on `<a>`.
- Colours that change with theme should reference the CSS custom properties
  (e.g. `var(--color-text)`) or the SASS aliases at the bottom of
  `_variables.scss` (`$color-text`, `$color-accent`, …). Reach for raw palette
  vars (`$blue-700`, `$ink-900`, …) only when the colour is intentionally
  fixed across themes (hero gradient, focus-ring `rgba()`, `::selection`,
  print overrides).
- The brand blue is `$blue-600` (primary) / `$blue-700` (accent-dark) — change
  these to rebrand; the rest cascades.
- Print stylesheet (in `main.scss`) forces the light palette regardless of
  `data-theme`. Don't break that when adjusting dark-mode tokens.

### Interaction vocabulary

Every interactive element belongs to one of eight named families, each a mixin
in `_mixins.scss`. **Never invent a ninth at the call site** — that is how the
same affordance ended up with three different hover states across two pages.
Reach for the mixin; if nothing fits, add a family here and document why.

| Family | Mixin | Used by | Hover |
| --- | --- | --- | --- |
| Action link | `action-link` (+ `action-link-primary`) | "View case study", "Live status page" | accent text + accent rule |
| Prose link | `prose-link` | `.homelab-stack__note a`, `.footer a`, `.trip-help__back a` | accent → accent-dark |
| Nav control | `nav-control` | `.theme-toggle`, `.nav__menu`, `.trip-route__ask-close` (closing the form under a trip's route) | accent tint deepens, border firms, press scales |
| Hero button | `hero-button` | `.hero__contact`, `.hero__download`, `.homelab-cta`, `.hero-jumps__link`, `.viewer__button`, `.viewer__link` | white glass brightens, lifts 1px |
| Nav link | — (`.nav__links a`, `.privacy__toc a`) | `SiteNav` page links (every page; below md they live in the ☰ panel, which closes on Esc, an outside tap or a link) and the privacy notice's contents list | soft → accent; the current page rests in accent |
| Card link | `card-link` | `.door` (home-page cards), `.trip-card` (`/trips/`), `.gallery__link` (photo tiles), `.trip-route__card--link` (a trip's route stops, to their photo section; on phones, where the route is a path rather than cards, only the name turns accent) | card lifts 2px, shadow deepens, inner action line turns accent |
| Primary button | `primary-button` | `.trip-help__email` ("Email me" closing the trip pages, then the form's "Send") | fill deepens to accent-dark, lifts 1px, gains a shadow |
| Text field | `text-field` | `.trip-help__field` inputs (the trip-tips form) | border firms on hover; accent border and a soft ring on focus |

`card-link` exists because the home-page doors are whole-surface targets: a
lone underlined link inside a card left most of the card dead to clicks. Its
action line is a `<span>` styled with `action-link`, never a nested `<a>`.

#### Buttons

Every button is a pill (`$radius-pill`), `$fs-sm` at weight 600, usually with
an icon before the label. What changes is colour, and **the surface picks
it, not the importance**: a primary button is the inverse of what it sits on.

| Surface | Primary | Secondary |
| --- | --- | --- |
| Blue hero (brand blue in both themes) | `.homelab-cta--primary`: solid white, `$blue-700` text | `hero-button`: white glass (`.homelab-cta`, `.hero__contact`, `.hero__download`) |
| Themed page (`--color-bg`) | `primary-button`: solid brand blue, the pill pair | a link (`action-link` or `prose-link`), never a second button |

So the home lab's white pill and the trips' blue pill are the same role in
the same shape. They differ because their backgrounds do:

- On the blue hero, white is the strongest mark there is. A blue button would
  sink into the gradient, which is also why the hero's glass buttons use
  `rgba($white, …)` instead of accent tokens.
- On the page, white is no mark at all in the light theme (white on
  `#f7f9fc`) and a glaring slab in the dark one, so the strongest mark is the
  brand blue. `primary-button` takes it from the pill pair (`--pill-bg` and
  `--pill-text`) rather than a new colour: `$blue-600` with white text in
  light (5.3:1), `$blue-400` with `$ink-900` in dark (6:1), the same
  combination the tag pills already use. Hover deepens it to
  `--color-accent-dark`, which keeps the contrast in both themes.

`primary-button` exists because the email offer closing `/trips/` and each
trip page is the one thing those pages ask of the reader, and an underlined
link beside another couldn't say so: a muted second link read as disabled.
Rules for both primaries:

- One per view, or it stops meaning "this one".
- On the hero, a glass secondary can sit beside the white primary (the home
  lab's row): glass against solid is a clear enough difference. On the page,
  the primary stands alone. Its secondary goes on its own line below as a link
  (the trip page's "‹ All trips"), because there is no outline or glass button
  for themed surfaces, and adding one would start a second, competing button
  style.
- Don't use a white pill on the page or a blue pill on a hero, even to "match"
  the other page. Each one only works on its own surface.

The families own *interaction*, not geometry: callers keep their own size,
padding, radius, and resting colour. Two rules that follow from that:

- `nav-control` deliberately doesn't set text colour. The theme toggle and
  menu button add their own accent-on-hover because they rest muted.
- The top bar is identical on every page — no page-specific buttons. A control
  that appears on some pages and not others shifts its neighbours as you move
  between pages, which reads as a glitch.
- `hero-button` uses `rgba($white, …)` rather than accent tokens. Both heroes
  stay brand-blue in either theme, so a themed accent would sink into the
  background — this is one of the sanctioned uses of raw palette values.
- `prose-link` doesn't set `font-weight` either. Add `600` when the link sits
  mid-sentence and has to be findable in body copy (the stack note); leave it
  alone in a row that is mostly links (the footer), where bolding every one
  makes a deliberately quiet line shout.

## Theming

- `index.html` runs a tiny synchronous script in `<head>` that reads
  `localStorage.theme` and sets `data-theme` on `<html>` **before first paint**
  to avoid a flash of the wrong theme. Don't move it out of `<head>` or make
  it async.
- A second head script adds `js-reveal` to `<html>`, which is what lets
  sections start hidden for `useReveal`'s fade-in, and removes it if the
  bundle fails to load or throws. Without that, a page cached from before a
  deploy (GitHub Pages lets browsers keep HTML for 10 minutes, and it names
  a bundle the deploy deleted) showed nothing below the hero. Don't gate the
  hidden state on `scripting: enabled` again: that says the browser can run
  scripts, not that ours did.
- `ThemeToggle.tsx` is a two-state toggle: a click always flips the theme on
  screen. A first visit follows the system; a choice that differs from the
  system is saved to `localStorage`, and flipping back to the system's theme
  clears it so the page follows the OS again. The saved choice is also cleared
  whenever the system comes round to match it (on load, and live via a
  `prefers-color-scheme` listener), so picking dark by day doesn't pin dark
  the next morning for someone whose OS switches automatically. Don't reintroduce a third "auto"
  click — a click that changes nothing visible reads as a bug. The icon is
  chosen in CSS (same selectors as the palette), so it is right before
  hydration and the component holds no state.
- The hero gradient stays brand-blue across themes by design.

## Deployment

`.github/workflows/deploy.yml` builds on push to `main` (or
`workflow_dispatch`), runs `npm test` against the freshly built `dist/`, and
publishes it via the GitHub Pages action. The test step sits between the build
and the upload deliberately: the deploy goes straight to production, so a page
that describes the wrong route has to be caught before the artifact exists.
Repo Pages source must be **GitHub Actions** (not "Deploy from a branch") —
the legacy mode would serve the source `index.html` referencing `/src/main.tsx`,
which only resolves under `vite dev`, producing a blank page in production.

`vite.config.ts` has `base: '/'` because this is a user/org GitHub Pages
repo (`helderjgoncalves.github.io`). Only change `base` if migrating to a
project-page repo.

## Conventions for agents

- Prefer editing existing files over creating new ones.
- Components are functional, typed, and named-export (`export function Foo`).
- Keep components presentation-only; each page component (`CvPage`,
  `HomePage`, …) reads its data file and passes the data down.
- Don't add runtime dependencies casually — the bundle is intentionally tiny
  (React + ReactDOM only). No icon libraries, no CSS-in-JS, no UI kits.
- Run `npm run lint` after non-trivial TypeScript edits.
- Run `npm run build && npm test` before claiming a change is production-ready
  — the SSR step fails loudly if `<App />` throws during render (e.g.
  browser-only APIs accessed at module top level), and the tests catch output
  that builds cleanly but describes the wrong route.
- Adding a route means adding it to the `pages` table in `prerender.mjs`; the
  tests then cover it automatically, since they discover routes by walking
  `dist/` rather than from a list of their own.
- Respect `prefers-reduced-motion` when adding animations (see `useReveal`
  and existing CSS for the pattern).
- Never push without Hélder's explicit go-ahead for that push. Committing
  locally is fine; `main` deploys straight to production.
