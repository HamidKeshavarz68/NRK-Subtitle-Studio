# Changelog

All notable changes to this project will be documented in this file. The format
is loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Removed

- The Samsung TV (Tizen) app (`src/tv/`) and the Android app (`android/`),
  with their `*:tv` npm scripts, build/preview scripts and CI step. They now
  live in a separate private repository; this repository contains only the
  Chrome extension.

## [0.7.2] - 2026-10-04

### Added

- **Auto pause** in the Chrome extension, the Samsung TV app and the Android
  app: playback stops at the end of every subtitle line so there is time to
  read it. Choose **After each line** (continue with play / OK / a tap) or
  **resume after 2, 3 or 5 seconds**, in Settings (and in the TV and Android
  options strip). Jumping back to a line (click / tap a line, ▲, Repeat line)
  replays it and pauses after it again. The line-end detection is shared
  (`src/shared/subtitles/autopause.ts`, with a Kotlin port on Android) and
  polls the play head every 50 ms, so it stops just before the next line
  starts.

### Changed

- Android: the player's ⚙ options are now a larger, vertical **Options panel**
  (one row per setting, tap outside to close) instead of a narrow strip that
  scrolled sideways.

### Fixed

- Android: the full-screen button misbehaved on tablets, because Android
  letterboxes or ignores orientation requests on large screens. Full screen now
  only turns phones sideways; on tablets it fills the screen the way the tablet
  is held.
- Samsung TV: AVPlay's play position is read directly while playing (it was
  only updated a few times a second), so line-based features react on time.

## [0.7.1] - 2026-10-04

### Added

- **Android app** (`android/`): a Kotlin / Jetpack Compose / Media3 app for
  phones and tablets that mirrors the TV app: NRK-style front page,
  favourites, live TV, search, series and details pages, watch progress, the
  rolling translated subtitle panel or bottom captions, the ⚙ options strip,
  DeepL / Google translation, right-to-left languages and playback speed
  0.65×–1.4× via ExoPlayer's pitch-preserving time-stretching. Tap the picture
  to pause / play; the full-screen button turns the picture sideways and fills
  the screen.

- **Watch progress in the Samsung TV app.** Films and episodes show a blue
  progress bar when partly watched and a "✓ Watched" badge when finished
  (95 % watched, or less than a minute left of a longer programme). The details
  page shows "23 min left" / "Watched", offers Continue or Watch again, and has
  Mark as watched / not watched. Existing resume positions are migrated.
- **Subtitle background opacity** (TV and Android), in Settings and in the
  player's options strip: 0 %, 15 %, 30 %, 45 %, 60 %, 75 % (default), 80 %,
  85 %, 90 % or 100 % for the box behind captions drawn over the picture. At 30 % or less
  the text gets an outline so it stays readable.

### Added

- **Playback speed in the Samsung TV app** (0.65×, 0.7×, 0.75×, 0.8×, 0.85×,
  0.9×, 0.95×, 1×, 1.05×, 1.1×, 1.2×, 1.3×, 1.4×) with sound. Samsung TVs mute their own audio at any rate but 1×, so the
  picture plays in a muted `<video>` while the app decodes NRK's DASH audio
  track itself, time-stretches it with WSOLA (voices keep their pitch) and keeps
  it in sync with the video clock through Web Audio. At 1× the player goes
  back to AVPlay. Set it with **Speed** in the options strip or under
  **Settings → Playback speed**; the player bar shows the speed when it isn't 1×.
  If a programme's audio track can't be used, the player says so and stays at 1×.

### Changed

- TV player: the options strip now opens from a **⚙ icon** next to play/pause
  instead of by holding OK, which could open it by accident on pause. While
  paused, ◀ ▶ move between ⚙ and ▶; while playing they still seek.
- DeepL is now used for Persian, Urdu, Hindi, Azerbaijani, Tagalog,
  Vietnamese, Thai, Hebrew and Kurdish (Sorani and Kurmanji); these used to
  fall back to Google Translate with "language not supported by DeepL".

## [0.7.0] - 2026-10-03

### Added

- **DeepL in the Samsung TV app.** Settings has a new **DeepL API key** field
  and a **Test DeepL key** button that checks the key and shows quota usage.
  With a working key, subtitles are translated with DeepL. With no key, a
  rejected key, a used-up quota, an unsupported target language or any other
  DeepL error, the app falls back to Google Translate and shows a short notice.
  The subtitle panel header shows which translator is in use.
- **Favourites in the Samsung TV app.** A new **★ Favourites** item in the left
  menu lists saved series and films, newest first, each with a **✕ Remove**
  button. Series pages, films and episodes have a **☆ Add to favourites**
  button. Favouriting an episode saves its series, not the single episode.
  Favourites are stored on the TV (`nss.tv.favorites` in localStorage).
- **TV details page.** Films and episodes now open a short details page before
  playback (title, duration, age rating and description), with **▶ Watch**,
  the favourite button and, for episodes, **☰ All episodes**. The front-page
  hero's **Watch** button still starts playback directly.
- **TV options strip.** Holding OK in the player opens a slim one-line strip
  along the bottom edge with Subtitles, Layout, Text size, Repeat line and
  Start over. ◀ ▶ choose, ▲ ▼ or OK change, Back closes. Playback doesn't stop,
  and the strip closes by itself after 8 seconds.
- **TV Guide.** A new **? Guide** item in the left menu with tips and tricks
  for navigation, favourites, playback, subtitles and translation.
- **Right-to-left subtitles on the TV.** Persian, Arabic, Urdu, Sorani and
  Hebrew translations are laid out right to left.
- TV subtitle sizes now go up to 84 px (24–84 px). With large text, the side
  panel slides so the current line stays in view.
- TV Settings explains the Proxy server field.

### Changed

- TV player: OK toggles play/pause without opening any window; hold OK for
  the options. The colour keys are no longer needed; where they work they
  remain shortcuts.

- DeepL request helpers moved to `src/shared/translation/deepl.ts` and are
  shared by the extension's service worker and the TV app.
- `npm run serve:tv`'s proxy also forwards DeepL API requests, including POST
  and the `Authorization` header, which it forwards to DeepL only.
- TV player: the playback bar is now a thin strip at the very bottom of the
  screen, and the colour-key hints under it are gone.
- TV front page redesigned to look like the NRK TV app:
  - A full-width hero carousel with show logos, taglines, a **Watch** button
    and dots. It rotates by itself or with Left/Right.
  - Rows snap to the top as you move through them.
  - Promo banners.
  - Portrait rows, plus a ranked "Mest sett" row with large numbers.
  - Episode cards show the duration and a short description.
  - Row titles no longer include NRK's "Logg deg på…" login prompts.
- `src/tv/screens/frontpage.ts` holds the new front page.

### Fixed

- TV Settings: the result of **Test connection** and the text below it can now be scrolled into view.

## [0.6.0] - 2026-10-03

### Added

- **Samsung TV app (Tizen).** A standalone `.wgt` app for Samsung Smart TVs
  (2018+) under `src/tv/`: browse, search and play NRK TV with the remote, and
  follow the subtitles in a rolling side panel or bottom caption, in Norwegian,
  translated or bilingual. Color keys switch display mode, layout and text
  size; ▲/▼ step between subtitle lines. Playback uses Samsung AVPlay with an
  HTML5 video fallback. New scripts: `build:tv`, `watch:tv`, `serve:tv`,
  `package:tv` and `install:tv`.

### Changed

- The WebVTT parser moved to `src/shared/subtitles/vtt.ts` and is shared by the
  extension and the TV app.

## [0.5.2] - 2026-08-25

### Changed

- Reorganized the content script into explicit core, platform, subtitle,
  translation, and UI domains with typed extension messaging boundaries.
- Made the settings popover scale automatically with viewport size and display
  density, including compact mobile layout and bounded scrolling.
- Separated overlay window interactions and settings-popover lifecycle from the
  overlay coordinator to keep UI responsibilities focused.

## [0.5.0] - 2026-08-09

### Added

- **New "Single line (NRK)" subtitle view.** A **Subtitle view** setting lets you
  switch between the extension's rolling list and a single-line subtitle. In
  single-line mode the extension window is hidden and NRK's own native caption is
  used: with **Display mode** set to *Original* it is shown untouched, while
  *Translated* / *Bilingual* replace NRK's on-video caption with a translated one
  in the same spot so it looks native. NRK's own caption text is only hidden via
  CSS, never edited, so seeking never freezes it. In *Bilingual* the original and
  translation are shown as two equally-weighted lines on distinctly tinted boxes;
  the translation line reserves its space and is revealed in place — combined with
  pre-translating upcoming cues — so the text never flashes or jumps. The injected
  caption matches NRK's own font size (and honours the **Text size** control), and
  automatically lifts above the player controls while they are visible. The
  player-bar button and settings menu stay available so you can switch back at any
  time.

### Changed

- **Moved the Settings menu into the video player's control bar.** The overlay's
  header **Settings** button has been replaced by a button injected into the
  NRK player's control bar (bottom-right, to the left of the caption and
  fullscreen buttons). It shows the extension's own icon and opens the settings
  menu as a popover anchored to it.
- **Moved the `no → en` status indicator into the player control bar,** sitting
  directly to the left of the extension's button.
- **Simplified the overlay window.** The title bar is now a slim header showing
  just the extension icon and name, which doubles as the drag handle so it is
  obvious the window can be moved. The old **Hide** / collapse control was
  removed.

## [0.4.1] - 2026-07-24

### Changed

- **Consolidated the toolbar into a single Settings menu.** The separate
  **Translation** menu and **Download subtitle** button have been merged into the
  **Settings** menu, which now groups every control in one place: menu language,
  text size, playback speed, translation display mode, target language, the
  download subtitle button, translator, and DeepL API key.

## [0.4.0] - 2026-07-24

### Added

- **Choose your translation engine (Google or DeepL).** A new **Translator**
  option in the Settings menu lets you pick between the free Google Translate
  endpoint (default, unchanged behavior) and **DeepL**. Selecting DeepL reveals a
  field to paste your DeepL API key (free `:fx` and Pro keys both work — the
  correct endpoint is chosen automatically). If the key is missing, wrong, out of
  quota, or the target language isn't supported by DeepL, translation
  transparently falls back to free Google Translate and shows a 7-second warning
  bar directly under the extension's toolbar. The provider and key are persisted locally; everything runs through
  the existing service-worker proxy so it works on mobile and ARM devices
  (e.g. Raspberry Pi) too.

### Changed

- **The panel now opens on the top-left by default** (previously top-right). It
  remains fully draggable and resizable, and its size is still persisted.

### Fixed

- **NRK's own subtitle briefly flashed at the bottom of the video.** The player
  (Shaka) paints its caption as a DOM node, which was only hidden reactively
  after each render matched the cue text, leaving a one-frame flash as each new
  caption appeared. The overlay now hides Shaka's caption container
  (`.shaka-text-container`) up-front with CSS while it is expanded, so the native
  subtitle no longer blinks. This only affects `visibility`/`opacity` (never
  `track.mode`), so the player keeps streaming cues, and it is fully restored
  when the panel is collapsed.

## [0.3.0] - 2026-07-18

### Fixed

- **Moving and resizing the overlay did not work on Android extension browsers.**
  Both interactions listened only for mouse events (`mousedown`/`mousemove`/
  `mouseup`), which touchscreens never fire, so the panel could not be dragged or
  resized by touch. They now use Pointer Events with pointer capture, so mouse,
  touch and pen all work. The drag header and resize edges also set
  `touch-action: none` (so the page does not scroll while you drag), and the
  resize handles grow to finger-sized hit targets on touch devices.
- **Disabling subtitles in the NRK player froze the overlay instead of showing
  the tip.** When subtitles are turned off the player disables the track and its
  cues go null; the overlay kept displaying the last-loaded cues (which no longer
  advanced) and never reset. It now detects when no subtitle track is enabled,
  clears the stale cues, and shows the "enable subtitles" tip again.
- **Text size A- / A+ buttons did nothing on Android extension browsers.**
  Without `touch-action: manipulation`, the browser held each tap to watch for a
  double-tap-to-zoom, so rapid repeated taps on the steppers were swallowed. The
  overlay's buttons and selects now opt out of that delay, so taps register
  immediately.
- **Translation menu was unusable on a fresh install.** At the default settings
  (Display mode "Original", no target language), the panel hid both of its
  controls at once, so opening it showed only the "Display mode" label with
  nothing to interact with and no way to enable translation. This was most
  visible on Android extension browsers, where storage starts empty so every
  user hit the default state. The Display mode selector now stays visible at all
  times, so translation can always be enabled.

### Changed

- **Translation controls moved into a dedicated menu.** A new Translation menu
  button in the overlay header opens a panel that groups the Translate to
  language picker and the Display mode selector, mirroring the Settings menu.
  This declutters the header and keeps all translation options in one place.
- **New users now start on the original subtitles.** The default display mode is
  now "Original" instead of bilingual, so translation only happens once the user
  explicitly chooses a translated or bilingual mode.
- Switching Display mode to Translated or Bilingual without a target language
  chosen now auto-selects a sensible default (the menu language when it differs
  from the subtitle's source language, otherwise English), so translation takes
  effect immediately instead of silently staying off.
- The "enable subtitles in the NRK player" footer tip now only shows while no
  subtitles have been captured yet. Once subtitles are available it is hidden,
  since the advice no longer applies.
- Removed the separate "Enable translation" toggle. Translation is now driven
  entirely by the Display mode and target language, so there is no redundant
  master switch to keep in sync.

## [0.2.0]

### Added

- **Download subtitles** as a `.srt` (SubRip) file via a button in the overlay
  header. The complete subtitle file for the whole programme is fetched from
  NRK's playback manifest, so the export covers the entire video regardless of
  how much has been played. When translation is enabled the whole file is
  translated too, written as translated-only or bilingual output to match the
  selected display mode. The button appears once subtitles are available.
- Link to the [Chrome Web Store listing](https://chromewebstore.google.com/detail/nrk-subtitle-studio/mcnkomopjmjaoamdpjmpokoboheekapf)
  in the README and in the in-overlay Settings dropdown (Rate on Chrome Web
  Store).

## [0.1.1]

### Added

- Side-panel overlay on `tv.nrk.no` showing every subtitle cue of the current
  video, scrolling in sync with playback.
- Active cue highlighted; stays active through silent gaps until the next cue
  starts.
- Click any cue to seek the video to that timestamp.
- **Translation** via Google Translate (public `gtx` endpoint), proxied through
  a background service worker so the page CSP does not block requests.
- **Display modes**: Original / Translated / Bilingual.
- **Coalesced batch translator** — visible-window cues are sent in one request
  per batch instead of one per cue.
- **Per-pair LRU cache** so seeks and re-watches don't re-translate.
- **Playback-speed selector** (0.5×–2×).
- **Font-size buttons** (A− / A+, 10–32 px).
- **Resize from any edge or corner** with persisted size.
- **Drag-to-move** the panel; **Hide / Show** collapses to just the toolbar.
- **Fullscreen-aware**: panel reparents into the fullscreen element so it stays
  visible during fullscreen playback.
- **DOM-based subtitle hider** that suppresses NRK's on-video subtitle while
  the panel is expanded, restoring it on collapse.
- Mounts only on actual video pages (URLs containing `/episode/`, `/program/`,
  `/direkte/`, `/film/`, `/se/`).
