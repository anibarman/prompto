# Changelog

All notable changes to **prompto** are documented in this file.

## [2026-12-14] — Inspector Scroll Fix & GitHub Pages PWA Bundle

### Fixed
* **Inspector Drawer Scroll Jump on Interaction:** Replaced vertical-scroll-hijacking `scrollIntoView()` calls on `#drawer-subtabs` and `#pr-workflow-rail` inside `renderDrawer()` with a horizontal-only scroll helper (`scrollChildHorizontallyIntoView`) triggered only on actual tab switches.
* **Scroll Preservation Across Rebuilds:** Added `captureDrawerScrollState()`, `restoreDrawerScrollState()`, and temporary `minHeight` locking during same-tab `renderDrawer()` and `renderPoseEncyclopaediaModule()` updates to preserve both `#drawer-sheet-body` and inner scrollable lists (`#pose-cards-grid`, `.gs-browser-grid`, `.pr-pbr-slot-list`, `.pr-morph-scroll`).
* **Chromium Scroll-Anchoring Drift:** Added `overflow-anchor: none` on `.drawer-sheet` to prevent prepended cards from shifting scroll position.
* **Studio Card Remounts & Canvas Picking:** Wrapped standalone studio card remounts (`MorphTargetStudio`, `PBRMaterialStudio`, `BoneGizmoStudio`, `WeightBrushStudio`, `UnifiedTimelineStudio`, `mountBlueprintCardIfNeeded`) with scroll preservation and replaced nested `row.scrollIntoView()` in `PBRMaterialStudio` with container-local vertical scrolling.
* **Focus-Induced Scroll Jumps:** Added `{ preventScroll: true }` to programmatic `.focus()` calls inside drawer search inputs, filter clear buttons, clipboard fallback, and `DialogManager`.

### Added
* **PWA & Offline Shell:** Added `sw.js` (network-first HTML, stale-while-revalidate static/CDN assets), complete `manifest.webmanifest`, `apple-touch-icon.png`, `favicon.svg`, and standard/maskable PNG app icons in `assets/`.
* **GitHub Pages Optimization & SEO:** Added `.nojekyll`, `.gitignore`, `robots.txt`, `sitemap.xml`, custom dark-glass `404.html`, canonical URL metadata, and OpenGraph social preview (`assets/og-preview.png`).
* **Documentation:** Updated `README.md` with direct live app launch link, feature overview, keyboard shortcuts table, and local/PWA setup instructions.

## [2026-12] — Core Studio Architecture
* Interactive Three.js 3D viewport with 360° orbit (including nadir angles), responsive 50/50 split-screen, foldable device support, and floating 3D Pop-Out Viewport (`Shift+P`).
* 24-bone / 26-landmark volumetric Auto-Rig editor with deformation QA checks, bone gizmo manipulation, and symmetrical bone-weight brush.
* 224+ pose biomechanical library, global wardrobe catalog, PBR Material Inspector, ControlNet pass exporter, Shot List batch ZIP renderer, and IndexedDB / Disk Vault persistence.
