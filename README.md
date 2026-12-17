# WTVFC Website v0.4 — Navigation restructure

A complete static, portable development release for Station 42. No build step, package manager, external CDN, proprietary runtime, or API credentials required.

## Deploy
Extract the ZIP and upload its **contents**, including directories and `.nojekyll`, directly into the existing repository root. Overwrite matching files. Commit as `WTVFC Website v0.4 - Navigation restructure`. GitHub Pages: main branch, /(root). Do not configure the official domain yet. Any stale unused v0.1 files are harmless.

## Editing
`data/site.json` holds the homepage hero, six feature cards, mission line and release version. Edit text and commit. Images are relative filenames in `assets/images/`; card links are relative internal paths. To add a card, copy a JSON card object and change its fields. The static HTML is a fallback for disabled JavaScript or unavailable JSON; update the matching static text if you need both versions to be identical. Subpage content lives in each page's `index.html`. Shared styling is in `css/site.css`; shared behaviors and JSON loading are in `js/site.js`. The shared header/footer markup is duplicated in each static page to remain usable without JS.

Local preview: `python3 -m http.server 8000` in the extracted directory; open http://localhost:8000. A double-click on index.html also works for the static fallback, but some browsers block local JSON fetches.

## Development safeguards
Concept crest and photography are AI-generated/cropped from the approved visual mockup, not verified photos of Station 42. Replace with approved real crest and photography before public launch. No fabricated establishment dates, contact details, testimonials, statistics or upcoming event listings are included as facts. Existing bingo schedule is carried forward for review. Donation/payment processing, forms and live feeds are not enabled. Search indexing is discouraged by meta robots; this is not privacy protection and GitHub Pages is publicly reachable. No production domain changes are included.

## Portability
All internal paths are relative; copy the entire root folder to any static hosting service, whether at domain root or under a subdirectory. Keep file names and directory structure intact. At launch, review metadata, remove development labels and noindex tags, replace concept artwork, verify facts and configure HTTPS/domain/redirects.

## v0.3 – Bingo display integration
The bingo page embeds the rotating signage in a responsive 16:9 iframe. Its URL is configurable as `bingoDisplayUrl` in `data/site.json`; the HTML also contains a default URL for static fallback. The initial URL is https://wolfgang5150.github.io/WTVFCDigitalSign/ (inferred from repository name; live availability and iframe permissions have not been verified). The full-display link opens the same URL in a separate tab. No signage files or settings are changed.

## v0.4 — Navigation
Primary navigation is Home, About, Monday Night Bingo, Events, News, Hall Rental, Contact, More. More uses native details/summary and includes secondary pages. Six new local pages provide interim links to legacy resources; replace those links and migrate content before retiring the old site. The existing bingo display and artwork are unchanged.

## v0.5 — Bingo schedule
The bingo page retains the existing live display and adds the standard 26-game paytable. `bingo/schedule.html` is a standalone, scrollable phone view with optional browser fullscreen support. Edit `data/bingo.json` for shared schedule changes; static HTML fallback remains available if fetching fails (update the fallback for offline changes). Pattern diagrams are illustrative pending house-rule verification; individual game times are not specified on the source sheet. Live progressive amounts remain in the existing signage feed.

## v0.6
Compact bingo schedule and admission card in red banner; play order on left, live display and patterns on right. Mobile stacks sections. Version labels simplified; preview noindex retained. Pattern definitions and payouts unchanged.

## v0.10
Clarifies admission coverage and separately purchased cards in the bingo banner and standalone schedule. All existing game payouts, patterns and live display retained.

## v0.10
Compact bingo header: explicit scoped typography, reduced row spacing and smaller admission notes. Intermission remains in the paytable.

## v0.11
Reduced Bingo banner padding and title spacing. Independent diamond-plate divider above the navigation on every standard page; existing footer plate retained. Admission price emphasis preserved.

## v0.12
Shortened the homepage hero headline and supporting copy in both static HTML and centralized site.json. All other layouts retained.
