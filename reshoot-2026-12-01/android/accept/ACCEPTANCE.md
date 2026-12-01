# Pare matched-fixture acceptance — 2026-12-01

Dataset: `Pare-real-test/dataset-v2` (CLI baseline: **33 files / 333.5 MB**, **10 dup groups / 13.9 MB / 13 removable**, **3 skipped folders**, **5 cleanup suggestions**).

## Files

| Platform | Result | Evidence |
|---|---|---|
| CLI `pare` | PASS — matches README | `/tmp/pare-cli-dataset-v2.txt` |
| Mac (`mac-qa-fixture-20261129`) | PASS — 33 / 333.5 MB, dups 13.9 MB·13, old 167.8 MB·5, skipped 3 | `mac/files-duplicates.png` |
| iOS (`Pare Test Files`) | PASS — selected 13 / 13.9 MB; suggestions = BigVideoExport, OldInstaller, Backup-2025, OldSetup, session.tmp | `ios/files-duplicates.png`, `ios/files-suggestions.png` |
| Android (`/sdcard/Download/pare-dataset-v2`) | PASS (near-match) — **33 files / 318.0 MB**, dups **14 / 15.3 MB**, suggestions **5 / 160.0 MB**, skipped **3**; Review blocked: recoverable Trash not verified on SAF provider | `android/files-dashboard.png`, `android/files-duplicates.png`, `android/files-review-readonly.png` |

## Photos

| Platform | Result | Notes |
|---|---|---|
| iOS Simulator | Scanned (`-scanPhotos -e2eReport`) | Library ≠ pure dataset-v2; OCR dash: dups 12.5 MB·9, similar 0, screenshots 12.4 MB·13, large videos 161.7 MB·2 |
| Android | PASS (seeded MediaStore) | Home: Dec 2026 **16 / 237 MB**, Oct **2 / 1.5 MB**. Dec scan: dups **28 / 44.1 MB**, similar **0**, screenshots **3 / 174 KB**, large videos **2 / 215 MB**, review **30 / 259.1 MB** | `android/photos-home.png`, `android/photos-december.png` |
| Mac | Incomplete | Real library read-only; e2e report not captured this pass |

## Android stability (retry 2026-12-01 evening)

- Emulator kept warm; **no System UI ANR** during this grant/scan pass.
- DocumentsUI required entering `pare-dataset-v2` (Download itself shows “Can't use this folder”), then **USE THIS FOLDER** → **ALLOW**.
- Files Trash restore **not exercised** — UI states Trash not verified on this provider (read-only).
