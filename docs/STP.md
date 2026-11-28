# Software Test Plan (STP) - RADIUS ARCHIVE

**Document Version:** 4.2  
**Date:** November 28, 2026  
**Status:** Active  
**Reference Document:** STD v4.2  

---

## 1. Introduction

### 1.1. Purpose
This Test Plan defines the strategy, approach, and specific test cases required to validate the RADIUS ARCHIVE website and its two Android mobile applications. It details how we will verify mobile video functionality, Formspark integration, layout fixes, Project Pages, Archive Dossiers, Easter Eggs, and automated tests.

### 1.2. Scope
The testing covers EN and RU language versions of the site, the RADIUS ARCHIVE APK, and the KVAZAR-580 APK. The primary focus areas are:
*   Archive Room (CRT & Tape Monitor players).
*   Form submission and modal interactions.
*   Global responsive navigation.
*   Project Pages (18 projects, tracklists, dossiers).
*   KVAZAR-580 native storage and keyboard handling.
*   Easter Eggs and Mobile App Download links.

---

## 2. Test Items

*   **HTML Files:** All 18 project pages and their `/ru/` counterparts, `kvazar-terminal.html` / `ru/kvazar-terminal.html`.
*   **JavaScript:** `assets/js/main.js`, inline scripts.
*   **Data:** `archive-data.json`, `signal-status.json`.
*   **Android Builds:** `app-debug.apk` (RADIUS ARCHIVE), `Kvazar-580.apk` (KVAZAR-580).

---

## 3. Features to be Tested

### 3.1. Global Navigation & Layout
*   **TC-NAV-MOB-01:** Verify mobile "MENU" toggle works.
*   **TC-NAV-LAYOUT-01:** Verify long strings in Signal Room don't cause horizontal scroll.
*   **TC-NAV-ANDROID-01:** Verify "Signal Room" is absent from RADIUS APK navigation.
*   **TC-NAV-KVAZAR-01:** Verify KVAZAR-580 app navigation (tabs) works correctly.

### 3.2. Archive Room (Media Players)
*   **TC-ARC-01 (CRT):** Verify catalog loading and folder expansion.
*   **TC-ARC-02 (CRT):** Verify track click updates log/channel ID.
*   **TC-ARC-03 (CRT):** Verify search functionality.
*   **TC-ARC-04 (Reel):** Verify release catalog loading.
*   **TC-ARC-05 (Reel):** Verify album click activates card/Tape Monitor.
*   **TC-ARC-06 (Reel):** Verify Stop button resets status.
*   **TC-ARC-ANDROID-01:** Verify Android WebView starts playback with sound (no `setTimeout`, visible player).

### 3.3. Form Submissions (Optimistic UI)
*   **TC-FORM-01:** Verify button text changes to "Transmitting...".
*   **TC-FORM-02:** Verify form resets and success modal opens regardless of API response.

### 3.4. Modal Accessibility
*   **TC-MODAL-01:** Modal closes via "Close" button.
*   **TC-MODAL-02:** Modal closes via background overlay.
*   **TC-MODAL-03:** Modal closes via `Escape` key.

### 3.5. Project Pages (18 Projects)
*   **PP-01 to PP-12:** Standard checks for album cards, statuses, tracklists, modals, deep-links, and dossiers.

### 3.6. KVAZAR-580 Application (Android)
*   **KV-01:** Verify data persistence. Add task, kill app, reopen — task remains.
*   **KV-02:** Verify keyboard handling. Focus textarea in "Saturday"/"Sunday", keyboard appears, textarea scrolls above it.
*   **KV-03:** Verify theme toggle. Click Day/Night switch, colors change, persists after restart.
*   **KV-04:** Verify localization. Switch EN/RU, all labels update instantly.
*   **KV-05:** Verify scrolling. After entering text in last day, scroll up to Monday is possible.

### 3.7. Easter Eggs & Mobile App Download
*   **EG-01:** Console output `OPERATOR ID: 7749`.
*   **EG-02:** Signal Room (Web) contains link to `/resume/`.
*   **EG-03:** About page (APK) contains link to `resume.html`.
*   **TC-APK-DL-01:** Homepage "Mobile Terminal" button links to RADIUS APK.
*   **TC-APK-DL-02:** `kvazar-terminal.html` button links to KVAZAR APK.
*   **TC-APK-DL-03:** Homepage and `phasezero.html` dossier contain links to KVAZAR terminal page.

---

## 4. Test Approach & Strategy

### 4.1. Automated Testing (Playwright)
*   **Cross-Browser:** Chromium, Firefox, WebKit.
*   **Mocking:** Formspark and YouTube API calls mocked.
*   **Function Mocking:** `window.copyLink` mocked.
*   **Stability:** Use `scrollIntoViewIfNeeded()` and class assertions.

### 4.2. Manual Mobile Testing (Android)
*   **Device/Emulator:** Install APKs on physical device or emulator.
*   **Focus:** WebView autoplay, touch interactions, hardware back button, UI scaling, native keyboard behavior.

---

## 5. Pass/Fail Criteria

*   **PASS:** Observed behavior matches STD requirements (web and APKs).
*   **FAIL:** UI breaks, modal fails to open, media players fail, data is lost in KVAZAR-580.

---

## 6. Test Environment

*   **OS:** Windows 10/11
*   **Local Server:** Node.js `http-server` (port 8000)
*   **Browsers:** Chromium, Firefox, WebKit.
*   **Live:** GitHub Pages, GitHub Releases.
*   **Mobile:** Android Emulator (Medium Phone API 37.0) / Physical Device.

---

## 7. Risks and Mitigations

*   **Risk:** GitHub Pages deployment delays. *Mitigation:* Wait 2-3 minutes post-push.
*   **Risk:** Formspark API limits. *Mitigation:* "Optimistic UI" and API mocking.
*   **Risk:** YouTube API changes. *Mitigation:* Mocked API responses.
*   **Risk:** Clipboard API restrictions. *Mitigation:* Mocked `copyLink`.
*   **Risk:** Android WebView autoplay blocks. *Mitigation:* Explicit user tap, `playsinline`, no `setTimeout`.
*   **Risk:** APK installation blocks. *Mitigation:* Manual approval for unknown sources.
*   **Risk:** KVAZAR-580 data loss. *Mitigation:* Use `@capacitor/preferences` instead of `localStorage`.
*   **Risk:** KVAZAR-580 keyboard overlap. *Mitigation:* `@capacitor/keyboard` plugin and `visualViewport` JS logic.