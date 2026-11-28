# Software Test Report (STR) - RADIUS ARCHIVE

**Document Version:** 4.2  
**Date:** November 28, 2026  
**Status:** Final Report for Sprint 5–8 & Android Builds  
**Reference Documents:** STD v4.2, STP v4.2

---

## 1. Executive Summary

This report summarizes the testing activities for the RADIUS ARCHIVE website, the RADIUS ARCHIVE Android app, and the KVAZAR-580 Android app. The focus was on completing all 18 project pages, integrating Archive Dossiers, ensuring cross-browser stability, adapting WebView playback, and implementing native storage/keyboard handling for KVAZAR-580.

A total of **186 automated test executions** were conducted across 3 browser engines (Chromium, Firefox, WebKit). All **186 tests passed successfully**. Manual testing was performed on both Android APKs (Emulator API 37.0) to verify WebView-specific behaviors, native storage, and keyboard interactions. Coverage includes navigation, players, forms, project pages, dossiers, Easter Eggs, KVAZAR-580 persistence, and download flows.

---

## 2. Test Environment

*   **Local (Web):** Windows 10, Node.js `http-server`.
*   **Local (Android):** Android Studio, Emulator (Medium Phone API 37.0).
*   **Live:** GitHub Pages, GitHub Releases.
*   **Browsers:** Chromium, Firefox, WebKit.
*   **Mobile Runtime:** Android WebView (Capacitor).

---

## 3. Test Execution Metrics

*   **Total Automated Test Cases (Web):** 62
*   **Total Executions (Cross-Browser):** 186
*   **Passed:** 186
*   **Failed:** 0
*   **Pass Rate (Web):** 100%
*   **Manual Android Checks:** 20 (Navigation, Player tap, Icon, Install flow, KVAZAR-580 data/keyboard/theme) — All Passed.

---

## 4. Key Testing Activities & Results

### 4.1. Project Pages & Dossiers
*   **Coverage:** Updated tests for all single/multi-album projects. Verified tracklist counts, modal open/close, and deep-linking. Dossiers tested for toggle logic and "Show all" button state.
*   **Stability Fixes:** Replaced conflicting `data-more-btn` with pure `onclick` logic.

### 4.2. Android App Integration (RADIUS ARCHIVE)
*   **WebView Autoplay Fix:** Verified synchronous `loadVideoById` inside click handler works. Removed `origin` parameter and set `opacity: 1` on player container.
*   **App Icon:** Generated and verified custom icon assets.
*   **Mobile UX:** Verified "Signal Room" removed from mobile navigation and "Personnel File" Easter Egg placed correctly.

### 4.3. Android App Integration (KVAZAR-580)
*   **Data Persistence:** Verified `@capacitor/preferences` saves data correctly after app restart.
*   **Keyboard Handling:** Tested custom `visualViewport` + `@capacitor/keyboard` logic. Input fields scroll above keyboard, and list scrolls freely up/down.
*   **Theme & Language:** Verified Day/Night toggle and RU/EN switch persist and update instantly.
*   **App Icon:** Generated and verified custom "M" logo icon.

### 4.4. Easter Eggs & Download Flows
*   **Coverage:** Verified console logs and hidden links. Tested "Mobile Terminal" button and `kvazar-terminal.html` download button.

---

## 5. Defects Found and Resolved

*   **DEF-01 (Tracklist Count Mismatch):** Fixed selectors to `ol.project-tracks li`.
*   **DEF-02 (Show All Button Logic):** Fixed by removing `data-more-btn` and using pure `onclick`.
*   **DEF-03 (Android WebView Autoplay Block):** Fixed by removing `setTimeout`, setting `opacity: 1`, and calling `playVideo()` synchronously.
*   **DEF-04 (Broken Paths after Relocation):** Fixed relative paths in `resume.html` after moving to root.
*   **DEF-05 (KVAZAR-580 Keyboard Overlap):** Fixed by adding `@capacitor/keyboard` plugin, setting `resize: none`, and implementing custom `visualViewport` scroll logic.
*   **DEF-06 (KVAZAR-580 Data Loss):** Fixed by switching from `localStorage` to `@capacitor/preferences`.
*   **DEF-07 (KVAZAR-580 Day Compression):** Fixed by adding `flex: 0 0 auto` to day groups, preventing them from shrinking.

---

## 6. Conclusion & Next Steps

The web platform is stable, with 186 passing tests covering core functionality. Both Android APKs are fully functional. RADIUS ARCHIVE delivers media within WebView constraints, while KVAZAR-580 provides reliable offline data persistence and native keyboard handling.

**Next Steps:**
1.  **Localization of Tests:** Adapt Project Pages tests for RU versions.
2.  **Continuous Playback:** Add tests for automatic track transition logic.
3.  **App Store Preparation:** Prepare Release builds (`.aab`) and store listings for both apps if Google Play distribution is desired.