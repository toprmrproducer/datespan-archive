# DateSpan

Free, fully client-side date calculator (days/weeks/months/business days between two
dates, plus add/subtract days), monetized via Google AdSense. This is a **deliberate
single-purpose site** — one keyword-matched domain per tool is the whole SEO strategy.
Do NOT add other tools, a multi-tool nav, or links out to sibling projects (anyconvert,
vitalcalc, scriptflow, etc). If a second tool idea comes up, it gets its own standalone
project/domain, not a page here.

## What it does

One page (`/`) with two modes, toggled by a segmented control:

- **Between two dates** — pick a start and end date, get total days, weeks
  (1 decimal), approximate months (full calendar-month arithmetic), and business days
  (weekdays only, no holiday awareness), plus a plain-English summary sentence.
- **Add / subtract days** — pick a date, a direction (add or subtract), and a number
  of days, get the resulting date and its day of the week.

Everything is computed client-side with plain JavaScript/TypeScript — no upload, no
backend, no API key, no per-use cost.

## Stack

- **AstroJS** (static output) + **Tailwind v4** (`@tailwindcss/vite` plugin, imported
  in `src/styles/global.css`)
- Plain TypeScript in a `<script>` block — no extra runtime dependencies at all beyond
  Astro + Tailwind + `@astrojs/sitemap`.
- **Netlify** hosting.

## Design system (mandatory — do not deviate)

Premium cream/gold aesthetic, deliberately NOT the generic white/cyan AI-tool look:

- Background: `#FAF6EC` (warm cream)
- Card/surface: `#FFFFFF`, border `#E8DFC8` (warm, not gray)
- Headings text: `#2B2013` (warm espresso brown, not pure black)
- Body text: `#5C4F3D` (warm brown-gray)
- Accent/CTA/links/active state: `#C9982E` (warm gold), hover `#B8860B` (darker gold)
- Fonts: **Fraunces** (Google Font, soft-serif/display) for all headings — loaded via
  `<link>` in `Layout.astro`'s `<head>`, `font-display: swap`. **Inter** (Google Font)
  for body/labels/buttons/UI. Headings use weight 600–700 with slightly negative
  letter-spacing for a tightened, premium look.
- Generous whitespace, soft shadows only (never harsh), rounded-xl/2xl corners, no
  gradients, no dark mode toggle — cream-only is the whole point.

Tokens live in `src/styles/global.css` under `@theme` (`--color-cream`,
`--color-surface`, `--color-border-warm`, `--color-espresso`, `--color-brown`,
`--color-gold`, `--color-gold-dark`, `--font-display`, `--font-body`). Prefer the
arbitrary-value Tailwind classes (`text-[#2B2013]` etc.) already used throughout
`src/pages/*.astro` and `src/layouts/Layout.astro` to stay consistent with the
existing code rather than introducing a second token naming scheme.

## Structure

- `src/layouts/Layout.astro` — shared shell: simple header (brand name only, no nav to
  other tools by design), footer (About/Privacy/FAQ + copyright), SEO meta tags,
  Google Fonts `<link>` for Fraunces + Inter.
- `src/pages/index.astro` — the tool. Mode toggle (Between two dates / Add-subtract
  days) → date inputs → results (4-stat grid for between-dates, single result card
  for offset mode) → a footer-style links section linking About/Privacy/FAQ from the
  page body (AdSense eligibility requirement).
- `src/pages/about.astro`, `privacy.astro`, `faq.astro`, `404.astro` — required
  AdSense-eligibility pages, linked from both the homepage body and the footer.
- `public/robots.txt`, `public/ads.txt` (placeholder — replace with the real AdSense
  publisher line once approved), `public/favicon.svg`.

## Date logic (source of truth, ported verbatim from anyconvert's days-between-dates.astro)

- `parseDateInput(value)` — parses a `yyyy-mm-dd` `<input type="date">` value as a
  **UTC midnight** `Date` (`Date.UTC(year, month-1, day)`) to avoid DST/timezone drift.
  All downstream math uses `getUTC*` accessors for the same reason.
- **Total days** — `Math.round(Math.abs(end - start) / MS_PER_DAY)`.
- **Weeks** — `totalDays / 7`, displayed with `maximumFractionDigits: 1`.
- **Months (approx.)** — full calendar month/day arithmetic: `(yearDiff * 12 +
  monthDiff)`, minus 1 if the later date's day-of-month is before the earlier date's
  day-of-month. Clamped to a minimum of 0.
- **Business days** — walks every day in `[earlier, later)` one UTC day at a time,
  counting any day where `getUTCDay()` is not 0 (Sun) or 6 (Sat). No public-holiday
  awareness — documented as such in the FAQ page.
- **Add/subtract mode** — validates the days input is a non-negative finite number
  (shows an inline error otherwise), then `result.setUTCDate(result.getUTCDate() +
  signedDays)` where `signedDays` is negated when direction is "subtract".
- Date formatting (`formatLong`, `formatWeekday`) uses `toLocaleDateString('en-US',
  { timeZone: 'UTC', ... })` so the displayed weekday/date never shifts from what was
  actually computed.

Verified via Playwright against the built `dist/` output: 2024-01-01 → 2024-03-15 =
74 total days / 10.6 weeks / 2 months / 54 business days; 2024-01-01 + 30 days =
January 31, 2024 (Wednesday); 2024-01-01 − 30 days = December 2, 2023; negative day
count correctly triggers the inline validation error.

## Security

Any user-controlled or computed text that could ever be routed through `innerHTML`
must go through an `escapeHtml()`-style helper first. All dynamic text in this tool
(stat numbers, summary sentence, resulting date, error messages) is set via
`textContent` (already safe), but date-derived strings are still passed through
`escapeHtml()` first as defense-in-depth and as the canonical pattern to copy if this
code is ever adapted to use `innerHTML`. See the helper at the top of the `<script>`
block in `src/pages/index.astro`.

## Dev / test

- `npm run dev` — runs on port **4348** (chosen because siblings already claim: 4326
  getdecisionmaker, 4340 vitalcalc, 4341 hueforge, 4342 luckytoss, 4343 reel-clarity,
  4344 clarity-lens, 4345 jsoncraft/percentpro/basecraft, 4350 qrsmith, 4358
  wordtally, 4359 tagsmith — keep DateSpan on its own port since sibling tool
  projects may be running concurrently).
- Test by filling `#start-date` / `#end-date` (between-dates mode) or `#offset-date` /
  `#offset-direction` / `#offset-days` (offset mode) and reading the `#stat-*` /
  `#offset-result-*` elements' `textContent` — standard form interaction, no file
  picker or worker complexity involved.
- When testing during a parallel multi-agent build swarm, do not trust a shared
  Playwright MCP browser tab — launch an isolated `playwright` (webkit) browser
  process from a throwaway script instead. See the
  `parallel-swarm-isolated-browser-testing` skill.

## iCloud sync hygiene

This project lives in iCloud Drive (`~/iCloud/website/datespan`). `node_modules` is
renamed to `node_modules.nosync` with a symlink back to `node_modules` so iCloud does
not try to sync build-tool dependency trees (it chokes on the file count). `dist/` and
`.astro/` are device-local and already gitignored.

`tsconfig.json`'s `exclude` array includes **both** `"node_modules"` and
`"node_modules.nosync"` — `tsc`/`astro check` does not recognize the `.nosync` suffix
as implicitly excluded, so without the explicit entry `astro check` crashes trying to
type-check into the dependency tree.

## Deploy

Netlify site `datespan` (or whatever suffixed name Netlify assigned if that name was
taken — check `.netlify/state.json` for the actual site ID/URL). Deployed via:

```bash
source ~/.claude/credentials/netlify.env
export NETLIFY_AUTH_TOKEN=$NETLIFY_API_KEY
netlify deploy --prod --dir=dist
```

Run `npm run build` first and confirm no errors before deploying.

## Single-purpose site strategy

This is intentional, not an oversight: DateSpan has no nav or footer links to any
other tool, no shared multi-tool homepage, and no "AnyConvert" branding anywhere. The
strategy across this site family is one narrow, keyword-matched tool per domain (this
one: days/weeks/months/business-days between two dates), each independently indexable
and rankable, rather than one big multi-tool hub. Do not merge this back into
anyconvert or add tool-switcher UI.
