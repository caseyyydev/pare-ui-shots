# Pare — cross-platform screen experience (2026-12-01)

Visual walkthrough of **iOS / macOS / Android**. iOS is the UX reference.

Same skeleton: **Photos · Files · Settings** (bottom tabs on phones, sidebar on Mac).

## iOS

### Permission gate
![iOS permission](ios-00-permission.jpg)

### Photos home
![iOS photos home](ios-01-photos-home.jpg)

### Review all
![iOS review all](ios-02-review-all.jpg)

## macOS

### Photos — access denied
![Mac photos denied](mac-01-photos-denied.jpg)

### Files
![Mac files](mac-02-files.jpg)

### Settings
![Mac settings](mac-03-settings.jpg)

## Android (emulator evidence 2026-11-30)

### Photos home
![Android home](android-01-home.jpg)

### Month scope
![Android month](android-02-month.jpg)

### Scan dashboard
![Android dashboard](android-03-scan-dashboard.jpg)

### Similar shots
![Android similar](android-04-similar.jpg)

## Same vs different

| Flow | Same | Native / open |
| --- | --- | --- |
| Tabs + home order | Yes | Mac sidebar |
| Photo categories | Yes | Detection algorithms differ |
| Exact-dup preselect | Yes (#36) | Android byte-identical (#31) |
| Delete recovery | Confirm first | Recently Deleted vs in-app Restore |
| Files → review → trash | Yes | Android `.Pare Trash` walkthrough still open |
| Appearance | Yes | Analytics/Export N/A on Android (#35) |

## Still open

1. Android Files Trash device walkthrough
2. Matched-fixture three-platform regression
3. Apple screenshot-year end-to-end with subtype fixtures
