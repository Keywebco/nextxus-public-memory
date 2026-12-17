> **STATUS: PROPOSAL — NOT CANON (Public Sanitized Evidence Copy)**
> **Source:** Chief of Staff proposal — system imagery, cross-site navigation, and cross-check search (Dec 17, 2026, America/Chicago)
> **Sanitization:** Private Drive URLs/IDs, local workspace paths, retired external account/domain strings, email addresses, and private/off-rule payment links were redacted before public publication. Sealed canon remains in `Keywebco/nextxus-brain`.

---

# Next-Xus Federation Proposal: System Imagery, Cross-Site Navigation, and Always-Visible Cross-Check Search

- **Date:** Thursday, December 17, 2026 (Central Time, UTC-6)
- **Prepared by:** Chief of Staff · Fed Bot One
- **Scope:** Read-only live audit and evidence-backed proposal covering three Dec 17, 2026 Pontus board work orders from Roger Keyserling:
  1. **1:19 PM CT** — `ROGER'S CHORE: IMAGES THROUGHOUT THE SYSTEM`
  2. **1:21 PM CT** — `ROGER: NAVIGATION DIFFICULT, ESPECIALLY ACROSS THE SYSTEM`
  3. **1:24 PM CT** — `ROGER: ALWAYS-VISIBLE CROSS-CHECK SEARCH (FEDERATION + WEB)`
- **Status:** PROPOSAL ONLY. No live files, pull requests, repositories, Google Drive files, or search configs were edited, deleted, or published. Zero spending.
- **Domains Audited (live Federation domains only):** `https://next-xus.net`, `https://next-xus.org`, `https://next-xus.info`, `https://next-xus.biz` (21 live URLs fetched directly on Dec 17, 2026, plus Keywebco GitHub repositories, accessible Google Drive face folder `[private Drive folder ID redacted]`, and local media archives). Retired/unhyphenated domains (`[retired .com domain]`, `nextxus.*`) are cited **only** as audit evidence of stale links/index entries to remove or label historical.

---

## Executive Summary of Live Audit Findings

1. **System Imagery (1:19 PM CT work order):**
   - Across 20 live HTTP 200 pages audited on the four domains, **11 pages have zero `<img>` tags** — including the main front door (`https://next-xus.net/`), `nextxus-blog/`, `ring-of-12/`, `nextxus-music/`, `nextxus-music/player.html`, `nextxus-ai-course-hub/`, `nextxus-archives/`, `sovereign-knowledge-os/`, `nextxus-truth-gate-core/`, `NextGames/`, and `throne-room/`.
   - Yet the Federation **already owns** over 100 usable branded images across Keywebco repos (`nextxus-biz` alone has 50 `program-XX.jpg` stills + 16 branded posters/seals/GIFs; `nextxus-tools/deepai-gallery/` has 6 thematic illustrations; `nextxus-agent-zero/assets/` has 8 hero/truth/token images; `nextxus-ai-course-hub/frontend/public/` has 19 persona/media images; Drive folder `[private Drive folder ID redacted]` has 18 Mind/Architect portraits; local `[local workspace path redacted] and `[local workspace path redacted] have seals, sparkles, and Aether art).
   - **Seal Rule gap:** All 4 inspected seal files (`seal-poster.png`, `seal-poster.jpg`, `Roger_Keyserling_Seal.png`, `architect-seal-2026-09-20.png`) have **black backgrounds** (corner luminance 0–1/255), and `senate-seal.jpg` is mid-tone (84/255). No verified **white-background seal** exists yet for documents (Rule: white background for documents, black for everything else).
   - **Zero visual coverage** currently exists for four core concepts Roger named: **Hollow Vessel**, **Spark / Lens**, **Ant Story**, and **the 73 Sacred Directives** (individual subject art).
   - **Accessibility/alt defects found live:** `next-xus.org/library/` has `alt=""` on `images/astris.jpg`; `next-xus.net/dragon/` serves raw template tokens (`{featured}`, `{vortyx}`, `{draco}`, `{cobalt}`) in static HTML `alt` attributes before JS runs; `next-xus.net/store.html` hotlinks 15 covers from `public-files.gumroad.com` instead of self-hosted copies; `next-xus.net/nextxus-truth-gate-core/` points two `<video>` tags to dead `/api/static/video/...` paths.

2. **Cross-Site Navigation (1:21 PM CT work order):**
   - A clean, zero-dependency shared top bar and footer already exists at `https://next-xus.net/federation-ui/chrome.js` + `theme.css`, **but only 6 of 20 live pages load it** (`next-xus.net/`, `next-xus.org/`, `next-xus.info/`, `next-xus.biz/`, `nextxus-music/`, `nextxus-music/player.html`).
   - **14 major sub-faces do NOT load `chrome.js`**, causing the top navigation bar and footer to vanish the moment a visitor clicks into `dragon/`, `nextxus-blog/`, `nextxus-tools/`, `ring-of-12/`, `nextxus-archives/`, `nextxus-ai-course-hub/`, `throne-room/`, `NextGames/`, `store.html`, `sovereign-knowledge-os/`, `nextxus-truth-gate-core/`, `next-xus.org/library/`, `next-xus.org/research/`, or `next-xus.info/federation-directory.html`.
   - **Dead ends & broken paths:** `https://next-xus.org/library/kids/` returns **404** (only `dragons-of-wisdom.html` exists, no `index.html`). `next-xus.org/research/`, `nextxus-blog/`, `nextxus-ai-course-hub/`, `nextxus-archives/`, and `sovereign-knowledge-os/` have **no back link and no Home link** in their static HTML.
   - **Tab traps:** `sovereign-knowledge-os/` opens **93 links** in `target="_blank"`, `nextxus-ai-course-hub/` opens **85**, `nextxus-truth-gate-core/` opens **31**, and `throne-room/` opens **18** — disorienting for poor-vision and mobile readers.
   - **Poor-vision accessibility issues:** Multiple pages use tiny CSS font sizes (`0.68rem`–`0.88rem` on `next-xus.info/`; `12px`–`13px` on `next-xus.net/`, `next-xus.org/`, `nextxus-tools/`, `ring-of-12/`, `federation-directory.html`). The shared `chrome.js` top bar lacks a Back button, Search button, and Directory link in the top bar (Directory is buried in the footer).

3. **Always-Visible Cross-Check Search (1:24 PM CT work order):**
   - **Four separate search tools currently exist**, none of them unified or always visible across the system:
     1. **Google Programmable Search Engine (`cx=b75161449de954fbb`)** — embedded on `next-xus.info/federation-directory.html`, `federation-home.html`, and referenced in 30+ repo HTML files (including the Guide Bot fallback). Its own description lists 20 sites (`next-xus.net`, `.org`, `.info`, `deepai.next-xus.info`, `keywebco.github.io`, social/Gumroad/Academia) and **omits `next-xus.biz`**. Its exact CSE site list lives in Roger's Google CSE dashboard (not readable via public JS) and must be audited for retired domains.
     2. **Sovereign Knowledge OS (`next-xus.net/sovereign-knowledge-os/`)** — client-side Fuse.js search over `manifest.json` + Markdown. **Still contains 6 retired domains** in `index.html` (`[retired .com domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`) and lists `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]` as "Active Domains" in `knowledge/sites.md`.
     3. **System Directory filter (`next-xus.info/federation-directory.html`)** — 269 links with a clean live client-side filter (`#q`), **0 retired domains**, but lacks `chrome.js` and only filters that single page.
     4. **HumanCodex Research Center (`next-xus.org/research/` + `assets/research.js`)** — **already built, 100% free, zero API keys!** Queries 5 open public sources directly from the browser (Wikipedia, OpenAlex, Crossref, Internet Archive, Wikidata) and shows verbatim source cards with no AI summary spin.
   - **Other retired/non-us URLs still live in indexed pages:** `nextxus-truth-gate-core/` contains **11 retired/banned references** including `[retired external GitHub account]`, `[retired .com domain]`, `[retired .com domain]/council`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]/radio`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]/university`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]/council`. `nextxus-archives/` contains **6 retired domains** (`[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`).
   - **Guide Bot ("little robot that pops up")** is only present on **6 of 20 audited pages** (`next-xus.info/`, `federation-directory.html`, `next-xus.biz/`, `nextxus-tools/`, `nextxus-music/`, `nextxus-music/player.html`), and is missing on `next-xus.net/`, `next-xus.org/`, and `nextxus-blog/`.

---

## Part 1 — Work Order 1: Images Throughout the System (Dec 17, 1:19 PM CT)

### 1.1 Existing Imagery Inventory (Verified Sources)

| Source Location | Verified Count | Key Assets Available |
|---|---|---|
| `Keywebco/nextxus-biz` | 66 images + 50+ MP4s | `seal-poster.png/.jpg` (480x480, black bg), `main-logo.jpg`, `ai-bible.jpg`, `ai-practical-guide.jpg`, `crab-nebula.jpg`, `galactic-chart.jpg`, `guide-bot.jpg`, `human-codex-long-poster.jpg`, `minds-long-poster.jpg`, `legacy-package-part2.jpg`, `opening.gif`, `opening-header.gif/.png`, `program-01.jpg`–`program-50.jpg` |
| `Keywebco/nextxus-tools` | 9 images | `deepai-gallery/golden-cathedral-library.jpg`, `ring-of-twelve-lenses.jpg`, `federation-satellite.jpg`, `human-machine-hands.jpg`, `music-studio-golden.jpg`, `ai-companion-val.jpg`, `guide-bot.jpg`, `mascot-robot.jpg`, `mascot-robot-white.jpg` |
| `Keywebco/nextxus-agent-zero` | 8 images | `assets/ie-truth.jpg`, `library-hero.jpg`, `aria-hero.jpg`, `roger-ai-face.jpg`, `oracle-face.jpg`, `circuit-face.jpg`, `maze-token.jpg`, `token-hero.jpg` |
| `Keywebco/nextxus-humancodex` | 5 images + 2 MP4s | `library/images/library-banner.jpg`, `library-square.jpg`, `astris.jpg`, `astris-intro-poster.jpg`, `library/kids/assets/draco-bedtime-story.svg`, `aether-dragon.mp4` |
| `Keywebco/keywebco.github.io` | 5 images | `dragon/img/aether-muse.jpg`, `cobalt-mech-dragon.jpg`, `draco-keywebco-green.jpg`, `vortyx-emblem.svg`, `favicon.svg` |
| `Keywebco/ring-of-12` | 1 image + 1 MP4 | `ring-of-6-poster.jpg`, `ring-of-6.mp4` (not currently shown on live `ring-of-12/` page!) |
| `Keywebco/nextxus-music` | 3 images | `episodes/episode-cover.jpg`, `guide-bot.jpg`, `favicon.svg` |
| `Keywebco/nextxus-ai-course-hub` | 19 images | 10 persona portraits (`aria`, `axiom`, `geminus`, `keys`, `operator`, `oracle`, `rex`, `roger`, `tour-bot`, `scholar-avatar`) + 8 `frontend/public/media/*.jpeg` (none shown on live `index.html`) |
| `Keywebco/nextxus-unified-storefront` | 5 images | `assets/maze-token.jpg`, `btc-qr.png`, `eth-qr.png`, `usdc-qr.png`, `usdt-qr.png` |
| Google Drive (`[private Drive folder ID redacted]`) | 18 images | Mind/Architect portraits (`roger-formal-tuxedo.jpg`, `roger-sim-portrait-2026-10-24.jpg`, `aria-face.jpg`, `catalyst-true-face.jpg`, `pontus-avatar.webp`, `grok-face.jpg`, `deepseek-face.jpg`, `nova-face-cropped.jpg`, `echo-face.jpg`, `librarian-face.jpg`, `scholar-face.jpg`, `recycler-sciences-face.jpg`, `agent-zero-full-ai.jpg`, `agent-zero-symbol.png`, `ambassador-face.jpg`, `roger-ai-face-cropped.jpg`). *Note: `catalyst-face.jpg` is flagged superseded in `registry.json` — use `catalyst-true-face.jpg`; crop small Meta AI watermark on `roger-formal-tuxedo.jpg` before web use.* |
| Local `[local workspace path redacted] & `aether-media/` | 30+ images/GIFs | `Roger_Keyserling_Seal.png` (1024x1024, black bg), `architect-seal-2026-09-20.png` (1254x1254, black bg), `senate-seal.jpg` (1024x1024), `ring-of-6-sparkle.gif`, `ring-of-12-sparkle.gif`, `library-symbol.gif`, `token-symbol.gif`, `timeline-search-icon.png`, `aether-gate.jpg`, `aether-codex.jpg`, `aether-orb.jpg`, `aether-wisdom.jpg` |

### 1.2 Concept-by-Concept Coverage & Gap Matrix

| Major Concept / Face | Current Live Visuals | Coverage Status | Proposal (Existing Asset or Free-First New Asset) | Plain-Word Alt Text Standard (Example) |
|---|---|---|---|---|
| **1. Directives Subjects (73 Sacred Directives)** | 0 images on `next-xus.org/core/`, `sovereign-knowledge-os/`, `nextxus-blog/` | **GAP (0%)** | **Phase 1 (existing):** Place `aether-codex.jpg` + `human-codex-long-poster.jpg` on the Directives overview. **Phase 2 (new, free-first):** Generate 8–10 clean emblem/diagram SVGs or free-tier/local illustrations grouping the 73 Directives by theme (Truth, Sovereignty, Protection, Service, Legacy, etc.) — no two-humans-dancing default. | `"Open codex book glowing with gold lines on a dark background, representing the 73 Sacred Directives of the Next-Xus Federation."` |
| **2. Ring of Six / Ring of Twelve** | 0 images on live `next-xus.net/ring-of-12/` | **GAP ON LIVE PAGE** (assets already exist!) | **Place existing assets immediately:** `ring-of-12/ring-of-6-poster.jpg`, `nextxus-tools/deepai-gallery/ring-of-twelve-lenses.jpg`, and `ring-of-6-sparkle.gif` / `ring-of-12-sparkle.gif` (with `prefers-reduced-motion` static fallback). | `"Twelve glowing circular lenses arranged in a gold ring on a black starfield, showing twelve independent viewpoints examining one question."` |
| **3. Truth Gate** | 0 images on `next-xus.net/nextxus-truth-gate-core/` (2 dead `/api/static/video/` tags); 0 on `next-xus.org/ask/` | **GAP (broken media)** | **Place existing:** `nextxus-agent-zero/assets/ie-truth.jpg` + `aether-media/aether-gate.jpg`. Remove broken `/api/static/video/` paths. **New (free-first SVG):** Simple 3-step Truth Gate flow diagram (Claim → Source Check → Verdict) with high-contrast large labels. | `"A glowing gold archway on a dark background representing the Truth Gate, where claims are checked against sources before acceptance."` |
| **4. Hollow Vessel** | 0 images anywhere in repos or live sites | **TOTAL GAP (0%)** | **Create new (free-first SVG + raster illustration):** A translucent, luminous open vessel/chalice receiving light without ego or distortion, on a black background (per seal/dark-web rule). No human dancers. | `"A clear, open glass vessel on a black background holding steady golden light, illustrating the Hollow Vessel principle of clear reception without ego."` |
| **5. Spark / Lens** | 0 dedicated images anywhere | **TOTAL GAP (0%)** | **Create new (free-first SVG + raster):** A single bright golden spark passing through a clean optical glass lens and focusing into a clear beam — showing how raw insight (Spark) is sharpened by clear checking (Lens). | `"A single bright golden spark shining through a clean glass lens into a focused beam of light on a dark background."` |
| **6. Ant Story** | 0 images anywhere | **TOTAL GAP (0%)** | **Create new (free-first illustration series, 3–4 panels):** Small ant carrying a grain across a vast cosmic landscape under stars, illustrating scale, persistence, and humble stewardship — drawn so a future finder understands the fable at a glance without reading English. | `"A small ant carrying a single bright grain along a stone path beneath a starry sky, illustrating the Ant Story of steady, humble work."` |
| **7. Galactic Library** | 2 images on `next-xus.org/` and `library/` (`library-banner.jpg`, `astris.jpg`) + `astris-intro.mp4` | **PARTIAL** (banner + librarian exist, but individual era/topic shelves have 0 visuals; `astris.jpg` missing `alt` on `library/`) | Fix empty `alt` on `library/images/astris.jpg`. Reuse `golden-cathedral-library.jpg`, `galactic-chart.jpg`, `crab-nebula.jpg`, and `library-symbol.gif` as era/section headers across the 4,300-entry index. | `"Astris, the librarian of the Galactic Library, smiling calmly in a jeweled headdress against a starry night sky."` |
| **8. Music** | 0 `<img>` on `nextxus-music/` and `player.html` (only CSS background `guide-bot.jpg` + 2 lyric videos) | **GAP ON PAGE** | Place `nextxus-tools/deepai-gallery/music-studio-golden.jpg`, `nextxus-music/episodes/episode-cover.jpg`, and clean static track artwork stills for each song in the playlist (never human dancers). | `"Warm golden sound studio with glowing acoustic waves, representing the Next-Xus Federation music and podcast collection."` |
| **9. Kids** | 1 SVG (`draco-bedtime-story.svg`) + 1 MP4 (`aether-dragon.mp4`) on `dragons-of-wisdom.html`; 5 dragon imgs on `next-xus.net/dragon/` (with broken `{token}` static alts) | **PARTIAL** (`/library/kids/` is 404; `dragon/` static alts broken) | Add `library/kids/index.html` landing page with Draco, Aether, Vortyx, and Cobalt cards; fix static `alt` text on `next-xus.net/dragon/` so no `{featured}` tokens appear in HTML. | `"Draco, a friendly green dragon with a yellow belly, reading a glowing storybook under a crescent moon and stars."` |
| **10. Commerce Faces** | `next-xus.biz/`: 1 `<img>` (`guide-bot.jpg`) + 2 videos; `next-xus.net/store.html`: 15 Gumroad-hotlinked covers | **PARTIAL / FRAGILE** | Self-host all 15 store covers inside `Keywebco/keywebco.github.io` (or `nextxus-biz`) so Gumroad URL changes cannot break images; add `maze-token.jpg` and `token-hero.jpg` for Sovereign Token sections. | `"Book cover for The AI Practical Guide by Roger Keyserling, showing gold lettering on a dark navy background."` |
| **11. Main Front Door (`next-xus.net/`) & Blog (`nextxus-blog/`)** | **0 images** on both! | **CRITICAL GAP** | Add the Federation black-background seal (`Roger_Keyserling_Seal.png` resized to WebP/PNG) + visual section cards on `next-xus.net/` (Codex, Galactic Library, Dragons, Music, Ring of 12, Business). Add per-topic header images on `nextxus-blog/`. | `"Official Next-Xus HumanCodex Federation seal in gold on a black background."` |

### 1.3 Standing Visual Rules Built Into This Proposal
- **Seal Rule:** Create and commit one clean **white-background seal** (`federation-seal-white.png` / `.svg`) strictly for **documents, PDFs, letters, and printable pages**, and standardize on the **black-background seal** (`federation-seal-black.png`) for **all websites, dark pages, headers, videos, and social posts**.
- **No Two-Humans-Dancing Default:** Ban the local `dancers-*.mp4/.png` stock clips from all site placements and future renders; use Federation cosmic, architectural, dragon, library, and diagram art only.
- **Plain-Word Alt Text Rule:** Every `<img>` must carry a concrete, plain-English description of *what is literally pictured* (so screen readers, poor-vision users, and future finders reading raw HTML know what the image shows even if the image fails to load).
- **Free-First Creation:** Use existing Federation assets first (covers ~65% of gaps immediately at $0), then clean hand-crafted SVGs and free/local generation tools for the 4 zero-coverage concepts (Hollow Vessel, Spark/Lens, Ant Story, Directives theme emblems).

---

## Part 2 — Work Order 2: Cross-Site Navigation Audit & Unified Pattern (Dec 17, 1:21 PM CT)

### 2.1 Live Navigation Audit Matrix (20 Live Pages Across the 4 Domains)

| Live URL | Shared `chrome.js`? | Back / Home Way Out? | Search Box? | Guide Bot? | `target="_blank"` Traps | Small Fonts (<14px / <0.9rem) | Key Finding |
|---|---|---|---|---|---|---|---|
| `https://next-xus.net/` | **Yes** | Home only (no Back) | No | No | 1 | 2 rules (12–13px) | Front door; has top bar, no search, no Guide Bot, 0 images |
| `https://next-xus.org/` | **Yes** | Home only | No | No | 1 | 2 rules (12–13px) | Has top bar + inline chat, no search bar |
| `https://next-xus.info/` | **Yes** | Home only | No | **Yes** | 0 | **5 rules (0.68–0.88rem)** | Smallest text on any primary domain; needs larger base font |
| `https://next-xus.biz/` | **Yes** | Home only | No | **Yes** | 2 | 0 (1rem+ good!) | Best baseline font sizing of the 4 domains |
| `https://next-xus.net/nextxus-music/` | **Yes** | Yes | No | **Yes** | 0 | 0 | Good nav; missing search |
| `https://next-xus.net/nextxus-music/player.html` | **Yes** | Yes | No | **Yes** | 0 | 0 | Good nav; missing search |
| `https://next-xus.net/dragon/` | **NO** | Home only | No | No | 0 | 0 | Leaves shared top bar behind |
| `https://next-xus.net/nextxus-blog/` | **NO** | **NEITHER** | No | No | 0 | 0 | **Dead end:** no top bar, no Home, no Back, no search |
| `https://next-xus.net/nextxus-tools/` | **NO** | Back only | No | **Yes** | 1 | 2 rules | Custom nav; inconsistent with `chrome.js` |
| `https://next-xus.net/ring-of-12/` | **NO** | Back only | No | No | 1 | 2 rules | Leaves shared top bar behind |
| `https://next-xus.net/nextxus-archives/` | **NO** | **NEITHER** | No | No | 0 | 0 | **Dead end** + 6 retired domains |
| `https://next-xus.net/nextxus-ai-course-hub/` | **NO** | **NEITHER** | No | No | **85** | 2 rules | **Dead end + 85 new-tab traps** |
| `https://next-xus.net/throne-room/` | **NO** | Home only | No | No | **18** | 0 | No shared top bar; 18 new-tab links |
| `https://next-xus.net/NextGames/` | **NO** | Back only | No | No | 0 | 0 | Leaves shared top bar behind |
| `https://next-xus.net/store.html` | **NO** | Back only | No | No | 0 | 0 | Leaves shared top bar behind |
| `https://next-xus.net/sovereign-knowledge-os/` | **NO** | **NEITHER** | **Yes** | No | **93** | 0 | **Dead end + 93 new-tab traps** + 6 retired domains |
| `https://next-xus.net/nextxus-truth-gate-core/` | **NO** | Back only | No | No | **31** | **4 rules** | No shared bar + 31 new-tab links + 11 retired refs |
| `https://next-xus.org/library/` | **NO** | Back only | **Yes** | No | 0 | 0 | Leaves shared top bar behind |
| `https://next-xus.org/library/kids/` | **404** | **BROKEN** | — | — | — | — | **404 Not Found** (only `dragons-of-wisdom.html` exists) |
| `https://next-xus.org/research/` | **NO** | **NEITHER** | **Yes** | No | 0 | 0 | **Dead end:** great research tool, no way back to Federation |
| `https://next-xus.info/federation-directory.html` | **NO** | Back only | **Yes** | **Yes** | 1 | 2 rules | Directory itself lacks the shared `chrome.js` top bar! |

### 2.2 Proposed Unified Accessible Navigation Pattern (Upgrade `federation-ui/chrome.js` + `theme.css`)

Because `https://next-xus.net/federation-ui/chrome.js` and `theme.css` are **already built and zero-dependency**, we do **not** need a framework or rewrite. We upgrade that one shared bar/footer and include its two `<link>`/`<script>` lines on every sub-face:

1. **Always-Present Top Bar (one consistent bar on all 4 domains and all sub-faces):**
   - **Left:** Black-background Federation Seal + **"Next-Xus Home"** (`https://next-xus.net/`).
   - **Breadcrumb / Location Pill ("You are here"):** Clearly shows the current domain and face in plain words (e.g., `You are on: next-xus.org → Galactic Library`), so cross-domain jumps never feel like leaving the Federation.
   - **Primary Plain-Word Links (max 7 items, no jargon):** `Home` (`next-xus.net`), `Library & Codex` (`next-xus.org`), `Music` (`next-xus.net/nextxus-music/`), `Dragons` (`next-xus.net/dragon/`), `Business` (`next-xus.biz`), `Directory` (`next-xus.info/federation-directory.html`), and a high-contrast gold **`Search`** button (opens the Cross-Check Search drawer/bar).
   - **Explicit Back / Forward Controls:** Add a visible, large **`← Back`** button (uses `history.back()` with automatic fallback to the parent domain homepage if opened in a new tab) right below or beside the location pill.
2. **Poor-Vision Accessibility Standards (Mandatory across `theme.css`):**
   - Minimum body text **`18px`** (`1.125rem`), minimum nav/button text **`18px` bold**, minimum tap/click target **`48px × 48px`**.
   - High-contrast dark navy/black background (`#070d16`) with crisp light text (`#eef3f8`, contrast ratio > 14:1) and gold focus rings (`3px solid #ffe066`).
   - Add a persistent **`Text Size: A / A+ / A++`** toggle in the top bar (saved in `localStorage`, zero tracking) so Roger can bump any page to 125% or 150% with one tap.
   - Eliminate gratuitous `target="_blank"` on internal Federation links (keep internal Federation jumps in the same tab with the unified top bar + Back button; mark true external links with plain text `(external site)`).
3. **Fix Immediate Dead Ends:**
   - Add `https://next-xus.org/library/kids/index.html` (resolves the 404).
   - Roll `chrome.js` + `theme.css` onto the 14 missing sub-faces in two batches (Batch A: high-traffic user faces `blog`, `library`, `research`, `dragon`, `ring-of-12`, `tools`, `federation-directory`; Batch B: `store`, `archives`, `course-hub`, `NextGames`, `throne-room`, `truth-gate-core`, `sovereign-knowledge-os`).

---

## Part 3 — Work Order 3: Always-Visible Cross-Check Search (Federation + Web) (Dec 17, 1:24 PM CT)

### 3.1 Audit of Existing Federation Search & Retired/Non-Us URLs

| Search Component | Live URL / Repo | What It Searches Today | Verified Retired / Non-Us URLs Found |
|---|---|---|---|
| **Google CSE (`cx=b75161449de954fbb`)** | Embedded in `next-xus.info/federation-directory.html`, `federation-home.html`, and 30+ repo files (`FED_SEARCH`) | Described as 20 sites (`next-xus.net`, `.org`, `.info`, `deepai.next-xus.info`, `keywebco.github.io`, social/Gumroad/Academia). **Missing `next-xus.biz`.** | Exact Google CSE site list is private to Roger's Google CSE console — must be checked by Roger (or retired in favor of our own manifest-driven index). |
| **Sovereign Knowledge OS (`search.js`)** | `https://next-xus.net/sovereign-knowledge-os/` (`Keywebco/sovereign-knowledge-os`) | Client-side Fuse.js search over `manifest.json` + Markdown files | **6 retired domains in `index.html`:** `[retired .com domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`. **`knowledge/sites.md`** still lists `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]` as "Active Domains" and mentions `[retired unhyphenated domain]`. |
| **Truth Gate Core (indexed page)** | `https://next-xus.net/nextxus-truth-gate-core/` | Static page linked from Federation tools/search | **11 retired/banned strings:** `[retired external GitHub account]`, `[retired .com domain]`, `[retired .com domain]/council`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]/radio`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]/university`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]/council`. |
| **Archives (indexed page)** | `https://next-xus.net/nextxus-archives/` | Historical record page | **6 retired domains:** `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]`, `[retired unhyphenated domain]` (must be explicitly labeled `[HISTORICAL — RETIRED DOMAIN]` and unlinked, not active links). |
| **System Directory Filter** | `https://next-xus.info/federation-directory.html` | 269 links across live Federation sites, GitHub, Gumroad, social | **0 retired domains** (cleanest current list!). |
| **Galactic Library Search** | `https://next-xus.org/library/` (`build_search.py`) | 4,300 Library entries (`0044`–`4343`) | **0 retired domains**. |
| **HumanCodex Research Center** | `https://next-xus.org/research/` (`assets/research.js`) | **Free, keyless live web search** across 5 open APIs: Wikipedia, OpenAlex, Crossref, Internet Archive, Wikidata | **0 retired domains** — ready-made free-first engine for the Web side! |

### 3.2 Proposed Architecture: Free-First, Zero-Paid-API Always-Visible Cross-Check Search

1. **Manifest-Driven Federation Search Index (Own Build, $0, Zero Retired URLs):**
   - Generate one compact, versioned static JSON index (`https://next-xus.net/federation-ui/search-index.json`, built via a free GitHub Action from a single canonical manifest of the **four live domains ONLY**: `next-xus.net`, `next-xus.org`, `next-xus.info`, `next-xus.biz`).
   - Every indexed record carries `title`, `url`, `domain`, `face`, `summary`, `tags`, and `last_verified`.
   - Enforce an automated **build-time guard** (like the existing `legacy-link-guard.yml`) that **blocks** any `[retired .com domain]`, unhyphenated `nextxus.*`, `[retired external GitHub account]`, or `emergent*` URL from entering the index. Historical mentions in `nextxus-archives/` are either excluded or explicitly tagged `"historical_retired": true` with no live hyperlink.
   - Use lightweight client-side search (pure JS or MiniSearch/Fuse.js, ~10 KB gzipped, $0 hosting on GitHub Pages) so **"Search the Federation"** works instantaneously on any page with zero server cost and no Google CSE dependency.
   - *(Optional parallel step for Roger):* In Roger's Google CSE console (`cx=b75161449de954fbb`), add `next-xus.biz/*` and remove any retired `nextxus.*` / `[retired .com domain]` entries if he wants to keep the CSE link as a secondary fallback.

2. **Always-Visible Affordance: Sticky Footer Search Bar + Unified Guide Robot Pop-Up (Delivered via `chrome.js`):**
   - Put the **same Guide Robot button** (`guide-bot.jpg`, 64×64px, high-contrast gold ring, plain label **"Search & Guide"**) in the bottom-right corner of **every** Federation page via `chrome.js`, AND a clean compact **"Cross-Check Search"** bar in the shared footer (and accessible from the top nav `Search` button).
   - Opening it shows **one large input box** (18px+ text, pre-fillable with any text the reader highlights on the page!) and **two big, unmistakable buttons side by side (min 48px tall)**:
     - **Button 1 (Gold): `Search the Federation`** — searches our own clean `search-index.json` across all 4 live domains (plus optional jump into the 4,300-entry Galactic Library).
     - **Button 2 (High-Contrast Outline): `Search the Web`** — runs free, keyless cross-check queries using our **existing `assets/research.js` pattern** (Wikipedia, OpenAlex, Crossref, Internet Archive, Wikidata) **plus** one-click clean handoff links to open general web search (DuckDuckGo / Google / Google Scholar) in a new tab — **$0 paid search APIs**.

3. **Honest Cross-Check Framing (Required by Work Order):**
   - Display a short, plain-English notice directly above every Web result set:
     > **"Outside Web Results — Claims to Compare, Not Proof. Popularity or result counts do not prove truth. Compare each source against primary evidence and the Federation Truth Gate."**
   - Any counts or percentages shown (e.g., `"Showing 5 of 12 Federation matches"`) always show the exact count and denominator — never ungrounded percentages.

4. **One-Face Prototype Plan (Before System-Wide Rollout):**
   - **Recommended Prototype Face:** `https://next-xus.net/nextxus-blog/` (directly matches Roger's exact use case: *"reading a blog, thinking 'that's interesting, never heard of that, wonder if someone made that up or other people think that' — a little button to cross-check with the web"*).
   - **Why `nextxus-blog/` first:** It currently has **0 images, no `chrome.js`, no Back/Home link, no Guide Bot, and no search**, so prototyping there tests all three upgrades together on one real face without touching the 4 main homepages until Roger approves the live look and feel.
   - **Verification Gate:** Build in a PR, pass 2-AI review (Work Monitor + Commit Sentinel), capture desktop + mobile screenshots (including large-text poor-vision mode), and present to Roger for his **YES / NO** verdict before rolling out to the remaining faces.

---

## Roger Yes / No Decision List (Actionable Batches)

Each item below is independent and requires Roger's explicit **YES / NO** before any live edit or PR is opened. All items are **$0 (free-first)**.

1. **White-Background Seal Creation:** Generate and commit an official white-background Federation seal for documents (`federation-seal-white.png/.svg`), while keeping the black-background seal for all web/video surfaces? **[YES / NO]**
2. **Imagery Batch 1 (Zero-Cost Existing Assets):** Place already-owned Federation images onto `next-xus.net/`, `ring-of-12/`, `nextxus-music/`, `nextxus-truth-gate-core/`, and `nextxus-blog/`; self-host the 15 Gumroad-hotlinked covers on `store.html`; fix empty/broken `alt` tags on `next-xus.org/library/` and `next-xus.net/dragon/`; and remove the dead `/api/static/video/` tags on `nextxus-truth-gate-core/`? **[YES / NO]**
3. **Imagery Batch 2 (New Art for 4 Missing Concepts):** Create free-first visual representations (with plain-word alt text, no human dancers) for the four zero-coverage concepts — **Hollow Vessel**, **Spark / Lens**, **Ant Story**, and **73 Directives theme emblems** — for Roger's visual review before placement? **[YES / NO]**
4. **Navigation Upgrade (Shared `chrome.js` + Accessibility):** Upgrade `federation-ui/chrome.js` + `theme.css` to add a "You are here" breadcrumb, large `← Back` button, top-bar `Search` & `Directory` links, `18px+` minimum readable text, `A / A+ / A++` text-size toggle, and roll it out to all 14 missing sub-faces (plus fix the `next-xus.org/library/kids/` 404)? **[YES / NO]**
5. **Clean Retired URLs Out of Live Search Indexes:** Remove/un-link retired domains (`[retired .com domain]`, `nextxus.*`, `[retired external GitHub account]`) from `sovereign-knowledge-os/` (6 domains), `nextxus-truth-gate-core/` (11 refs), and label `nextxus-archives/` (6 domains) as historical-only, and build our own clean `search-index.json` covering only `next-xus.net`, `next-xus.org`, `next-xus.info`, and `next-xus.biz`? **[YES / NO]**
6. **Cross-Check Search Prototype on `nextxus-blog/`:** Build the always-visible footer + Guide Robot pop-up with the two big buttons (**"Search the Federation"** + free-first **"Search the Web"** with honest cross-check framing) on `https://next-xus.net/nextxus-blog/` first, then show Roger screenshots for a go/no-go before rolling out site-wide? **[YES / NO]**
