# Changelog

All notable changes to Glasschat are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.2.1] — 2026-12-01

### Fixed
- **Whole app looked dark/dimmed.** The layout tagger gave the side-panel glass colour to WhatsApp's full-window drawer and pop-up layers too (they are click-through and usually empty). Three of them stacked over the app at 77% tint. Only real side panels (narrower than 60% of the window and clickable) are tagged now.

## [1.2.0] — 2026-12-01

Performance rebuild. Faster, smoother, fewer glitches.

### Fixed
- **Doubled message box.** The compose bar was styled on two nested wrappers, which drew a box inside a box. Exactly one wrapper is styled now.
- **"Hand" cursor everywhere.** The cursor got stuck as a pointer after leaving the top bar (and while the page lagged). The cursor now resets, and hidden Glasschat panels can never catch the mouse.
- **Lag in big chats.** Removed every `:has()` selector and the heavy universal font rule from the WhatsApp style layer. Big containers are now found once and tagged, so WhatsApp no longer re-checks the whole page on every new message.
- **GPU load.** No CSS blur on WhatsApp's own panels (the Windows Acrylic/Mica backdrop already blurs), no blur behind the drop chooser or lock screen, no large per-bubble shadows.
- **Background work.** The window throttles when hidden, timers skip work while hidden, the light/dark check no longer polls, and the title-bar colour is only updated when it changes.
- Send chooser tiles are opaque (text behind no longer shows through); settings tabs wrap instead of being cut off.

### Added
- **Speed** tab in Settings with **Lean WhatsApp** switches: hide Meta AI, hide Updates (Status & Channels), hide Communities, hide "Download the app" promos. Also in `Ctrl+K`.
- GPU rasterization for smoother scrolling of long chat lists.

### Changed
- A calmer top bar: drop mode, focus mode, next theme and always-on-top moved to `Ctrl+K` and Settings.
- Message animations are off by default (existing installs are switched off once on update; turn them back on in Settings › Speed).
- Default blur 18 px and corner radius 14 px.

## [1.1.0] — 2026-11-27

First public release.

### Fixed
- **Sending files as documents works with the 2026 WhatsApp Web layout.** WhatsApp's attach menu now creates its file picker on demand; Glasschat hands files directly to WhatsApp's own Document picker.
- **Glass background.** Removed the opaque layer WhatsApp places behind both panes, so the Acrylic/Mica backdrop shows through.
- **Bubble, header and composer styling** rebuilt on WhatsApp's current `data-testid` hooks and WDS color variables.

### Added
- Bundled, offline variable fonts: Inter (default), Segoe UI, Plus Jakarta Sans, Figtree, Manrope and Outfit. The app UI follows the chosen font.
- **Send files** button and `Ctrl+Shift+D` (always original quality).
- Explorer **Send to › Glasschat** shortcut.
- **Snip & send** screenshots, and an "ask" chooser for pasted images.
- **App lock** with PIN (at start, after idle, on minimize, `Ctrl+L`).
- **Do not disturb** with daily quiet hours, optional mute, hidden notification text.
- **Scheduled messages** and **private notes per chat**.
- **Formatting bar** and `Ctrl+B / I / Shift+X / Shift+K`.
- Violet theme, file chips in the send chooser, pending-files bar when no chat is open.
- `--showcase` mode that renders the real UI over an invented demo chat for screenshots.

## [1.0.0] — 2026-11-26

Private preview (not published): glass shell around WhatsApp Web with Acrylic/Mica/Tabbed backdrop, 8 themes, wallpaper, bubble colors, drag-and-drop send-as-document, command palette, quick replies, privacy blur, focus/wide/compact modes, mini mode, tray + unread badge, global hotkey, auto-save downloads, user CSS/JS extensions.

[1.2.0]: https://github.com/MaxSpecterZero/glasschat/releases/tag/v1.2.0
[1.1.0]: https://github.com/MaxSpecterZero/glasschat/releases/tag/v1.1.0
