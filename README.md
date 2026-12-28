<div align="center">

<img src="docs/assets/Icon.svg" alt="FlickTrove Logo - Android Cinema & TV Tracker" width="100" height="100" />

<img src="https://capsule-render.vercel.app/api?type=venom&color=2DD4BF&height=180&section=header&text=FlickTrove&fontSize=80&fontAlignY=40&fontColor=ffffff" alt="FlickTrove - Free Android Movie and TV Show Tracker" width="100%" />

### *The personal cinema & TV show companion for Android.*

<p align="center">
  <a href="https://alle-0.github.io/FlickTrove/"><img src="https://img.shields.io/badge/Website-Live_Showcase-5FE2CA?style=for-the-badge&logo=googlechrome&logoColor=black" alt="Official Website"></a>
  <a href="https://github.com/Alle-0/FlickTrove/releases/latest"><img src="https://img.shields.io/github/v/release/Alle-0/FlickTrove?label=Download_APK&style=for-the-badge&color=F386F8&logo=android&logoColor=black" alt="Download Latest APK"></a>
  <a href="https://github.com/Alle-0/FlickTrove/releases"><img src="https://img.shields.io/github/downloads/Alle-0/FlickTrove/total?label=Downloads&style=for-the-badge&color=14B8A6&logo=github" alt="Total Downloads"></a>
  <a href="https://www.reddit.com/r/FlickTrove/"><img src="https://img.shields.io/badge/Reddit-r/FlickTrove-FF4500?style=for-the-badge&logo=reddit&logoColor=white" alt="Reddit Community"></a>
</p>

<p align="center">
  <a href="#download--installation">Download</a> •
  <a href="#ui-screenshots">Screenshots</a> •
  <a href="#key-features">Features</a> •
  <a href="#future-roadmap">Roadmap</a> •
  <a href="#architecture--technology">Tech Stack</a> •
  <a href="#support-the-project">Support</a>
</p>

**FlickTrove** is a free, ad-free **movie and TV show tracker for Android**. Track episodes, organize your watchlist and diary, discover films by mood, and sync with **Trakt & SIMKL** — powered by **TMDB** with 100% offline-first tracking, dynamic poster-driven theming, and a fluid 60/120 FPS glassmorphic interface crafted in **Kotlin** & **Jetpack Compose**.

</div>

---

<h2 id="download--installation"><img src="docs/assets/readme_icons/scaricare.svg" width="24" height="24" alt="" align="absmiddle" /> Download & Installation</h2>

<div align="center">
  <a href="https://github.com/Alle-0/FlickTrove/releases/latest">
    <img src="https://img.shields.io/badge/Download_APK-Latest_Release-F386F8?style=for-the-badge&logo=android&logoColor=black" alt="Download APK" />
  </a>
  <br><br>
  <a href="https://github.com/Alle-0/FlickTrove/releases/latest">
    <img src="https://api.qrserver.com/v1/create-qr-code/?size=120x120&data=https://github.com/Alle-0/FlickTrove/releases/latest&bgcolor=ffffff&color=0d1117&margin=8" width="120" height="120" alt="Scan QR code to download FlickTrove APK" />
  </a>
  <br>
  <sub>Scan from your phone to jump straight to the latest APK release</sub>
</div>

<br>

> [!IMPORTANT]
> Since the app is not currently distributed via the Google Play Store, allow **"Install from unknown sources"** in your Android security settings before installing the APK.
> Want to help bring FlickTrove to the Play Store? Check out the [Google Play Store goal on Ko-fi](https://ko-fi.com/alle0).

---

<h2 id="ui-screenshots"><img src="docs/assets/readme_icons/smartphone_magia.svg" width="24" height="24" alt="" align="absmiddle" /> UI Screenshots</h2>

<div align="center">
  <table>
    <tr>
      <td align="center"><b>Home & Dynamic Glow</b></td>
      <td align="center"><b>Personal Collection</b></td>
      <td align="center"><b>Immersive Details</b></td>
    </tr>
    <tr>
      <td align="center">&nbsp;&nbsp;<img src="docs/assets/readme_screenshots/HomeFeed.webp" width="240" alt="Home Screen"/>&nbsp;&nbsp;</td>
      <td align="center">&nbsp;&nbsp;<img src="docs/assets/readme_screenshots/YourList-Watched.webp" width="240" alt="Personal Collection"/>&nbsp;&nbsp;</td>
      <td align="center">&nbsp;&nbsp;<img src="docs/assets/readme_screenshots/Detail_PercyJackson.webp" width="240" alt="Details Screen"/>&nbsp;&nbsp;</td>
    </tr>
    <tr>
      <td align="center"><br><b>IRIS Cinema Mood Discovery</b></td>
      <td align="center"><br><b>Diegetic Chronological Sagas</b></td>
      <td align="center"><br><b>Diary & Cinephile Challenge</b></td>
    </tr>
    <tr>
      <td align="center">&nbsp;&nbsp;<img src="docs/assets/readme_screenshots/SearchMood_Ex1.webp" width="240" alt="IRIS Cinema Mood Discovery"/>&nbsp;&nbsp;</td>
      <td align="center">&nbsp;&nbsp;<img src="docs/assets/readme_screenshots/Collection_MCU.webp" width="240" alt="Diegetic Chronological Sagas"/>&nbsp;&nbsp;</td>
      <td align="center">&nbsp;&nbsp;<img src="docs/assets/readme_screenshots/CinephileChallenge.webp" width="240" alt="Diary & Cinephile Challenge"/>&nbsp;&nbsp;</td>
    </tr>
  </table>
</div>

<details>
  <summary><b><img src="docs/assets/readme_icons/palette.svg" width="18" height="18" alt="" align="absmiddle" /> More screenshots (Trophy Room, Media Server Scrobbling, Story Cards &amp; more)</b></summary>
  <br>
  <div align="center">
    <table>
      <tr>
        <td align="center"><b>Trophy Room Gamification</b></td>
        <td align="center"><b>TV Series & Filter Pills</b></td>
        <td align="center"><b>Unified Account Hub</b></td>
      </tr>
      <tr>
        <td align="center">&nbsp;&nbsp;<img src="docs/assets/readme_screenshots/TrophyRoom.webp" width="240" alt="Trophy Room"/>&nbsp;&nbsp;</td>
        <td align="center">&nbsp;&nbsp;<img src="docs/assets/readme_screenshots/ToWatch_FilterPillow.webp" width="240" alt="TV Series Watchlist"/>&nbsp;&nbsp;</td>
        <td align="center">&nbsp;&nbsp;<img src="docs/assets/readme_screenshots/AccountScreen.webp" width="240" alt="Account Hub"/>&nbsp;&nbsp;</td>
      </tr>
      <tr>
        <td align="center"><br><b>Media Server Scrobbling</b></td>
        <td align="center"><br><b>Cinematic Story Cards</b></td>
        <td align="center"><br><b>Surprise Me & IRIS</b></td>
      </tr>
      <tr>
        <td align="center">&nbsp;&nbsp;<img src="docs/assets/readme_screenshots/MediaServerScrobbling.webp" width="240" alt="Media Server Scrobbling"/>&nbsp;&nbsp;</td>
        <td align="center">&nbsp;&nbsp;<img src="docs/assets/readme_screenshots/StoryCard.webp" width="240" alt="Cinematic Story Cards"/>&nbsp;&nbsp;</td>
        <td align="center">&nbsp;&nbsp;<img src="docs/assets/readme_screenshots/SurpriseMe.webp" width="240" alt="Surprise Me"/>&nbsp;&nbsp;</td>
      </tr>
    </table>
  </div>
</details>

---

<h2 id="key-features"><img src="docs/assets/readme_icons/sparkle.svg" width="24" height="24" alt="" align="absmiddle" /> Key Features</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>👁️ IRIS Mascot &amp; Cinema Mood Discovery</h3>
      Discover movies across <strong>29 languages</strong> by vibes, emotional atmospheres, plot memories (<em>"existential space solitude"</em>), or similarity — powered by hybrid AI search with cinephile rationales and an offline fallback. Guided by <strong>IRIS</strong>, FlickTrove's living 6-blade optical lens mascot with touch-to-close, gaze tracking, and gyro parallax.
    </td>
    <td width="50%" valign="top">
      <h3>🎭 Diegetic Chronological Sagas</h3>
      Experience <strong>15 editorial sagas</strong> (<strong>MCU</strong> with 85 items, <strong>Star Wars Canon</strong> with 27 items, <strong>Middle-earth</strong>, <strong>MonsterVerse</strong>, <strong>Alien</strong>, <strong>Predator</strong>, <strong>The Conjuring</strong>, <strong>Wizarding World</strong>, <strong>The Boys Universe</strong>, <strong>Westeros</strong>, <strong>Jurassic Universe</strong>, <strong>X-Men</strong>, <strong>Venom</strong>, and more) in true in-universe story order — featuring bespoke Compose vector wordmarks, TV series split by canonical season (<code>[📺 SEASON 1]</code>), and 800+ global aliases.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔮 The Trove's Pick</h3>
      A daily ritual on your Home feed: hold the frosted lens to unseal a personalized recommendation with gravitational bubbles, ring haptics, and a particle burst — tailored to your genres, ratings, and recent viewing habits.
    </td>
    <td width="50%" valign="top">
      <h3>🏛️ Trophy Room Gamification</h3>
      <strong>60 unique achievements</strong> across historical film stock formats (<em>Super 8</em>, <em>16mm</em>, <em>35mm</em>, <em>70mm</em>, <em>The Final Cut</em>) plus 14 secret <em>Lost Reels</em> — with instant offline unlocks, floating banners, and global rarity stats.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⏱️ Watch Diary, Heatmap &amp; Yearly Challenge</h3>
      Track every viewing, rewatch, and TV episode completely offline. Includes a filmstrip timeline, notes, emotional <em>"Vibes"</em>, venue tagging (Cinema, Streaming, Home, Other), half-star ratings, a <strong>52-week activity heatmap</strong>, and a <strong>Yearly Cinephile Challenge</strong> (Movies, Items, or Hours goals).
    </td>
    <td width="50%" valign="top">
      <h3>💬 CommsUni &amp; Episode Threads</h3>
      Write Markdown reviews up to 8,000 chars, tag spoilers, link <code>#Movie</code>/<code>#TV</code> inline poster chips, attach <strong>KLIPY</strong> GIFs, and join the federated <strong>CommsUni</strong> network with dedicated threads per TV episode.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>☁️ Offline-First + Cloud &amp; Media Servers</h3>
      Full library available with zero connectivity. Syncs seamlessly in the background with <strong>Firebase</strong>, <strong>Trakt.tv</strong>, and <strong>SIMKL</strong>, plus live webhook scrobbling from <strong>Jellyfin, Plex &amp; Emby</strong>.
    </td>
    <td width="50%" valign="top">
      <h3>🤝 Public &amp; Collaborative Folders</h3>
      Publish folders to the <strong>Community</strong> (up to 250 titles) with custom covers, mosaics, and 8 title effects — browse <em>My Folders | Following | Community</em>, follow, like, and clone with live creator profiles. Also collaborate privately in real time via <code>FT-XXXXX</code> invite codes (up to 25 members), plus interactive frosted-glass home screen widgets.
    </td>
  </tr>
</table>

<p align="center">
  <b>Migrate in seconds from:</b>&nbsp;
  <code>Letterboxd</code> · <code>IMDb</code> · <code>Trakt.tv</code> · <code>SIMKL</code> · <code>TVTime</code> · <code>Serializd</code> · <code>Cinemaniac</code> · <code>CSV / JSON / YAML</code>
</p>

<details>
  <summary><b><img src="docs/assets/readme_icons/lista_+.svg" width="18" height="18" alt="" align="absmiddle" /> Explore all features (Discovery, TV Tracking, Import, 29 Languages &amp; more)</b></summary>
  <br>

  **Discovery & Curation**
  - 🎠 **Cinematic Discovery & Home Feed**: Auto-scrolling **Hero Spotlight Carousel** showcasing trending titles with official logo overlays.
  - 🎲 **Surprise Me (Text & Voice)**: Free-form prompt composer with voice dictation, a dual-engine pill switcher (`[IRIS · ∞ | AI · 3]`), **TV series support in Mood AI**, and single-pick reveals guided by IRIS.
  - 🥇 **Top 10 FlickTrove & 📈 Box Office Insights**: Daily community Top 10 alongside domestic/international box office weekends and all-time records.
  - 🎭 **Cinematic Sagas & Franchises**: Dedicated chronological timelines for major universes (MCU, Star Wars, Middle-earth, Alien, MonsterVerse, Spider-Man, Venom, X-Men, etc.) with linked universe cards, scoped episodic season badges (`[📺 SEASON 1]`), and completion tracking.
  - 📁 **Custom, Curated & Public Folders**: Bespoke folders with a custom Color Wheel, rich Markdown descriptions, 2–4 tile custom mosaics, 8 pure-Compose title effects, offline *Curated for you* watchlist nights, **Community** publishing/following/cloning (up to 250 items), and *Featured in public folders* carousels on Movie/TV details.
  - 📰 **Film Magazine & Streaming Providers**: Curated editorial news, JustWatch streaming/rent/buy availability via TMDB, and HD in-app YouTube trailers.
  - 🔍 **Cinema Mood Discovery**: Editorial magazine cards, intrinsic quote bars, and gold rating badges across all 29 languages.

  **Tracking, Diary & Sharing**
  - 🎬 **Episodic TV Tracking**: Check off episodes and seasons, track next air dates, monitor up-to-date status, and preserve watched episode history even when dropping or pausing shows.
  - 👥 **Multi-Account Switching**: Keep separate movie and TV libraries for multiple registered accounts on one device (long-press the Account tab for the quick picker). Guest uses one shared library.
  - 🔔 **Follow Actors & Directors**: Follow people from their profiles and browse upcoming films and series in a release timeline or calendar, with optional local release alerts.
  - 📡 **Media Server Live Scrobbling (Jellyfin, Plex, Emby)**: Automated real-time scrobbling via a personal Cloudflare Worker webhook with household user filtering, anti-avalanche protection, and built-in setup guides.
  - 🎟️ **Advance Screenings & Festival Previews**: Long-press the action button on unreleased titles to log festival or press screenings (Cannes, Venice) prior to commercial release.
  - 📸 **Cinematic Story Card Sharing**: High-fidelity shareable cards in 9:16, 1:1, 4:5, and 16:9 with dynamic color extraction and vibe stickers.
  - 📊 **Advanced Statistics & Yearly Wrapped**: Watch time breakdowns, genre distributions, release decade heatmaps, top actors/directors, and interactive Yearly Wrapped stories with shareable PNG cards.
  - 🌍 **Global Anonymous Ratings**: Idempotent anonymous ratings alongside TMDB, IMDb, Rotten Tomatoes, and Metacritic scores.
  - 📅 **Release Reminders**: Local calendar notifications and customizable alert schedules for premieres and new episodes.

  **Localization, Customization & Privacy**
  - 🌍 **29 Languages, Full RTL & Regional Age Ratings**: Native localization across 29 locales (🇮🇹 🇬🇧 🇺🇸 🇩🇪 🇪🇸 🇫🇷 🇧🇷 🇵🇹 🇷🇺 🇮🇳 🇯🇵 🇰🇷 🇨🇳 🇹🇼 🇮🇩 🇹🇷 🇵🇱 🇳🇱 🇨🇿 🇺🇦 🇭🇺 🇷🇴 🇸🇪 🇬🇷 🇻🇳 🇹🇭 🇸🇦 🇩🇰 🇫🇮) with full RTL mirroring and regional certifications (MPAA, Eirin, KMRB, LSF, RTÜK, FSK, CNC, ICAA, ClassInd, CBFC, BBFC, Kijkwijzer, KAVI).
  - 📷 **Scan Movie (On-Device ML Kit OCR)**: Launch the **Quick Settings Tile** (*Scan movie*) or share any poster/screenshot from another app to **Add to FlickTrove** — extracts titles 100% locally via ML Kit Text Recognition and matches them with TMDB.
  - 🛡️ **Hide Episode Spoilers & Archive Mode**: Opt-in blurred unwatched episode stills & synopses with tap-to-reveal iris animations, plus **Unknown watch date** logging (for backlogs without polluting the Diary or Wrapped).
  - 📱 **Tablet & Foldable Adaptive Layouts**: 2-pane landscape Movie/Folder/Collection details, Bento Account screen, persistent List-Detail Settings rail, hinge awareness, and adaptive poster grids.
  - 📅 **Visual Poster Calendar & Annual Postcard**: Monthly `2:3` poster grids in Diary and Reminders, unified 3-tab calendar (*Month | Year | Postcard*), monthly section headers in **Watched**, and shareable Annual Poster Postcard PNG export.
  - 🔄 **Universal Import, Versioned Auto-Backup & Open Exports**: Recognizes exports from **Letterboxd**, **IMDb**, **Trakt.tv**, **SIMKL**, **TVTime**, **Serializd**, **Cinemaniac**, and custom **CSV/JSON/YAML**. Includes configurable SAF **Local Auto-Backup** (`12h` / `Daily` / `Weekly`, `1` / `3` / `5` copies) plus **Full Library CSV** and **Letterboxd CSV** export.
  - 🎨 **Dynamic Theming, Widgets & Seasonal App Icons**: Poster-driven color extraction across the UI, a global **Widget Opacity Slider** (`0%–100%`), plus 8 launcher icon variants (including Halloween, Christmas, and Valentine) with live preview.
  - 🛡️ **Privacy & Safe Environment**: Content reporting and full local backup export/import.

</details>

---

<h2 id="future-roadmap"><img src="docs/assets/readme_icons/calendario.svg" width="24" height="24" alt="" align="absmiddle" /> Future Roadmap</h2>

- [ ] **Match with friends (Cine-Match):** See movies you and your friends have watched, and get recommendations based on your combined tastes.
- [ ] **WeTrakr API Integration:** Bidirectional sync for watchlist, history, ratings, and scrobbling with [WeTrakr](https://wetrakr.com/) alongside Trakt and SIMKL.
- [x] **Public Shareable Folders:** Publish folders to the Community, share deep links, and let anyone browse, follow, like, and clone curated collections. *(Completed in v6.0.0)*
- [ ] **Web & PWA Client:** Access your library, watchlist, ratings, and custom collections from any desktop browser.
- [ ] **Social Integration:** Follow friends and browse their personal libraries, ratings, and trophy rooms.
- [ ] **Calendar Integration:** Sync upcoming premiere dates and TV air dates directly to Google Calendar.

---

<h2 id="architecture--technology"><img src="docs/assets/readme_icons/settings.svg" width="24" height="24" alt="" align="absmiddle" /> Architecture & Technology</h2>

Built with **100% Kotlin**, **Jetpack Compose**, **MVVM + Clean Architecture**, **Room**, **Hilt**, **Haze**, **Voyager**, **WorkManager**, **Firebase**, **Supabase**, **Cloudflare Vectorize**, and **Gemini**.

<details>
<summary><b><img src="docs/assets/readme_icons/2_server.svg" width="18" height="18" alt="" align="absmiddle" /> View full tech stack &amp; architecture deep dive</b></summary>
<br>

| Category | Stack / Library |
| :--- | :--- |
| **Language** | <img src="https://img.shields.io/badge/100%25_Kotlin_2.5.0-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin 2.5.0"> |
| **Architecture** | <img src="https://img.shields.io/badge/MVVM_%2B_Clean_Architecture-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="MVVM & Clean Architecture"> |
| **UI Framework** | <img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Compose"> <img src="https://img.shields.io/badge/Material_3-EADDFF?style=for-the-badge&logo=materialdesign&logoColor=black" alt="Material 3"> |
| **Navigation** | <img src="https://img.shields.io/badge/Voyager_1.1-7B1FA2?style=for-the-badge&logo=compass&logoColor=white" alt="Voyager"> |
| **Blur & Glassmorphism** | <img src="https://img.shields.io/badge/Haze_2.3.0-00B4D8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Haze 2.3.0"> |
| **Networking** | <img src="https://img.shields.io/badge/Retrofit_3-FF6347?style=for-the-badge&logo=square&logoColor=white" alt="Retrofit"> <img src="https://img.shields.io/badge/OkHttp_5.5.1-109D59?style=for-the-badge&logo=square&logoColor=white" alt="OkHttp 5.5.1"> |
| **Local Database** | <img src="https://img.shields.io/badge/Room_DB_2.8.5-3DDC84?style=for-the-badge&logo=sqlite&logoColor=white" alt="Room 2.8.5"> |
| **Dependency Injection** | <img src="https://img.shields.io/badge/Dagger_Hilt_2.61-000000?style=for-the-badge&logo=google&logoColor=white" alt="Hilt 2.61"> |
| **Images & Colors** | <img src="https://img.shields.io/badge/Coil_3.7.0-2A2A2A?style=for-the-badge&logo=android&logoColor=white" alt="Coil 3.7.0"> <img src="https://img.shields.io/badge/AndroidX_Palette-FF7043?style=for-the-badge&logo=android&logoColor=white" alt="Palette"> |
| **On-Device ML** | <img src="https://img.shields.io/badge/Google_ML_Kit-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google ML Kit"> *(Text Recognition OCR, Translation, Subject Segmentation)* |
| **Background Sync** | <img src="https://img.shields.io/badge/WorkManager-34A853?style=for-the-badge&logo=android&logoColor=white" alt="WorkManager"> |
| **Backend & Cloud** | <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase"> <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase"> <img src="https://img.shields.io/badge/Cloudflare_Workers_%26_Vectorize-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare"> <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=google&logoColor=white" alt="Gemini"> <img src="https://img.shields.io/badge/OAuth_2.0-Trakt_%26_SIMKL-232F3E?style=for-the-badge&logo=openid&logoColor=white" alt="OAuth2"> |

```mermaid
flowchart LR
    UI["Compose + Haze UI"] <-->|"StateFlow (UDF)"| VM["ViewModels & UseCases"]
    VM <-->|"Single Source of Truth"| Room[("Room DB")]
    Room <-->|"Delta Sync / Backoff"| WM["WorkManager"]
    WM <-->|"OAuth2 / REST / SDK"| Cloud["Firestore · Trakt · SIMKL"]
    VM -->|"Parallel Coroutines"| API["TMDB · TheTVDB · OMDb"]
```

- **Reactive Data Layer**: Built on Kotlin Coroutines and `StateFlow` for unidirectional data flow (UDF) and lifecycle safety.
- **Triple-Engine Semantic Search**: Cloudflare Vectorize (`bge-m3`), Gemini 3.5 Flash Lite, and the 100% offline Local IR Engine v3.
- **Taste Matrix Engine**: `CalculateMatchScoreUseCase` balancing genre affinity vectors, zero-allocation 64-bit micro-clustering, recency half-life decay, Bayesian TMDB quality smoothing, and bilingual keyword semantics.
- **Offline-First Room SSOT**: Local Room DB acts as the immutable Single Source of Truth for watch states, custom folders, and all 60 achievements.
- **Resilient Cloud Sync**: Background sync with Firestore, Trakt.tv, and SIMKL via WorkManager with exponential backoff, rate-limit safety, and automatic OAuth 2.0 + PKCE token refresh.
- **Glassmorphic Render Hierarchy**: Custom `Haze` state architecture preventing recursive self-blur feedback loops for smooth 60/120 FPS rendering.

</details>

---

<h2 id="support-the-project"><img src="docs/assets/readme_icons/heart.svg" width="24" height="24" alt="" align="absmiddle" /> Support the Project</h2>

FlickTrove is completely free and ad-free. If this app helps you organize your cinema and TV library, consider supporting its development!

> [!TIP]
> **🎯 Google Play Store Goal (€25 / $25)**  
> Any support on [Ko-fi](https://ko-fi.com/alle0) helps cover the one-time $25 Google Play Console registration fee to keep the app available on the store. Appreciated, never expected!

<br>

<div align="center">
  <a href="https://github.com/Alle-0/FlickTrove">
    <img src="https://img.shields.io/github/stars/Alle-0/FlickTrove?style=for-the-badge&color=FFD700&label=Star%20The%20Repo&logo=github&logoColor=black" alt="Star the Repo" />
  </a>
  &nbsp;&nbsp;
  <a href="https://www.paypal.me/AlessandroBasile0" target="_blank">
    <img src="https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate via PayPal" />
  </a>
  &nbsp;&nbsp;
  <a href="https://ko-fi.com/alle0" target="_blank">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" height="28" alt="Support on Ko-fi" />
  </a>
</div>

<br>

<details>
  <summary><b>📈 Star History</b></summary>
  <br>
  <div align="center">
    <a href="https://www.star-history.com/#Alle-0/FlickTrove&Date">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Alle-0/FlickTrove&type=Date&theme=dark" />
        <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Alle-0/FlickTrove&type=Date" />
        <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=Alle-0/FlickTrove&type=Date" width="680" />
      </picture>
    </a>
  </div>
</details>

---

<h2 id="contacts--credits"><img src="docs/assets/readme_icons/people.svg" width="24" height="24" alt="" align="absmiddle" /> License, Contacts &amp; Credits</h2>

**License & Source Availability:** Copyright © 2026 Alessandro Basile. All rights reserved. FlickTrove is closed-source (previously source-available) and maintained in a private repository. Reproduction, copying, modification, or redistribution of the code is prohibited without explicit written permission. See `TERMS_OF_SERVICE.md` for details.

**Developer & Community:**
- 👨‍💻 **Alessandro Basile** — <alessandrobasile909@gmail.com>
- 🔗 **Links:** [GitHub](https://github.com/Alle-0/FlickTrove) · [Website](https://alle-0.github.io/FlickTrove)
- 💬 **Reddit:** [r/FlickTrove](https://www.reddit.com/r/FlickTrove/) — bug reports, feature requests, and discussion

**Credits & APIs:**
- 🎬 [TMDB API](https://www.themoviedb.org/documentation/api) · 📺 [TheTVDB API](https://thetvdb.com/api-information) · 🍿 [OMDb API](https://www.omdbapi.com/)
- 📝 [Trakt API](https://trakt.docs.apiary.io/) · 📡 [SIMKL API](https://api.simkl.org/)
- 🌐 [CommsUni](https://commsuni.tv/) · 👾 [KLIPY API](https://klipy.com/)
- 🍅 [Rotten Tomatoes](https://www.rottentomatoes.com/) · Ⓜ️ [Metacritic](https://www.metacritic.com/)
- 🏆 [Game-Icons.net](https://game-icons.net/) — achievement icons ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/))

> *This product uses the TMDB API but is not endorsed or certified by TMDB.*

<br>

<div align="center">
  <i>Developed with passion for movie and TV show lovers.</i>
</div>
