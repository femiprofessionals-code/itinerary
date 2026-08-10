# Ukeme Falade 60th — itinerary site

A single-page itinerary for a seventeen-day round-the-world trip, 14–30 August 2026:
**Washington → Jakarta → Surabaya → Sydney → Bali → Guangzhou → Hong Kong → Seoul → home.**

Two groups travel out separately and meet in Bali on 22–23 August.

Mobile first. One HTML file, no dependencies, no network requests at runtime.

## Files

| Path                 | What it is                                                                 |
| -------------------- | -------------------------------------------------------------------------- |
| `index.html`         | **The site.** Standalone document — open it, or drop it on any static host. |
| `artifact.html`      | Same page without the `<head>`/`<body>` wrapper, for hosts that supply one.  |
| `src/index.tpl.html` | Source template: markup, styles, and the itinerary data.                     |
| `src/bodoni.css`     | Bodoni Moda (roman + italic), inlined as base64 `woff2` data URIs.            |
| `build.js`           | Inlines the fonts into the template and writes the two outputs.               |

## Build

```bash
node build.js      # no npm install, no dependencies
```

Edit the itinerary in the `LEGS` array at the bottom of `src/index.tpl.html`, then
re-run. Each leg takes a `stay` (name, address, check-in, check-out) and a list of
`days`; each day takes a date label, an emoji, a title, a description, and an
optional `chip` of `confirmed` / `tbc`. Set `star: true` on a day to highlight it.

## Deploy

It is one static file, so anything works:

```bash
npx vercel deploy --prod      # or: netlify deploy --prod --dir .
```

`index.html` sits at the repo root, so there is nothing to configure.

**Vercel** — import this repo, set Framework Preset to **Other**, leave Build
Command and Output Directory empty, deploy.

**GitHub Pages** — Settings → Pages → deploy from `main`, root folder.

No build step is needed to publish; `index.html` is already the finished page.
Run `node build.js` only after editing something in `src/`.

## Design notes

- **Type.** Bodoni Moda for display, set against a humanist sans for running text
  and a mono for chart labels, times and dates. The font is embedded rather than
  linked, so the page renders identically on every device and works offline — no
  CDN, no flash of fallback type.
- **Colour.** Burgundy velvet, gold foil, cream paper: a wine ground running
  `#6E1C36` → `#1A050B` down the page, gold (`#E0A23F`) for the stops and
  accents, warm cream (`#F5E6D0`) for the cards. Single committed palette —
  every colour is painted explicitly rather than inherited, so the page holds up
  on a light or dark host.
- **Contrast is verified, not eyeballed.** Every muted token was chosen by
  computing its ratio against the surface it actually sits on. 17 of 17 text
  pairs meet WCAG AA. Nothing on the page is smaller than 10.5px. If you retune
  a colour, re-check it — the ratios are tight by design, not by accident.
- **The background.** Three layers behind the content, all inside fixed, clipped
  containers so none of them can extend the document: a slow wine-and-gold
  aurora, an engraved sunburst turning once every four minutes, and a dozen
  drifting gold motes. The sunburst is `repeating-conic-gradient` with a radial
  mask — no image, no canvas.
- **The chart.** The route is drawn as a circle, because the trip is literally a
  circumnavigation: it leaves Washington at the top and comes back round to it.
  Solid is the main route; the dashed chord across the middle is the second
  departure via Taipei, cutting the corner to meet everyone in Bali. Numbered
  nodes are the five stays; small ticks are airports passed through (AUH, SIN,
  TPE, HKG, ICN). A brass arc shows how far round the world the open leg sits,
  and the same numeral appears on the node and its nav pill so the two read as
  one object. Tapping a city opens its leg.
- **No emoji.** Every mark is a drawn SVG symbol in a sprite at the top of the
  page, so the icons render identically on every device and sit properly beside
  the Bodoni. Add one by appending a `<symbol>` and referencing its id from a
  day's `icon` field.
- **Flights are a component, not a sentence.** Each flight renders as a strip —
  airport code, local time and city at both ends, duration and any note (red-eye,
  arrival date) down the middle. All of it comes from the PDF.
- **Motion.** The route draws itself on load, the second departure fades in after
  it, the trip figures count up when they scroll into view, the active city pops
  and pulses, day rows stagger in, and each flight's aircraft taxis onto its
  track. Cards enter from the side you came from, so moving through the trip has
  a direction. All of it collapses under `prefers-reduced-motion`.
- **Navigation.** Three ways through the trip, because different people reach for
  different ones: tap a city on the chart, tap a pill, or use the previous/next
  buttons at the foot of each card. On a touch screen you can also swipe the card
  sideways — the gesture only fires on a decisive horizontal flick, so vertical
  scrolling is never hijacked. Arrow keys work throughout.
- **Breakpoints.** Phone first at a single column; a wider single column from
  600px so tablets are not a stretched phone; the two-column sticky-chart layout
  from 900px. Verified with no horizontal scroll from 320px to 1920px.
- **Accessibility.** Cities and pills are real buttons with labels, arrow keys move
  between legs, focus rings are visible, and nothing scrolls sideways.
- **Print.** The screen shows one leg at a time; printing expands all of them, so
  Cmd-P gives you the whole seventeen days — one leg per page, then the travel
  notes — in black on white with the backgrounds and glows stripped out.

## Source and open questions

Everything on the page is transcribed from the supplied PDF itinerary
(`Edited_travelitinerary1.pdf`) — all dates, flight numbers of hours, airport codes,
hotel names, addresses and check-in times. Every date from 14 to 30 August appears
in order. Transfer days deliberately appear in both the leg that ends and the leg
that begins, which is why some dates show twice.

Four things to confirm:

1. **Bali accommodation** is listed in the PDF as "Accommodation to be confirmed",
   so the page says the same. It is the only stay without a hotel.
2. **Guangzhou vs Hong Kong.** The PDF's day-by-day says "land 5:55 AM · transfer
   to Hong Kong" on Aug 27, but also has you at the Rosewood Guangzhou on the 28th
   and 29th, departing from HKG at 12:45 AM on the 30th. The page reads that as
   three nights in Guangzhou with the ground transfer to Hong Kong on departure
   day. Worth confirming which it is.
3. **A date typo in the PDF.** The second departure's Washington → Taipei leg is
   listed as "arrives Mon, Aug 23". 23 August 2026 is a Sunday, and the next leg
   is correctly dated "SUN · AUG 23", so the page says Sunday.
4. **No birthday day is marked.** The PDF does not say which day the 60th is being
   celebrated, so nothing is invented — the page highlights 23 August instead, the
   day both groups are finally together. Say the word and it moves.
