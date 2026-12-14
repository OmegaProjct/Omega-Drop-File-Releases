# Changelog

## [0.1.1] - 2026-12-14

#### Fixed
- **Clean Desktop Sign-in**: Removed the unnecessary server URL field from the desktop sign-in screen so it connects automatically.
- **Native Desktop Networking**: Moved sign-in, history loading, and transfer revocation into the native Rust HTTP client, resolving the `Failed to fetch` WebView error.

## [0.1.0] - 2026-12-14

#### Added
- **Windows Desktop Widget**: System tray popup and detachable movable floating drop window.
- **Large File & Folder Transfers**: Resumable chunked uploads up to 10 GB preserving nested folder trees.
- **Retention Wheel Picker**: Hours and minutes selector up to 48 hours maximum with quick presets.
- **Folder Explorer & Built-in Previewer**: Browse folders on share links with inline video, audio, image, PDF, and text preview plus streamed ZIP download.
- **Live Tracking & Security**: View vs. download tracking in history, optional link passwords (4–30 chars), download limits, 12 languages, and isolated Admin portal.
