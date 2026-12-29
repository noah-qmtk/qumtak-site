# qmtk Soccer — Site Guide for Claude

## Stack
Pure static HTML/CSS/JS. No framework, no build step.  
Vercel auto-deploys on every push to `main`.  
Live at: **qmtk.org**

## File Map
| File | What it controls | Edit when... |
|------|-----------------|--------------|
| `public/index.html` | Page structure, ALL content, ALL live CSS and JS (everything is inline) | Any change to the live page — text, styles, behavior |
| `public/style.css` | ⚠️ NOT loaded by index.html — legacy/reference only | Never (live styles are in index.html's inline `<style>`) |
| `public/main.js` | ⚠️ NOT loaded by index.html — legacy/reference only | Never (live JS is in index.html's inline `<script>` blocks) |
| `public/logo.png` | qmtk logo (128×128) used in nav + footer | Replacing logo |
| `public/hero.jpg` | Hero section photo (1200×1600 portrait) | Replacing hero image |
| `public/ac-team.jpg` | Card 01 — AC Arlington (900×1949 portrait) | Replacing image |
| `public/monchengladbach.jpg` | Card 02 — Mönchengladbach (700×900 portrait) | Replacing image |
| `public/klosterhardt.jpg` | Card 03 — Klosterhardt team (1200×700 landscape) | Replacing image |
| `public/resume.pdf` | Shaya's coaching resume | Replacing resume |
| `vercel.json` | Vercel config — output dir = public | Almost never |

> The FIFA-style player grader ("Player Hub") briefly lived at `/app/` on this site
> but belongs to the separate **SOCRAI** app (`~/Desktop/QUMTAK/socrai-prototype`,
> repo `noah-qmtk/SoccerAI`, live at soccer-ai-green.vercel.app). It was removed
> from qmtk.org — don't re-add player-app features here.

## CSS Architecture (style.css)
Key CSS variables at the top (`:root`): `--green`, `--bg`, `--bg-card`, `--text`, etc.  
Section order mirrors HTML order:
1. Reset & variables
2. Nav
3. Hero
4. Stats bar
5. Journey / career cards (`.journey-card`, `.journey-photo`, `.journey-body`)
6. Photo gallery
7. Programs
8. Testimonial
9. Partnership / AD section
10. CTA
11. LinkedIn embed
12. Footer
13. **Scroll animations** (`.reveal`, `.reveal-left`, `.reveal-scale`, delays)
14. **Hover enhancements** (journey cards, prog cards, nav, buttons)
15. **Survey popup** (`#survey-overlay`, `#survey-modal`, `#survey-close-btn`)
16. Media queries (`@media max-width: 960px`, `640px`, `400px`)

## JS Architecture (main.js)
- `toggleJourney(card)` — opens/closes career cards
- `toggleExpand(trigger)` — used in programs section
- `openSurvey()` / `closeSurvey()` — survey popup
- Backdrop click to close survey
- Auto-open survey after 8s (once per session via `sessionStorage`)
- `IntersectionObserver` — drives all `.reveal` scroll animations

## Survey
Embedded Microsoft Forms iframe.  
Form URL: `https://forms.office.com/Pages/ResponsePage.aspx?id=u043c25KjkacSleRk_tGx5BszrBmq8BOpuVcDeLw_idUOVBYWUk4NkNDOVBaNDdBMUw0VzQ5WDk0Ny4u&embed=true`  
To swap form: find the `src=` in `#survey-modal iframe` in `index.html`.

## Color Palette
- `--green: #22a24d` — primary green
- `--bg: #0a0f0c` — page background
- `--bg-card: #111810` — card background
- `--bg-raised: #161d13` — hovered card
- `--gold: #f0a500` — used on coaching badge

## Efficient Edit Patterns
- **Text change only** → edit `index.html` only (1 file push)
- **Style change only** → edit `style.css` only (1 file push)
- **New interaction/animation** → edit `main.js` only (1 file push)
- **New section** → edit `index.html` + `style.css` (2 file push)
- **Image swap** → push new image file only

## Weekly Training Plans (auto-rotating)
The `#sessions` block on the homepage shows a different plan each week, auto-selected by today's date. Source of truth: `public/training-plans.json`. The renderer is the inline `loadTrainingPlans()` script near the bottom of `index.html` (NOT main.js).

**JSON shape (as of Fall 2026):**
- Top-level `location` / `time` = current-season defaults (Fall 2026: Sanborn Elementary School Lower Field, Thursdays, K–5 5:15–6:00 PM / Gr. 6–8 6:00–6:45 PM).
- Each week: `weekOf` (a Monday), `sessionDate` (the actual training day — a Thursday in Summer/Fall 2026; drives the heading, the week picker, and the deck title), `label`, optional `location`/`time` overrides (the Spring **and Summer** 2026 history weeks carry these so old weeks/decks keep their own venue and times), optional `groups` (`prek`/`elem` → `{label, sub}` shown on the age tabs), and the two drill arrays.
- Group keys are still `prek` and `elem` for historical reasons — since Summer 2026 `prek` = Grades K–5 and `elem` = Grades 6–8. The `groups` metadata controls what visitors actually see.
- Fields per drill: `time`, `tag` (must be exactly Opening Game / Lesson 1 / Lesson 2 / Scrimmage — colors key on these), `title`, `space`, `desc`, `focus[]`.

**To update a week's plan:**
1. Edit the relevant entry in `public/training-plans.json`.
2. Regenerate the coach PowerPoints: `python scripts/generate_pptx.py` (writes `public/plans/<weekOf>.pptx`, one per week). Python 3.12 lives at `%LOCALAPPDATA%\Programs\Python\Python312\python.exe` on this machine; requires `python-pptx` (`python -m pip install --user python-pptx`).
3. Commit + push. Vercel deploys automatically.

**Week picking:** a week is current from its `weekOf` Monday through the **day after its `sessionDate`**, so a played session never lingers over the weekend — the Friday after Week 1 already shows Week 2. Weeks with no `sessionDate` (the Spring 2026 Mon & Fri weeks) fall back to the old Mon–Sun window. In the gaps and between seasons the site previews the NEXT upcoming week: more than 7 days out it reads "New season kicks off Thursday, …", inside a week it reads "Next session: Thursday, …". After the final week it holds on the last week. The heading shows the real session date ("Thursday, Sep 10") when `sessionDate` is set and "Week of …" when it isn't. Test any date with `?planDate=YYYY-MM-DD` (e.g. `qmtk.org/?planDate=2026-09-11`).

The "Download Coach's PowerPoint" button points to `/plans/<weekOf>.pptx` for the shown week and hides itself (HEAD request) if that file doesn't exist.

## Current Season: Winter 2027 (private training leads, plus one Wellesley Rec group class)
Since 2026-12-28 the homepage sells **1-on-1 private training** as the main offer. On 2026-12-29 a
group class was added back: **Technical Soccer Training, Grades 1-8, with Wellesley Recreation**
(Activity #122900). Fridays 5:15-6:30 PM, Jan 8 to Mar 19, 2027 (10 classes, no class Feb 19), Warren
Recreation Center Gym, 90 Washington St, Wellesley. $375 residents / $385 non-residents. Parents
register on Wellesley's WebTrac site, not through Square:
`https://mawellesleyweb.myvscloud.com/webtrac/web/search.html?interfaceparameter=webtrac&module=AR&keyword=122900&Action=Start`
(the `interfaceparameter=webtrac` part matters; without it the link lands on the school department's site).
Short link for bios and ads: `qmtk.org/wellesley` (a redirect in `vercel.json`) goes straight to that listing.

Section order in `public/index.html`: hero, credentials, `#private` (pricing, data-driven from
`square-products.json`), `#how` (3 booking steps), `#why`, `#coach`, `#class` (the Wellesley class
card), `#sessions` (weekly plan, kept but `hidden`; no plan weeks exist for Wellesley), `#faq`.

Wellesley class copy lives in: the announcement bar, the "Group Class" nav link, `#class`, and the
FAQ answer "Are group classes running right now?". Ad assets (Instagram graphic source + PNG) are in
`C:\Users\Owner\qmtk\marketing\wellesley-winter-2027\`.

Private-training copy lives in: hero (pill, h1, lede, CTAs, float card, facts
row), `#private`, `#how`, FAQ answers (prices are hardcoded there: $85 / $400 / $750), final CTA,
mobile sticky CTA, and the `<title>` / meta / OG / JSON-LD descriptions. If prices change, search
`index.html` for `$75`, `$85`, `$400` and `$750`.

**When the Wellesley class ends (after Mar 19, 2027):** put the between-seasons card back in `#class`
(it is in commit `86fdb55`), point the announcement bar back at `#private`, and revert the FAQ answer.
**When a class with weekly plans returns:** remove `hidden` from `#sessions` and add the new weeks to
`training-plans.json` (the Fall 2026 Andover class card is in commit `e34511b`).
No em dashes in site copy.

## Checkout Flow (current architecture)
Buy buttons across the site (`data-buy="<product_key>"`) navigate same-tab to Square's hosted checkout (`square.link/u/...`). Square's page includes Apple Pay / Google Pay automatically. On payment, Square redirects back to `qmtk.org/?purchase=success` which triggers a thank-you modal via `showThanksIfReturning` in index.html.

URLs come from `public/square-products.json` (regenerated by `scripts/setup_square.py`). The click handler is a single ~20-line block near `loadPricing` in index.html.

The `/api/checkout` and `/api/register-applepay` serverless functions and the Web Payments SDK / popup / modal approaches were prior iterations — code paths removed in favor of the simpler hosted-checkout link.

## Payment-link gotcha (found 2026-12-28)
The `square.link/u/...` URLs made by `scripts/setup_square.py` are **single-use**: each wraps one
Square order, and after the first customer pays, the link skips checkout and bounces straight to
`qmtk.org/?purchase=success`. That is how the intro call button broke (paid once on 2026-12-14).
The `intro_call` entry in `square-products.json` now points at the Square Appointments booking page
for the Intro Call service instead (customer picks a time). Re-running `setup_square.py` would
overwrite that URL, so restore it afterwards. The private_1 / private_5 / private_10 / gift links
still have this flaw and will each die after their first sale until they are replaced.

## Branded Buy Pages (`/buy/`)
All Square checkout flows on the site go through `/buy/?p=<product_key>` first — a fully qmtk-branded interstitial page (`public/buy/index.html`). The page reads `?p=` from the URL, fetches `public/square-products.json`, finds the matching product, and renders product-specific copy from the inline `COPY` map (eyebrow / title / sub / features / steps).

The big green CTA on `/buy/` is the actual `square.link/u/...` URL. That keeps the customer in qmtk branding through 90% of the funnel — they only hit Square's hosted page for the 15-second card-entry step.

When the customer completes payment, Square redirects to `qmtk.org/?purchase=success`, which triggers a thank-you modal on the homepage (see `#thanks-overlay`).

To edit a product's pitch (features, "what happens next" steps, headline), edit the `COPY` object in `public/buy/index.html`. To change the price or which item is sold, run `setup_square.py` — the JSON updates and `/buy/` picks it up automatically.

## Square Pricing & Checkout
The `#pricing` section on the homepage is data-driven from `public/square-products.json`. The site renders three package cards (1, 5, 10 sessions) plus a gift-card strip with Buy Now buttons that link to Square Checkout URLs.

**To update prices or add products:**
1. Edit `PRODUCTS` in `scripts/setup_square.py`
2. Run with your Square Personal Access Token:
   ```bash
   SQUARE_ENV=sandbox SQUARE_ACCESS_TOKEN=EAAA... python3 scripts/setup_square.py     # test
   SQUARE_ENV=production SQUARE_ACCESS_TOKEN=EAAA... python3 scripts/setup_square.py  # live
   ```
3. The script creates Square catalog items + payment links and writes `public/square-products.json`. Commit + push.

When `env === "sandbox"` in the JSON, the site shows a yellow "🧪 Test mode" banner so visitors know payments won't charge. Switch to production token + re-run to remove it.

Token is never stored in the repo — it lives only in your shell env when you run the script.

## GitHub → Vercel Flow
Push to `main` → Vercel auto-detects → deploys in ~10s → live at qmtk.org  
No manual deploy steps needed.

## Vercel Project ID
`prj_eOrxnB4QGyINPyRpqeYyUgUhT0S3` (only needed for direct API calls, not for GitHub workflow)
