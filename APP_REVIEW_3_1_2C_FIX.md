# PRIMALMACRO — App Review 3.1.2(c) compliance fix

**Status:** Code change prepared on a separate branch. Not merged, built, uploaded or submitted to Apple. Existing reviewed build remains unchanged.

## Reviewer-reported defects (1 December 2026)

1. No functional Privacy Policy link inside the app.
2. No Terms of Use (EULA) link in App Store metadata.

## Source changes

- `PRIMALMACRO/MembershipView.swift`: Show **Privacy Policy** and **Terms of Use (EULA)** side-by-side on the subscription landing/paywall screen, visible **before sign-in and before purchase**.
- `PRIMALMACRO/PlanView.swift`: Add both links in the signed-in Plan/settings screen.
- Uses Apple's standard EULA URL: https://www.apple.com/legal/internet-services/itunes/dev/stdeula/
- Privacy URL from prior PRIMALMACRO Cloudflare Pages site deployment: https://primalmacro.pages.dev/privacy/

**Verification blocker:** The current environment could not independently fetch the Cloudflare Pages Privacy Policy URL. Open the exact URL on an iPhone and confirm it loads an up-to-date, public policy about actual account, AI image processing and subscription practices. If the URL does not work, correct it in the app source before building. Do not send a broken link to Apple.

## App Store Connect updates (manual owner action)

For the English (U.K.) App Description, append both lines (and update every other locale if present):

```text
Privacy Policy: https://primalmacro.pages.dev/privacy/
Terms of Use (EULA): https://www.apple.com/legal/internet-services/itunes/dev/stdeula/
```

Set/verify **App Privacy > Privacy Policy URL** as https://primalmacro.pages.dev/privacy/ (follow App Store Connect's current UI). If using Apple's standard EULA, include it in the App Description as above, not a custom-EULA field.

## Before resubmission

- Confirm both links work on a real iPhone **from the subscription screen without a paid account** and from Plan for subscribed accounts.
- Confirm terms are accurate and visible: product title, monthly/yearly billing period, current localized StoreKit price and introductory trial eligibility; show prices from the App Store, not hard-coded values.
- Confirm Privacy Policy URL resolves publicly without sign-in (check cellular and Wi-Fi). Verify policy covers the actual production data flows.
- Attach both subscription products to the new App Store review submission if App Store Connect requires it; separately address any subscription submission issue from the portion of Apple's message not provided.
- Record a short iPhone screen capture opening both links, then reply to Apple's review message and note the locations in App Review Notes.
- Choose a **new unused build number**; do not reuse build 19. Verify that the branch and Codemagic workflow match the exact version Apple expects, with proper code signing.
- Do not automatically merge, build, upload or submit from this branch. Sign-off and device testing required. This is not evidence that Apple has approved the fix.
