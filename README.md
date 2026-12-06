# Security Quest

A kids' learning web app about website security (9–10 years old, growing to middle-school depth), sixth of the family apps (Math Arena, Language Quest, Code Quest, Music Quest, Family Hub). App id `security`; storage keys `securityQuest.*`.

**Parents:** read [PARENTS.md](PARENTS.md).

## Run it
Open `index.html` (works from `file://` and offline after the first visit over http). No build step is needed to play.

## Structure (source)
- `src/*.js`: plain-JS modules concatenated in name order into `app.js`, with the global `window.SQ`.
  - `00-core`: router, storage wrapper (grown-up namespacing via `FamilyWallet.player`).
  - `05-wallet`: rewards glue, no farming.
  - `15-sync`: FamilySync glue.
  - `16-player`: the Grown-up player.
  - `17-realai`: optional real-AI mode.
  - `20–23`: the mastery engine: units, questions, flow, bosses.
  - `30–35`: labs. Each lab is a toy site with a Break-it phase and a Fix-it phase.
  - `40-cases`: Case Files.
  - `50-defense`, `51-ctf`, `52-watch`: the games.
  - `70-home`: home and More screens. `80-grownups`: the grown-ups corner.
- `content/`:
  - `curriculum.js`: 8 realms, 19 units, 42 attack rows.
  - `incidents.js`: 68 verified incidents with sources.
  - `u01…u19-*.js`: unit content.
  - `cases.js`: 25 case files.
- `vendor/`: the family modules, byte-identical and pinned in `vendor/MODULES.json`.
- `kit/`: the shared Hyrule kit (skin, music, fonts, fallbacks). `kit/img` and `art/` hold the painted art and are not in git. The dist art packs `art-N.js` carry the same pictures as data URLs, so the app also runs from file://. To get the folders back from a built dist, run `node tools/unpack-art.mjs dist unpacked`.

## Build
`node tools/build.mjs` writes `dist/` and `preview/index.html`:
- `dist/` is the GitHub Pages site. Every file is ≤3.4 MB, and it includes `README.md`, `SHA256SUMS` and `source.zip`.
- `preview/index.html` is one self-contained file of ≤5.5 MB that boots in a sandboxed viewer, with plain inline scripts and a poster in the first 64,000 characters.
- The build fails if a module isn't byte-identical to its pin, if a file is too large, or if the scrub finds internal names or personal data.
- Environment: `SQ_KIT`, `SQ_ART` (art folders), `SQ_VERSION`.

## Swapping the family modules
1. Copy `family-wallet.js` / `family-sync.js` into `vendor/`.
2. Update the versions and sha256 values in `vendor/MODULES.json` and `tests/modules.mjs`.
3. Rebuild. The service worker cache name changes with every build.

## Tests
`tests/run-all.sh` runs these suites against `dist/` and `preview/`. Headless Chromium comes from `PW_DIR` (playwright-core + @sparticuz/chromium).
- `unit`: toy SQL engine, sanitizer, crack-time model, Explorer text limits, real-AI guard.
- `content`: content validator, incident ids, labs per unit, no franchise names.
- `modules`: byte-identical pins, key registration, Hub summary shape, earnOnce.
- `scrub`
- `smoke`: both viewports.
- `labs`: every lab, every level: the attack works before the fix and fails after it.
- `walk`: every door, plus a full Explorer level through the UI; no farming; demos don't pay.
- `player`: the Grown-up §9 checklist and isolation.
- `rules`: the UI rules on every screen and every lab screen at 1440 and 390; writes a table.
- `preview`: boots under a nonce-only CSP in a sandboxed iframe.
- `sw`: offline.
- `reach`: every feature is reachable from Home by tapping.

`tests/screens.mjs` + `tools/sheet.py` make the screenshot contact sheets.

## Safety rules (for contributors)
- All attacks run only against toy sites simulated in the page. Never add real targets or step-by-step instructions for real systems.
- The cross-site-scripting lab runs its toy script only inside a sandboxed `srcdoc` iframe with no same-origin access. Inside previews it is simulated.
- Never write a child's name or any real personal data in code, tests, fixtures or comments. Use made-up data and `.example` domains.
