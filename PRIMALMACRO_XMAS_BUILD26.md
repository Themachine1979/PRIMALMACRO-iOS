# PRIMAL MACRO — Christmas App Icon, direct App Store build 26

Release branch: `release/primalmacro-v1.1.1-xmas-build26-20261214` (based on the production-tested v1.1 build-25 release source).

## Important: required before running Codemagic

Upload the *approved Christmas icon* as a single PNG named `PRIMALMACRO_Christmas_AppIcon_1024.png` to the repository ROOT **on this branch**, not to `main` and not to an iOS assets folder. The image is 1024x1024 RGB without transparency; it was prepared from the user-approved Christmas gorilla artwork.

The `primalmacro-ios-upload-appstore` workflow copies that PNG over `PRIMALMACRO/Resources/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png` immediately before archiving the app. It intentionally **fails** if the image is absent, incorrectly sized or transparent; a plain icon must never accidentally be released.

## Codemagic (NO TestFlight stage)

- **Branch:** `release/primalmacro-v1.1.1-xmas-build26-20261214`
- **Workflow:** `primalmacro-ios-upload-appstore`
- **buildNumber:** `26`
- **approveUpload:** checked / true
- **Version:** `1.1.1`, set in this workflow.
- Keep the existing `primalmacro_scanner` group and signing integration unchanged.

The workflow signs an App Store-eligible IPA, uploads it to App Store Connect, and sets `submit_to_testflight: false` and `submit_to_app_store: false`. It does not automatically assign a TestFlight group or submit for public review.

## App Store Connect

1. Create an editable **iOS app version 1.1.1** under Distribution (current live version is 1.1, build 25).
2. Upload build **1.1.1 (26)** using the manual Codemagic workflow. Confirm `Complete` in Build Uploads.
3. Under Distribution > iOS App 1.1.1, select build 26, review all existing metadata, subscriptions, legal/privacy URLs, production scanner functionality and app availability.
4. Suggested What's New: `A festive Christmas look for our app icon. All your PRIMAL MACRO tracking and AI food-scanning features remain the same.`
5. Submit this new version for App Review, then manually release once approved. Apple review is required for icon changes.
6. After Christmas, restore the ordinary icon in a **new version and build**; the earlier branch retains the nonseasonal icon.

## Scope

Intended change: app icon only, plus app marketing version/build number. No nutrition calculations, scanner entitlement rules, subscriptions, backend, or account code is changed. Do **not** treat this seasonal icon update as a proven fix for the separate App Store search-indexing support case.
