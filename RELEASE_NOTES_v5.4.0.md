# 🚀 FlickTrove v5.4.0

> **Follow actors and directors to track upcoming films and series, alongside three new chronological Editorial Collections, sharper 3D subject depth parallax, Firestore listener/quota hardening, and 29-language localization.**

## ✨ Main Highlights

- **New Editorial Collections (`EditorialCollectionRepository` & Firestore)**: Added three new diegetic chronological universes across `data/editorial_collections/`, offline bundled assets, and `/editorial_collections` on Firestore—bringing the curated catalog to 11 sagas:
  - **The Boys Universe** (`the_boys_universe` — 7 entries): Full Vought timeline from *Vought Rising* and *Diabolical* through the season-by-season crossover between *The Boys* (`Stagioni 1–3`, `Stagione 4`, `Stagione 5`) and *Gen V* (`Stagione 1`, `Stagione 2`) using `seasonScope`.
  - **Westeros: A Song of Ice and Fire** (`westeros_universe` — 3 series): Unifies *House of the Dragon*, *A Knight of the Seven Kingdoms*, and *Game of Thrones* in chronological order.
  - **Jurassic Universe** (`jurassic_universe` — 9 entries): Connects all 7 live-action films from *Jurassic Park* to *Jurassic World Rebirth* alongside the canonical Netflix animated series *Camp Cretaceous* and *Chaos Theory*.
- **Follow Actors & Directors**: Follow cast and crew from their person profiles, then browse their upcoming dated movies and TV series in a dedicated release timeline or calendar. Media are deduplicated when multiple followed people share a credit.

---

## 🎨 UI Polish, Dialog Geometry & Micro-Interactions

- **Edge-Aware Spatial Subject Segmentation & Limb/Tip Rescue (`SpatialDepthSegmenter`)**: Replaced naive 3x3 Gaussian alpha feathering with a tighter `5×5` (`radius = 2`) `O(N)` luminance-guided filter, 8-connected hysteresis expansion (`>= 0.22f`), `14px` BFS proximity rescue for mist- or glow-separated extremities, and aligned `[0.24f..0.62f]` alpha/inpaint ramps—keeping thin hands, wrists, and spire tips cleanly attached.
- **Refined Hero Carousel Swipe Parallax (`HeroSpotlightCarousel`)**: Tuned horizontal depth separation (`40dp` foreground vs `32dp` background) and subtle background blur (`3dp`) with tighter inpaint margins (`3px`) and center-crop coverage gating (`68%`), preventing edge-cropped subjects from detaching or smudging during swipes.
- **Subject Parallax Toggle & Settings / Guest Card Polish**: Added a dedicated Subject Parallax toggle in Settings, refined Settings UX spacing, and improved Guest account card translucency.
- **Unified `SquircleShape` Icon Badges & Concentricity Polish**: Introduced a continuous-curvature `SquircleShape` (`FlickTroveSquircleShape`) in `Shape.kt` and applied it across Settings, Filter platforms, Folder pickers, Stats cards, and Detail technical/provider badges, while preserving exact `R_outer - P` concentricity in `DetailReleaseDatesModal`, `QuickFolderModal`, `QuickRatingModal`, `QuickNoteModal`, `SettingsSection`, `SettingsDataSections` (Credits & `AttributionRow` 4-layer cascade), and `TimeStatsCards`.
- **Smooth Suggested Genres Expansion (`SearchSuggestedFiltersRow`)**: Fixed top-edge clipping during expand/collapse (`expandFrom = Alignment.Top`) and added `horizontalFadingEdges` gradients to the suggested genres/themes row in Search.
- **Person Follow & Release Controls**: Added an animated profile bell that is outlined when inactive and filled when following with alerts enabled. The followed-people summary card now opens the release schedule with whole-card bounce feedback and a list/calendar switcher; long localized titles stay centered and ellipsized.

---

## ☁️ Cloud Sync, Performance & Resilience

- **Firestore Listener Leak Cleanup & Read Reduction**: Replaced uncleaned `addSnapshotListener` calls in `AccountScreen` and `AccountModals` with `DisposableEffect` cleanup (`registration?.remove()`), skipped anonymous users and added a 12-hour TTL cooldown for `/supporters/{email}` lookups in `SupporterRepository`, and switched `BlockedAuthorsManager` from a permanent startup listener to a 6-hour TTL on-demand sync when entering comments or blocked-user settings.
- **Hardware Bitmaps & Zero-Allocation Hot Paths**: Enabled `allowHardware(true)` on `TrovePickCard` and `RecommendationsFlickComponents` (restricting software decoding to `128×128` color-extraction requests in `RecommendationsFlickComponents` and `AccountScreen`), removed temporary collection/date allocations in `Movie.calculateNextEpisode()`, reused a shared `Json` instance in `TraktShowSyncDelegate`, and skipped enqueuing `TraktStartupSync` / `SimklStartupSync` in `FlickTroveApplication` when those accounts are not connected.
- **Compose List Stability & Release Shrinking**: Added unique composite keys across dynamic Lazy lists (`AvatarSelectionModal`, `MyFoldersCard`, `CinemaCreditsModal`, `CommentAttachedMediaRow`, `UnmatchedItemsModal`) and enabled `isShrinkResources = true` in release builds.
- **Followed-People Room Cache & Sync**: Added Room v34 storage for followed people and their dated upcoming credits, with owner-scoped Firestore delta sync and a network-constrained 24-hour TMDB refresh. Cached releases remain available offline; mute settings suppress alerts without removing schedule entries.

---

## 🐛 Bug Fixes

- **Fixed**: Thin limbs, glowing hands, and mist-crossed spire tips fragmenting or detaching from their foreground subject layer under 3D depth parallax in `SpatialDepthSegmenter`.
- **Fixed**: Leaked Firestore `/users/{uid}` snapshot listeners accumulating across repeated visits to Account and Profile modals.
- **Fixed**: Editing a TV episode's watch date from the global History screen (`HistoryScreen` / `HistoryViewModel.updateWatchDate`) not updating `episodeDates`, causing the displayed date to remain unchanged after confirming in the date picker, and prevented `UNIQUE(movieId, mediaType, watchedAt)` collisions when updating episode/session dates.
- **Fixed**: Switching between Movies and TV Series in the Home Feed (`HomeFeedScreen` / `HomeViewModel`) resetting the vertical scroll position to the top by separating `movieFeedListState` and `tvFeedListState`.
- **Fixed**: The followed-people summary card had no destination; it now opens the upcoming film and series schedule instead of a people directory.
- **Fixed**: Long localized release-screen titles colliding with the list/calendar switcher; titles now remain centered, single-line, and ellipsized.

---

## 🌐 Localization & i18n

- **New Editorial Collection Translations (29 Languages)**: Localized titles and descriptions (`editorial_the_boys_*`, `editorial_westeros_*`, `editorial_jurassic_*`) across all 29 `values*` locales with full `audit_strings.py` parity.
- **Dedicated Drop / Resume Action Labels (29 Languages)**: Added dedicated `action_drop` (*"Drop"* / *"Abbandona"*) and `action_resume_drop` (*"Resume"* / *"Riprendi"*) string resources across all 29 `values*` locales and updated `DetailSideActionButton` (`SideAction.DROP`) to use them instead of reusing the plural Home filter string `R.string.home_dropped` (*"Abbandonate"*).
- **Followed-People Release Labels (29 Languages)**: Added localized follow, notification, and upcoming-release labels across all 29 `values*` locales.

---

<details>
<summary><b>In-App Notes</b></summary>

<!-- APP_NOTES_START -->

### ✨ What's New
- **3 New Editorial Collections**: Explore *The Boys Universe* (with season-by-season *Gen V* order), *Westeros* (*House of the Dragon* to *Game of Thrones*), and *Jurassic Universe* (including *Camp Cretaceous* and *Chaos Theory*).
- **Follow People**: Follow actors and directors with a clear animated bell, then browse their upcoming films and series in a list or calendar.

### 🎨 Better Look & Feel
- **Sharper 3D Poster Depth**: Improved subject cutouts on spotlight cards and detail headers so thin hands, edges, and spires stay cleanly connected during motion.
- **New Parallax Setting & Polished Cards**: Added a toggle in Settings to control 3D subject parallax and refined the look of Settings and Guest profile cards.
- **Cleaner Icons & Smoother Animations**: Updated icon badges across Settings, Stats, Folders, and Details with smoother curved corners and fade-edged Search genre suggestions.

### ⚡ Fixes & Speed
- **Faster & Clearer**: Reduced background network checks and memory use, and clarified the singular *Drop* / *Resume* actions.
- **TV Episode Watch Date Editing**: Fixed editing a TV episode's watch date from the global History screen so the selected date saves and updates immediately.
- **Steadier Screens**: Switching Home feed media keeps your place, and long release-screen titles no longer collide with the view controls.

<!-- APP_NOTES_END -->

</details>

---

## 💬 Community & Discussion

- 💬 **Reddit**: Join the community at [r/FlickTrove](https://www.reddit.com/r/FlickTrove/) to discuss features, report bugs, and talk cinema!

---

## 💖 Support the Project

FlickTrove is completely free and ad-free. If the app is helping you organize your movies and TV shows, consider supporting its ongoing development:

- ☕ **Ko-fi**: [ko-fi.com/alle0](https://ko-fi.com/alle0)
- 💳 **PayPal**: [paypal.me/AlessandroBasile0](https://paypal.me/AlessandroBasile0)
