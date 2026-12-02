# Style loop STY-05: Matched screenshot-year counts fixture (2026-12-02)

Branch: `loop/style-05-year-counts` from main tip `6646bec`.
Owns: Apple Simulator + coordinated emulator-5554 (released after).
English / light. Synthetic only. No Pare main/push. Do not invent counts.

## Goal

Close the open release blocker: comparable screenshot-year evidence for
iOS `.photoScreenshot` (Trigger Screenshot) vs Android year isolation
(`DATE_TAKEN`, with EXIF fallback when MediaStore leaves it null).

## Code change (Android)

`MediaLibrary` capture order is now **DATE_TAKEN → EXIF DateTimeOriginal/DateTime (screenshot-path only) → DATE_ADDED**.

Why: emulator MediaScanner left `datetaken` NULL for pushed JPEGs, and
`content update` could not write `datetaken` / `date_added`. Without EXIF,
the 2018 Screenshots control collapsed into 2026 via `DATE_ADDED`.

Unit: `CaptureInstantTest` updated for the new preference order.

## Measured counts (not invented)

### iOS Simulator `48A31631-…` (shipping Pare)

| Check | Value |
|---|---|
| Probe `screenshotSubtype` 2026 | **21** |
| Year scan `screenshots_items` | **21** |
| Selected on entry | **0** |
| Probe vs scan | **match** |

Trigger Screenshot used to grow tagged assets (recent window observed during the pass).
Redacted JSON: `docs/notes/sty05-counts/ios-2026-probe-scan.json`.

### Android emulator-5554 (debug Pare + EXIF fallback)

Synthetic fixture: `/Users/caseychu/Pare-real-test/sty05-year-counts-fixture`
(`MANIFEST.json` — 3×2026 Screenshots JPEG+EXIF, 1×2018 Screenshots, 1×2026 Camera).

| Check | Value |
|---|---|
| Year 2026 screenshot candidates | **8** |
| Year 2018 screenshot candidates | **1** |
| Home month 2026-06 items | **3** (2 KB) — matches the three PareSTY05-2026 injects |
| Camera control in screenshot year | excluded (path) |

Redacted JSON: `docs/notes/sty05-counts/android-year-isolation.json`.

**Year-total caveat:** Android 2026 year=8 includes legacy Screenshots-path rows
already on the emulator. Absolute iOS 21 ≠ Android 8 — libraries differ.
What matched for isolation: **2018 control = 1** after EXIF fallback; June 2026
month shows the **3** injects.

## STY-03

Remains an **unresolved intentional difference** (iOS Photos `Delete…` vs Android
`Review…`). No label-only alignment this slice.

## Evidence (privacy-safe chrome)

`docs/notes/ui-shots-style-05-year-counts-2026-12-02/`

| Shot | Notes |
|---|---|
| `ios-en-year-2026-chrome.png` | Year: 2026 · 21 screenshots |
| `android-year-2026-chrome.png` | 候選項目：8 項 |
| `android-year-2018-chrome.png` | 候選項目：1 項 |

Full-frame grids discarded.

## Verification

- Android `./gradlew :app:testDebugUnitTest :app:assembleDebug` — pass
- iOS `./build-ios-sim.sh` + probe/scan JSON — pass (21=21)
- Emulator force-stopped / released after evidence

## Remaining blockers / notes

1. Cross-library absolute year totals still differ (iOS Sim library vs emulator catalog) — do not force a single invented number.
2. macOS Photos synthetic inject still unavailable (read-only); not claimed this slice.
3. STY-03 selection verb difference still open.
