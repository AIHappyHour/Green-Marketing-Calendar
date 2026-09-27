# Green Marketing Calendar — November 2026

A static, single-page calendar of sustainability observances, cultural dates,
and UAE market moments for November 2026. Click any day's entry to open a
popup with the write-up and a "Learn more" link. Multi-day events (ADIPEC,
COP 31, Diwali, Dubai Design Week, etc.) render as colored bars spanning
their actual dates.

## What's here

- `index.html` — the entire site (HTML, CSS, and JS in one file; the NK logo
  and Nidhi avatar are embedded as base64 images). No build step, no
  dependencies beyond three Google Fonts loaded over a CDN link.

## Run it locally

Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages (beta test)

1. Create a new repo (or use an existing one) and push these files to the `main` branch.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Save. GitHub will give you a URL like `https://<your-username>.github.io/<repo-name>/` within a minute or two.

## Access gate (password only)

The page opens behind a lock screen: visitors click "Enter Password," type
the shared password, and unlock the calendar. No email collection, no
third-party service — just a front-end check to keep casual link-sharing
down.

**Important:** this is a static, front-end-only site — there's no server, so
this is a *soft* gate, not real security. Anyone who opens their browser's
dev tools (or views the page source on GitHub) can read the password.
Don't put anything genuinely sensitive behind it.

**To set your own password:** open `index.html`, find this line near the top
of the `<script>` section, and change the value:

```js
const ACCESS_PASSWORD = "greenbeta2026";
```

By default, once someone unlocks the calendar they won't be asked again
until they close that browser tab (`sessionStorage`). If you'd rather they
stay unlocked on that device permanently, change `sessionStorage` to
`localStorage` in the same script section.

## Footer links

- **"Created by Nidhi"** and the **NK logo** in the header both link to
  `https://www.nidhiskumar.com/`.
- **"Suggest an event"** opens a `mailto:` to `nidhiskumar@gmail.com` with
  the subject pre-filled as "Green Marketing Calendar."

To change either destination, search `index.html` for `nidhiskumar.com` or
`nidhiskumar@gmail.com` and edit the `href` values.

## Updating the calendar data

Content lives in two places near the top of the `<script>` tag in `index.html`:

- **`DAY_ITEMS`** — an object keyed by date (1–30). Each date holds an array
  of entries, since some days have more than one item (e.g. Nov 11, 26, 27,
  30). Each entry can have:
  - `t` — title (required)
  - `a` — additional info line (e.g. a date range), optional
  - `n` — the write-up shown in the popup, optional
  - `l` — the "Learn more" link, optional
  - `pill` — a color key (see `PILL` just above it) to render it as a
    colored tag instead of plain text, optional
- **`SPANS`** — the multi-day colored bars (ADIPEC, Diwali, COP 31, Dubai
  Design Week, Sharjah Book Fair, Alleem WE Week, EV World, Down to Earth,
  Organic Expo, Dubai Future Week, GPCA Forum, GARCX). Each has a `start`
  and `end` date and a `lane` (0, 1, 2…) that controls which stacked row it
  draws in — lanes are assigned so overlapping events never collide. If you
  add or change a date range, double check for new overlaps and adjust
  `lane` numbers if two spans with the same lane now cover any of the same
  days.

### Known broken/unverified links

A few links from the source spreadsheet couldn't be confirmed as live,
official pages:
- `organicandnatural.com` (Organic & Natural Products Expo) — likely wrong domain
- `dubaifutureweek.com` — event is real, domain unconfirmed
- `evworld.ae` — event is real, domain unconfirmed
- The UAE Commemoration Day entry links to Wikipedia's generic
  "Commemoration Day" disambiguation page, not anything UAE-specific

Swap in corrected URLs in `DAY_ITEMS` (and the matching entry in `SPANS` if
it's a multi-day one) when you have them.
