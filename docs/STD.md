# Software Test Documentation (STD) - RADIUS ARCHIVE

**Document Version:** 4.2  
**Date:** November 28, 2026  
**Status:** Active  
**Project:** RADIUS ARCHIVE (Website & Android Apps)  
**Repository:** GitHub Pages (`rtvarchive.github.io`)

---

## 1. Introduction

### 1.1. Purpose
This document defines the testing requirements, environment, and architectural constraints for the RADIUS ARCHIVE website and its two Android mobile applications (RADIUS ARCHIVE and KVAZAR-580). It serves as the foundation for the Test Plan (STP) and Test Report (STR).

### 1.2. Scope
The testing scope includes the EN and RU versions of the website and the two Android APKs. Focus areas include global navigation, the Archive Room, Signal Room, About page, Project Pages (all 18 projects), Archive Dossiers, and Easter Eggs. For the Android apps, specific WebView constraints, mobile UI adjustments, and native storage (Preferences) are tested.

---

## 2. System Architecture & Environment

*   **Frontend Stack:** HTML5, CSS3, Vanilla JavaScript (ES6).
*   **Mobile Framework:** Capacitor.
*   **Hosting:** GitHub Pages (Web), GitHub Releases (APK distribution).
*   **External APIs:** YouTube IFrame Player API, Formspark.
*   **Testing Framework:** Playwright.
*   **Supported Browsers:** Chromium, Firefox, WebKit (Safari). Android WebView (API 23+).
*   **Local Environment Constraint:** Web testing requires a local HTTP server. Android testing requires building and installing APKs on emulator/physical device.

---

## 3. Functional Requirements

### 3.1. Global Navigation & Layout
*   **Desktop/Mobile Split:** Full menu on desktop. Hidden behind "MENU" toggle on mobile (< 720px).
*   **Layout Integrity:** Long strings must not break layout (`word-break: break-all`, `overflow-wrap: anywhere`).
*   **Android App Differences:** In the RADIUS APK, "Signal Room" is removed from main navigation (accessible via direct URL). The KVAZAR-580 app has no navigation to the main archive, only its own internal tabs.

### 3.2. Archive Room (Section 01 - CRT Monitor)
*   **Desktop:** Clicking a track hides standby image and loads YouTube video.
*   **Mobile (iOS/Android):** Player must include `'playsinline': 1`. No overlays covering the player.
*   **Android WebView Constraint:** Autoplay blocked unless triggered by explicit tap. `playVideo()` via `setTimeout` fails. Player must be visible (`opacity: 1`).

### 3.3. Archive Room (Section 02 - Reel-to-Reel)
*   **Desktop:** Visually hidden YouTube player controlled via custom UI.
*   **Mobile:** Player exposed via "Tape Monitor" UI window (`1:1` aspect ratio).
*   **Android WebView Constraint:** `loadPlaylist` and `playVideo` must be called synchronously within click handler.
*   **Testing Requirements:** Verify catalog loading, album click, search, Stop button reset.

### 3.4. Forms (About Page & Signal Room)
*   **Service Provider:** Formspark.
*   **Optimistic UI Logic:** Form resets and success modal opens regardless of HTTP response.
*   **Modal Behavior:** Closable via "Close", background overlay, and `Escape`.

### 3.5. Project Pages (All 18 Projects)
*   **Album Cards:** Correct number of cards displayed.
*   **Statuses:** Correct `available` or `soon` status.
*   **Tracklists:** Correct tracks in groups (`.tracklist-group`), total count matches header.
*   **Listen Modal:** Opens via button or deep-link (`?listen=...`). Closes correctly.
*   **Archive Dossier:** Collapsible section with dynamic tabs. "Show all" button reveals hidden images.

### 3.6. KVAZAR-580 Application (Android)
*   **Data Storage:** Must use `@capacitor/preferences` (not `localStorage`) to prevent data loss on cache clear.
*   **Keyboard Handling:** Input fields must scroll above the soft keyboard using `visualViewport` and `@capacitor/keyboard` events.
*   **Themes:** Day/Night toggle must work and persist via `localStorage`.
*   **Localization:** RU/EN switch must instantly update all interface text.

### 3.7. Easter Eggs & Mobile App Download
*   **Console Logs:** `main.js` outputs `OPERATOR ID: 7749`.
*   **Hidden Link (Web):** Signal Room (EN & RU) contains a link to the resume.
*   **Hidden Link (Android APK):** Located on the About page under "Personnel File".
*   **Download Link:** Homepage (Section 01) displays "Mobile Terminal" button. `phasezero.html` dossier and homepage contain links to the KVAZAR-580 terminal page.

---

## 4. Non-Functional Requirements

### 4.1. Cross-Browser & Responsiveness
*   Fully functional on Chrome, Firefox, Safari, Edge, and Android WebView.
*   Layout adapts from 320px to 4K.
*   **Automated Testing:** All web tests must pass in Chromium, Firefox, and WebKit.

### 4.2. Localization (i18n)
*   EN (root) and RU (`/ru/`) versions must have 1:1 functional parity.

---

## 5. Defect Management & Known Constraints

*   **Formspark Free Tier:** Monthly submission limit.
*   **GitHub Pages Cache:** 1–3 minute delay for deployment.
*   **Video Autoplay Policies:** Mobile browsers strictly enforce autoplay policies.
*   **Headless Browser Rendering:** Playwright may not trigger CSS animations instantly. Tests use `scrollIntoViewIfNeeded()`.
*   **Clipboard API:** Tests must mock `window.copyLink`.
*   **APK Installation:** Requires manual approval ("Install from unknown sources").
*   **Android WebView Keyboard:** Native keyboard resizing often fails in edge-to-edge mode. The KVAZAR-580 app uses a custom JS solution with `@capacitor/keyboard`.