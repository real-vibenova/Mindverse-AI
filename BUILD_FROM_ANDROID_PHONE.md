# Build MindVerseAI from an Android phone (no Android Studio)

This project includes a GitHub Actions cloud-build workflow at:
`.github/workflows/android-build.yml`

## Phone-only workflow
1. Sign in to GitHub in your phone browser and create a **private** repository.
2. Extract this ZIP on your phone (Files app or a ZIP extractor).
3. Open the repository on GitHub in the browser. Use **Add file → Upload files** and upload the *contents* of the `MindVerseAI` folder (including `.github`, `gradlew`, `gradle`, `app`, and Gradle files). Do not upload only the ZIP as one file.
4. Commit the upload to the `main` branch.
5. Open the repository's **Actions** tab. Select **MindVerseAI Android build**, choose **Run workflow** if it has not started automatically, and wait for it to finish.
6. Open the completed workflow run, scroll to **Artifacts**, and download `MindVerseAI-android-build`. Extract it on your phone. The debug APK is for device testing.

## Important limitations
- This workflow builds a debug APK and unsigned release APK/AAB. Google Play requires a properly signed release AAB. This ZIP does not contain a signing key, and the workflow deliberately does not create or expose one.
- Do not upload a keystore or passwords into source files or public repositories. Signing should be configured later using GitHub Actions encrypted secrets and a securely backed-up keystore.
- Native and App Open IDs are recorded in AdsConfig.kt, but those ad formats are not yet implemented/displayed in the app. Existing integrated formats are Banner, Interstitial and Rewarded.
- The workflow runs the project's unit tests. A green build is not proof that live ads are approved or serving; use test ads/test devices during development and never click your own live ads.
- Keep the repository private because the source includes app implementation details and AdMob identifiers.
- If GitHub's mobile browser hides upload controls, enable **Desktop site** in the browser menu.
