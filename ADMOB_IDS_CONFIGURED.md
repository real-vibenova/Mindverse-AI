# MindVerseAI — AdMob IDs configured

## IDs entered
- AdMob App ID: `ca-app-pub-8875903656875177~5136457660`
- Banner: `ca-app-pub-8875903656875177/8037953175`
- Interstitial: `ca-app-pub-8875903656875177/3328551977`
- Rewarded: `ca-app-pub-8875903656875177/7932819428`
- Native: `ca-app-pub-8875903656875177/7421683537`
- App Open: `ca-app-pub-8875903656875177/5683252574`

## Implementation status
- Banner, Interstitial and Rewarded: existing project code is configured with the supplied IDs.
- Native and App Open: IDs are stored in `AdsConfig.kt`, but the original project does not yet implement/display these formats. They are not active until rendering and lifecycle integration are implemented and tested.
- The App ID is set in both `AdsConfig.kt` and `AndroidManifest.xml`.

## Important
- The value ending in `~5136457660` is the AdMob App ID, not an ad-unit ID.
- The Interstitial unit ID is the value ending in `/3328551977`.
- Use Google's official test ad units/test devices during development. Do not click your own live ads.
- Verify the app package name (`ai.mindverse.app`) matches the app registered in AdMob.
- A release AAB/APK has not been built or signed by this ZIP preparation.
- For a developer under 18, an eligible parent/guardian must handle AdMob account ownership, payments and Play Console obligations.
