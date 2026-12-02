# Style loop STY-04: Apple limited-access banner (2026-12-02)

Branch: `loop/style-04-access-banner` from main tip `facdd1c`.
Owns: **iOS + Mac only**. Android emulator left with the logic/SAF task.
Reference: **iOS** visual language. No Pare main/push.

## What shipped

- `PhotoModel.hasLimitedLibraryAccess` tracks PhotoKit `.limited` (plus launch arg `-simulateLimitedLibrary` for Simulator/Mac chrome without TCC edits or Mac Photos mutation).
- `LimitedLibraryBanner` on `MonthsHome` and `ScopeDashboard`.
- **iOS action:** `Manage Access` → `PHPhotoLibrary.presentLimitedLibraryPicker` (PhotosUI); falls back to app Settings URL if no host VC.
- **Mac action:** `Open Settings` → Privacy Photos URL. Copy states the platform constraint: Mac has no limited-library picker API.
- EN + zh-Hant strings.

## Platform constraints (reported, not papered over)

| Surface | Limited status UI | Change-access action |
|---|---|---|
| iOS | Banner + hint | System limited picker (`Manage Access`) |
| macOS | Same banner chrome | System Settings only (no picker) |
| Android | Existing partial / choose-access affordance (unchanged this slice) | SAF / permission flows (logic task) |

## STY-03 (selection hierarchy)

Keep as an **unresolved user-visible parity difference**, not identical and not closed as “done identical”:

- iOS Photos SelectionBar stays `Delete…` → confirmation → Recently Deleted (reference hierarchy + cleanup safety).
- Android Photos stays `Review…` → review sheet → MediaStore trash.
- Later alignment should go through a **shared review contract**, without forcing iOS to drop Delete…/dialog safety or flattening iOS visual hierarchy.

## Evidence (privacy-safe chrome only)

Folder: `docs/notes/ui-shots-style-04-access-banner-2026-12-02/`

| Shot | Notes |
|---|---|
| `ios-en-light-limited-banner-chrome.png` | Simulator + `-simulateLimitedLibrary`; Manage Access |
| `ios-en-dark-limited-banner-chrome.png` | Dark |
| `ios-zh-Hant-light-limited-banner-chrome.png` | 管理存取範圍 |
| `mac-en-light-limited-banner-chrome.png` | Actual Mac app; Open Settings + constraint copy |
| `mac-en-dark-limited-banner-chrome.png` | Dark |

Full-frame captures with month thumbs were discarded; only chrome crops are kept.

## Verification

- `swift build` + `swift test` pass.
- `./build-ios-sim.sh` + `./build-app.sh` pass.
- iOS Simulator UDID `48A31631-…` synthetic library; Mac read-only / no photo mutation (`-simulateLimitedLibrary`).
- Pare: **no main / no push**.
