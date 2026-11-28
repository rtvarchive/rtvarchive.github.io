# RADIUS ARCHIVE — RADIUS TV ARCHIVE

An independent archival music project built around a fictional television center in the closed city of Radinsk (1976–1998). 

The project reconstructs lost recordings, broadcasts, and artifacts from a parallel history, presented through a dark, retro-futuristic web interface inspired by Soviet television, VHS aesthetics, and analog tape degradation.

> **Disclaimer:** A work of fiction. RADIUS ARCHIVE is an original archival reconstruction project. All characters, bands, institutes, and events are fictional.

## QA & Documentation
This project includes a full Software Testing Life Cycle (STLC) documentation:
- [Software Test Plan (STP)](docs/STP.md)
- [Software Test Description (STD)](docs/STD.md)
- [Software Test Report (STR)](docs/STR.md)

Automated tests are built with Playwright and run via GitHub Actions.

## Project Structure

- `index.html` / `ru/index.html` — Home page (hero, catalog, channels, manifesto)
- `projects.html` / `ru/projects.html` — Full catalog of musical projects with filters (18 projects)
- `archive-room-en.html` / `ru/archive-room.html` — Interactive Archive Room (CRT Monitor & Tape Monitor players)
- `signal-room-en.html` / `ru/signal-room.html` — Duty Shift dashboard, signal integrity log, and interference reports
- `about.html` / `ru/about.html` — Archive lore, timeline, and Formspark submission
- `kvazar-terminal.html` / `ru/kvazar-terminal.html` — **NEW:** Landing page for the KVAZAR-580 mobile app, featuring the album tracklist and lore.
- `resume.html` — Developer's portfolio / engineering dossier (Easter Egg, moved to root for mobile compatibility)
- `404.html` / `ru/404.html` — Custom "Signal Lost" error page with CRT test card
- `[project-name].html` — Individual project pages (e.g., `605.html`, `phasezero.html`, `ritual84.html`, etc.). Each page features an interactive "Archive Dossier" with tabs for photos and documents.
- `assets/css/styles.css` — Global design system (colors, typography, layout)
- `assets/js/main.js` — Core interactive logic (filters, modals, mobile menu, form submission, dossier toggles, Easter Eggs)
- `assets/img/` — Cover art, banners, and the 404 TV test card.
- `tests/` — Playwright test suite (spec files and Page Objects).
- `android/` — Native Android project folder for RADIUS ARCHIVE (Capacitor).
- `android-kvazar/` — Native Android project folder for KVAZAR-580 (Capacitor).
- `assets/` (root) — Source assets for Capacitor (contains icons for both apps).

## Tech Stack

- **Static HTML / CSS / JS** — No build step, no frameworks.
- **Typography:** Google Fonts (`Bebas Neue`, `Syne`, `JetBrains Mono`).
- **Responsive:** Mobile-first, fluid typography, adaptive grids.
- **Accessibility:** Semantic landmarks, `aria` attributes, focus states, skip-links.
- **Forms:** Integrated with [Formspark](https://formspark.io/) for archive submissions and bug reports.
- **Media:** YouTube IFrame Player API (CRT & Tape Monitor playback).

## Android Applications (APK)

In addition to the web version, RADIUS ARCHIVE has two native Android applications built with Capacitor.

### 1. RADIUS ARCHIVE (Mobile Terminal)
- **Framework:** Capacitor (WebView).
- **Distribution:** GitHub Releases. Download button on homepage.
- **Mobile Optimizations:** YouTube IFrame player is adapted (visible, `playsinline`, explicit user-gesture).
- **UX Changes:** Streamlined menu, "Signal Room" accessible only via direct URL, Easter Egg moved to About page.

### 2. KVAZAR-580 (Control Console)
- **Purpose:** An offline utility (Weekly Planner, Inbox, Shopping List) tied to the lore.
- **Framework:** Capacitor. Uses `@capacitor/preferences` for native data storage.
- **UI/UX:** Retro terminal interface, Day/Night themes, custom keyboard handling.
- **Distribution:** GitHub Releases. Landing page `kvazar-terminal.html` provides lore and download link.

## Core Interactions

- **Archive Room:** 
  - **CRT Monitor:** Plays YouTube fragments with custom knobs. Optimized for mobile with `playsinline`.
  - **Tape Monitor:** Plays YouTube Music playlists on a reel-to-reel UI. A visible square player window (260x260px on desktop, 1:1 on mobile) centered between the reels.
- **Playlists & Modals:** Each project page features a streaming modal triggered by the "Listen on all platforms" button or the `?listen=1` deep link.
- **Archive Dossier:** Each project page features a collapsible dossier with unique tabs (Photos/Documents, Stills/Notes, etc.) and an optional "Show all" button for hiding extra images.
- **Filters:** The Projects page includes genre filtering with a "Show More" toggle.
- **Submissions (Optimistic UI):** Forms on About and Signal Room pages always show a success modal and reset, regardless of the API response.
- **404 Error:** A custom 404 page styled as a malfunctioning Soviet television test card.

## Customising

Design tokens (colors, fonts, spacing) are defined as CSS custom properties at the top of `assets/css/styles.css`. Update these variables to adjust the global theme.

## Testing & QA

The project is prepared for automated testing (Playwright). 
Key elements are marked with `data-testid` attributes to ensure stable selectors for QA automation.

**Test Coverage:**
- **Navigation:** Header links, language switcher, mobile menu.
- **Projects:** Filtering, statuses, and detail page modals.
- **Project Pages:** 18 pages (EN & RU) with tracklist validation, dossier toggles, and dynamic photo/video tabs.
- **Archive Room:** 10 test cases covering catalog loading, search, accordions, track/album clicks, and playback controls.
- **Forms:** Optimistic UI logic, modal closures.
- **Cross-Browser:** All tests are configured to run on Chromium, Firefox, and WebKit.

**Note on API Limits:** Automated tests use Playwright's `page.route()` to mock Formspark and YouTube API responses.

## Easter Eggs

- **Console:** Open DevTools (F12) to see the RADIUS ARCHIVE system initialization log and the personnel dossier path.
- **Signal Room:** A hidden link (`SYSTEM OPERATOR ID: 7749`) in the dashboard leads to the developer's resume page.
- **About Page:** The "Personnel File" block in the left column also links directly to the developer's dossier (`resume.html`), serving as the primary Easter Egg in the mobile app.
- **KVAZAR-580:** The `phasezero.html` project page contains a hidden link in its archive dossier to the KVAZAR-580 terminal page.

-----------------------------------------------------------

```mermaid
graph TD
    classDef git fill:#e8d8bb,stroke:#c83d73,stroke-width:2px,color:#0b0d14;
    classDef action fill:#1c1e2b,stroke:#6c8fa3,stroke-width:2px,color:#e8d8bb;
    classDef test fill:#76527f,stroke:#c83d73,stroke-width:2px,color:#ffffff;
    classDef result fill:#0b0d14,stroke:#7b9c91,stroke-width:2px,color:#7b9c91;
    classDef fail fill:#1c1e2b,stroke:#ff3333,stroke-width:2px,color:#ff3333;

    A[Developer]:::git -->|git push| B[GitHub Repository]:::git
    B --> C{Event}:::action
    C -->|Push / PR| D[GitHub Actions]:::action
    C -->|Cron: 0 0,12 * * *| D
    
    D --> E[Install Playwright Browsers]:::action
    E --> F[Run Playwright Tests]:::test
    
    F -->|186 tests| G{All Tests Passed?}:::test
    
    G -->|Yes| H[Generate signal-status.json]:::result
    G -->|No| I[Log Errors to JSON]:::fail
    
    H --> J[Commit & Push JSON]:::result
    I --> J
    
    J --> K[GitHub Pages]:::result
    K --> L[Signal Room Page]:::result
    L -->|fetch signal-status.json| M[Dynamic Dashboard]:::result