# MindVerseAI — AdMob Release Preparation

## Audit of supplied source ZIP

- Android application ID / namespace: `ai.mindverse.app`
- Version in supplied project: `versionCode 2`, `versionName 1.0.1`
- Compile / target SDK in supplied project: 34 / 34
- Google Mobile Ads SDK dependency: `play-services-ads:23.5.0`
- Google UMP consent SDK dependency: `user-messaging-platform:3.0.0`
- AdMob App ID currently present in both `AndroidManifest.xml` and `ads/AdsConfig.kt`: `ca-app-pub-8875903656875177~3090350032`
- Implemented formats found in source: adaptive Banner, Interstitial, Rewarded.
- Not implemented in supplied source: Native Ads and App Open Ads.
- Live ad-unit IDs in `AdsConfig.kt`: blank. The app therefore falls back to Google test ad-unit IDs. Test ads do not generate earnings.

## Required before production

1. Verify that the App ID above belongs to the publisher's AdMob account and the exact Android package `ai.mindverse.app`. Do not assume it is correct merely because it is present in the project.
2. Create separate Banner, Interstitial and Rewarded ad units in AdMob and enter their `/...` unit IDs in `app/src/main/java/ai/mindverse/app/ads/AdsConfig.kt`. Keep the `~...` App ID in the manifest.
3. Do not use live ads for development or click your own ads. Use test ad units / registered test devices until release validation is complete.
4. Native and App Open formats need additional implementation and testing; they are not included in this supplied source. Do not claim all five formats are integrated yet.
5. Review the consent flow and applicable privacy, data-safety, age/audience, and advertising declarations in Play Console and AdMob.
6. Configure a release signing key securely. Never put keystore passwords or the keystore itself in a shared ZIP or source-control repository.
7. Build and test a signed Android App Bundle (`.aab`) from Android Studio / a configured Android SDK environment. The supplied project README's `assembleRelease` command creates an APK, not an AAB. For Play upload use `./gradlew :app:bundleRelease`.
8. Test on physical devices, including consent states, no-fill/offline cases, app resume, rewarded completion, and ad placement / accidental-click risks.

## Build commands (from the `MindVerseAI` project root)

```bash
./gradlew :app:testDebugUnitTest
./gradlew :app:assembleDebug
./gradlew :app:assembleRelease
./gradlew :app:bundleRelease
```

Expected outputs (after a successful local Android build):

- Debug APK: `app/build/outputs/apk/debug/app-debug.apk`
- Release APK: `app/build/outputs/apk/release/app-release-unsigned.apk` (unless signing is configured)
- Release AAB: `app/build/outputs/bundle/release/app-release.aab`

## Important limitation of this preparation

This package is a source-project preparation and audit, not a compiled or signed release. A build environment with Android SDK/build tools and a publisher-controlled signing key is required to generate the AAB/APK. Live AdMob unit IDs must be supplied by the account owner; they cannot be inferred from an APK or invented.
