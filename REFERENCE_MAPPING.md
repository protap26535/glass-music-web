# Reference Mapping (`REFERENCE_MAPPING.md`)

This document maps every reference project in `c:\Users\Admin\Documents\all liquid glass project` to the exact modules, components, visual tokens, animations, and audio/backend features of the new **Liquid Glass Music Player** application.

---

## 1. Unified Mapping Matrix

| Application Area | Primary Reference(s) | Secondary Reference(s) | Exact Contribution & Implementation |
|---|---|---|---|
| **Two-Layer Visual Architecture** | `vitrine-main` (`liquid-glass.md`) | `liquid_glass_widgets-main` (`GlassSurfaceStyle.solid`) | Strict separation: **Content Layer** uses opaque/elevated surfaces (`#121212` / `#08090a` / `#fbfbfc`) with no glass on list rows; **Functional Layer** uses Liquid Glass on floating tab bar, mini-player, player controls, modals, and popovers. |
| **Design Tokens (Colors, Spacing, Radii, Motion)** | `vitrine-main` (`SGRTokens.m`) + `liquid-glass-main` (`styles.css`, `tokens.ts`) | `liquid_glass_widgets-main` (`glass_defaults.dart`) | `16px` side margin, `8px` grid, `12px`/`16px`/`24px`/`9999px` radii, `44px` glass circle buttons, `SGRMonospacedDigitsFont` (`tabular-nums`) for timestamps, `#1ED760` / `#3291FF` accents, AMOLED True Black mode (`#000000`). |
| **WebGL2 Glass & Optical Refraction Engine** | `liquid-glass-main` (`engine.ts`, `physics.ts`, `refractionMap.ts`) | `liquid_glass_widgets-main` (`liquid_glass_render.frag`), `AndroidLiquidGlass-kmp` | Shared WebGL2 context rendering refracted, bevelled, specular-lit glass lenses with chromatic dispersion and CSS `backdrop-filter: blur(24px) saturate(1.4)` fallback. |
| **Adaptive Luminance & Performance** | `liquid-dom-master` (`ADAPTIVE_TINT.md`, `ADAPTIVE_BLUR_PERF.md`) | `liquid_glass_widgets-main` (`GlassQuality`) | Adaptive tint/contrast over dynamic album art using smoothed luminance sampling; 0-shader resting state and GPU-friendly blur budgets. |
| **Spring & Micro-Interaction Physics** | `liquid-glass-main` (`physics.ts`) + `AndroidLiquidGlass-kmp` (`DampedDragAnimation`) | `vitrine-main` (`SGRTokens.m` `SGRAnimate`) | Analytical damped spring (`PRESS`, `HOVER_X`, `HOVER_Y`), `0.45s` layout spring, `0.26s` bar minimize, `0.32s` press, `prefers-reduced-motion` bypass. |
| **Navigation & Floating Tab Bar** | `vitrine-main` (`TabBar.x`, `TabBarMinimize.x`, `NavbarLayout.m`) | `AndroidLiquidGlass-kmp` (`LiquidBottomTabs.kt`), `liquid-glass-main` (`glass-tabs.tsx`, `glass-lens.tsx`) | Floating capsule bottom/side navigation with sliding `GlassLens` active indicator and scroll-to-minimize behavior when scrolling library/home feeds. |
| **Mini-Player (`NowPlayingBar`)** | `vitrine-main` & `spoti.pw-main` (`NowPlayingBar.x`, `BarTransition.x`) | `liquid-glass-main` (`glass-card.tsx`) | Floating `24px`-radius glass capsule above tab bar with `40×40` artwork, title/artist, play/next controls, thin bottom progress bar, and smooth expand transition to Now Playing. |
| **Full-Screen Now Playing** | `vitrine-main` (`PlayerControls.x`, `PlayerArtwork.x`, `PlayerCoverAccent.x`, `PlayerVisualiser.m`) | `spoti.pw-main` (sliding CD, shaders), `AndroidLiquidGlass-kmp` (`LiquidSlider.kt`) | Large `12px`-radius artwork (+ optional CD disc slide-out), dynamic cover-extracted ambient gradient, 24-band FFT spectrum visualizer (`SGRSpectrum`), bare-glyph transport controls, lifted-lens seek & volume sliders (`LiquidSlider` / `RangeSlider`). |
| **Synchronized Karaoke Lyrics** | `vitrine-main` & `spoti.pw-main` (`SGRKaraokeView.m`, `LyricsPage.x`, `LrcLib.m`) | — | Auto-scrolling lyrics with active line highlight, subtle blur/dimming on surrounding lines, tap-any-line to seek, timing offset adjustment, plain-text fallback, and real LRCLIB API lookup. |
| **Audio Engine & Sound FX** | `vitrine-main` & `spoti.pw-main` (`AudioEffects`, `SpeedPitch.x`, `SGRSpectrum.m`) | — | Web Audio API pipeline: `AnalyserNode` (24-band FFT for `SGRSpectrum`), 5-band `BiquadFilterNode` EQ + Bass Boost, `StereoPannerNode` L/R Balance, Playback Speed (`0.5x–2.0x`), Volume/Mute. |
| **Home, Library, Artist, Album, Playlist** | `vitrine-main` (`HomeSections.x`, `LibraryRows.x`, `AlbumHeader.x`, `AlbumCredits.m`, `ArtistHeader.x`, `PlaylistRows.x`) | `liquid-glass-main` (`glass-dialog.tsx`, `glass-dropdown-menu.tsx`, `glass-toast.tsx`) | Structured Apple Music / Chroma-style sections: Recently Played, Recommended, Popular, Featured Playlists, New Releases, Featured Artists, Recently Added; full CRUD playlists with track reordering; Artist & Album detail views. |
| **Search System** | `liquid-glass-main` (`glass-search.tsx`) + `vitrine-main` (`SearchPage.x`, `SearchField.x`) | — | Glass search field with instant filtering across Songs, Artists, Albums, Playlists, plus live iTunes/LRCLIB search, recent searches, and category chips. |
| **Settings & Accessibility** | `vitrine-main` (`AppearanceSettings.m`, `PlayerSettings.m`, `SGRTokens.m`) | `liquid-glass-main` (`Switch.tsx`), `AndroidLiquidGlass-kmp` (`LiquidToggle.kt`) | Theme (Dark / Light / AMOLED True Black), Accent color picker, Glass Quality, Reduce Transparency, Reduce Motion, High Contrast, Audio EQ & Playback Preferences. |

---

## 2. Contribution Checklist (All 6 References Used)

- [x] **`AndroidLiquidGlass-kmp`**: `LiquidBottomTabs` capsule geometry, `LiquidSlider` lifted thumb scale (`1.5x`), `DampedDragAnimation` spring feel, adaptive luminance concept.
- [x] **`liquid-dom-master`**: `ADAPTIVE_TINT.md` median luminance (`P50`) smoothing for artwork-reactive glass tint; `ADAPTIVE_BLUR_PERF.md` blur budget discipline.
- [x] **`liquid-glass-main`**: `engine.ts` WebGL2 refraction engine, `physics.ts` damped spring solver, `tokens.ts` light/dark palette, `styles.css` typography & easing curves, `GlassTabs`/`GlassLens`, `GlassButton`, `GlassDialog`, `GlassSearch`, `GlassToaster`, `Switch`, `RangeSlider`.
- [x] **`liquid_glass_widgets-main`**: `GlassDefaults` (`lightAngle = 135°`, `refractiveIndex = 1.15`, `chromaticAberration = 0.5`, `150ms/60ms` press lift), `GlassSurfaceStyle.solid` for opaque scrolling cards, `GlassQuality` tiering.
- [x] **`spoti.pw-main`**: Floating mini-player + tab bar morph, animated cover/CD slide-out, moving shader backdrop, word/line karaoke lyrics, audio EQ/bass/balance/speed controls.
- [x] **`vitrine-main`**: Apple Liquid Glass HIG (`liquid-glass.md`), `SGRTokens.m` exact spacing/radii/colors/monospaced digits, `SGRSpectrum` 24-band FFT visualizer, `TabBarMinimize` scroll-to-minimize, `LrcLib` lyrics integration, `AlbumCredits` & `ArtistHeader` layouts.
