# MINDVERSE AI

A native Android app (Kotlin + Jetpack Compose) for brain training, an informal
IQ-style assessment, and 34 interactive intelligence games.

This folder is a complete Android Studio project. It builds a working debug APK
with no configuration. Google sign-in needs one client ID (see below).

---

## Build it

**Requirements:** Android Studio (Ladybug or newer) or a JDK 17 + Android SDK 34
command-line setup. Gradle 8.9 comes from the bundled wrapper.

```bash
./gradlew :app:assembleDebug          # debug APK
./gradlew :app:testDebugUnitTest      # 13 unit tests
./gradlew :app:assembleRelease        # release APK (unsigned)
```

APK lands in `app/build/outputs/apk/debug/app-debug.apk`.

In Android Studio: **File → Open** → pick this folder → let Gradle sync → Run.

- `minSdk 24`, `targetSdk 34`, `compileSdk 34`, package `ai.mindverse.app`
- No Firebase and no analytics. The only network traffic is Google Mobile Ads;
  all game, progress and account data stays on the device.

---

## What is in the app

### Dashboard
Welcome header, tier + XP progress, day streak, **Daily Brain Score** ring,
daily-challenge list, the five training categories, coach-recommended games,
achievement strip and a build stamp.

### 34 games across 5 skill areas
They are built on **12 reusable engines**, so the code stays small and new games
are a registry entry away (`game/Registry.kt`).

| Area | Games | Engine |
|---|---|---|
| Memory (7) | Remember the Sequence, Color Sequence Memory | Simon pads |
| | Number Memory Challenge | digit span + keypad |
| | Picture Memory, Object Recognition, Flash Memory | grid flash recall |
| | Card Matching | pair matching |
| Logic (7) | Logic Master, Logical Reasoning, Number Series, Find the Missing Number, Mathematical Riddles, Brain Teasers, True/False | question engine |
| Focus (7) | Concentration Challenge, Distraction-Free Challenge | timed targets + decoys |
| | Find the Different Object, Spot the Difference | colour/shade comparison |
| | Color Recognition | Stroop ink test |
| | Reaction Time Practice | reaction trials |
| | Attention Training | visual matrix questions |
| Puzzle (7) | Sudoku | generated 4×4 / 9×9 with backtracking solver |
| | Sliding Puzzle | 3×3 / 4×4, solvable shuffle |
| | Shape Puzzle, Block Puzzle | drawn polyomino fitting |
| | Word Puzzle, Pattern Completion, Visual Puzzle | question engine |
| Spatial (6) | Shape Rotation 3D, Mental Rotation, Shape Matching | canvas polyomino rotation |
| | Mirror Image Puzzle | mirror vs rotation discrimination |
| | Cube Visualization | stacked-cube counting |
| | Spatial Pattern Recognition | question engine |

Every game has multiple levels, increasing difficulty, a scoring system,
instructions before you start, a result screen with accuracy, average answer
time, best score, replay and next-level.

### IQ assessment
Nine stages (logical, numerical, pattern, visual, memory, spatial, analytical,
problem solving, verbal). Five questions per stage, difficulty adapts after
every answer, stages unlock in order, and the memory stage is a real digit-span
task rather than a multiple-choice question.

The report shows an estimated range, brain performance score, per-category
scores, accuracy, average response time, strengths and areas to practise.

**It is deliberately labelled as an informal estimate.** The app says plainly
that it is not a certified IQ score and that a real IQ measurement needs a
standardised test given by a qualified professional.

### AI Brain Coach
Reads your own results and produces: a headline, your strongest and weakest
area, a focus note, a four-part daily session, recommended games and three
freshly generated practice questions with answers and explanations.
It is a deterministic rule-based coach running on-device — not a remote LLM.

### Daily challenges
Five per day, generated deterministically from the calendar date: 5-minute brain
challenge, memory test, logic puzzle, focus challenge, and a weekly flagship
challenge keyed to the ISO week. Points and XP are awarded once per period.

### Progress
14-day accuracy line chart, accuracy-by-category bar chart, personal bests,
session history and IQ-estimate history. Charts are drawn with Compose `Canvas`
— no charting library.

### Levels, XP and achievements
Beginner → Explorer → Thinker → Problem Solver → Logic Master → Brain Champion →
Master Mind, plus 14 achievements with an unlock toast animation.
Tiers reflect in-app progress, never a scientific intelligence ranking.

### Accounts and data
- **Email + password** (PBKDF2-HMAC-SHA256, 120 000 iterations, per-account salt; only the hash is stored).
- **Guest mode** with an optional display name.
- **Google sign-in** through Android Credential Manager (see configuration below).
- Export / import a JSON backup file to move progress to another device.
- Reset progress, sign out, delete account.
- Sound effects, background ambience and haptics toggles, difficulty preference.

All audio is synthesised at runtime (`ToneGenerator` for effects, a generated
pad on a looping `AudioTrack` for ambience), so there are no audio assets.

---

## AdMob / ads and earning

The app is wired to Google Mobile Ads (AdMob) with your **app ID already in place**:

```
ca-app-pub-8875903656875177~3090350032
```

It is set in `app/src/main/AndroidManifest.xml` (meta-data `com.google.android.gms.ads.APPLICATION_ID`)
and mirrored in `ads/AdsConfig.kt`. The SDK (`play-services-ads`) and the consent
library (`user-messaging-platform`) are dependencies.

### What is placed where

| Format | Placement | Rules |
|---|---|---|
| Banner (adaptive anchored) | bottom of Home, Games list and Progress | never over a game board, never beside a tap target |
| Interstitial | after a finished session, on *Play again / Next level / Back* | max 1 per 2 finished games **and** at least 90 s apart |
| Rewarded | "Bonus XP" card on Home → +50 XP | once per calendar day; reward granted only on `onUserEarnedReward` |

Every ad failure path is caught and logged, and the user's action always continues —
a no-fill, offline device or blocked request never traps the player.

### To start earning (3 steps)

1. **Create the ad units** in AdMob → Apps → *MindVerse AI* → Ad units: one
   **Banner**, one **Interstitial**, one **Rewarded**. Each gives an ID like
   `ca-app-pub-8875903656875177/1234567890` (a `/`, not a `~`).
2. **Paste the three IDs** into `app/src/main/java/ai/mindverse/app/ads/AdsConfig.kt`:

```kotlin
const val BANNER_UNIT_ID = "ca-app-pub-8875903656875177/........"
const val INTERSTITIAL_UNIT_ID = "ca-app-pub-8875903656875177/........"
const val REWARDED_UNIT_ID = "ca-app-pub-8875903656875177/........"
```

3. **Rebuild.** Until those are filled the app serves Google's official **test ads**
   (`AdsConfig.usingTestAds` is `true`), which fill but never pay.

The app ID in AdMob must belong to package `ai.mindverse.app` — if you change the
application ID, update both the manifest and `AdsConfig`.

### Rules that protect your account

- **Never tap your own live ads.** Put your device's hashed ID in
  `AdsConfig.testDeviceIds` so you always get test ads while developing; AdMob
  suspends accounts for invalid traffic, and that is the usual cause.
- Payment needs a **verified account** (address + tax + payment method) and Google's
  minimum payout threshold; revenue shows in AdMob → Home, not in the app.
- Consent: the EEA/UK consent form is requested through Google's UMP SDK before the
  SDK initialises, so the app is compliant there out of the box.
- An `app-ads.txt` entry in your developer website (AdMob → App settings) improves
  demand once the app is live on a store.

### Where the code lives

```
ads/AdsConfig.kt      your IDs, test-unit fallbacks, frequency caps
ads/AdManager.kt      consent → init → preload → show, all failure paths handled
ads/BannerAd.kt       adaptive banner composable (AdView in AndroidView)
```

---

## Google sign-in setup (optional)

Email/password and guest mode work out of the box. To enable Google:

1. Google Cloud Console → **APIs & Services → Credentials**.
2. Create an **OAuth client ID → Android**, using package `ai.mindverse.app` and
   your signing SHA-1 (`./gradlew signingReport` prints it).
3. Create an **OAuth client ID → Web application**. Copy its client ID.
4. Paste it into `app/src/main/java/ai/mindverse/app/auth/AuthConfig.kt`:

```kotlin
const val GOOGLE_WEB_CLIENT_ID = "1234-abcd.apps.googleusercontent.com"
```

Until a client ID is set, the Google button shows a clear message explaining
what to configure instead of failing silently.

Other providers (Apple, Facebook, phone OTP) are not implemented: they each need
their own SDK, client IDs and platform console setup. The auth layer is one
class (`data/AppRepository.kt` + `auth/`), so adding one is a contained change.

---

## Architecture

```
app/src/main/java/ai/mindverse/app/
├── MainActivity.kt            Compose entry point
├── MindVerseApp.kt            Application, owns AppContainer
├── core/AppContainer.kt       manual DI + CompositionLocal
├── data/                      models, JSON codec, file store, repository
├── auth/                      PBKDF2 hashing, Google sign-in, config
├── engine/                    question generator + 12 game engines
├── game/                      registry (34 games), shell, dispatcher
├── iq/                        assessment logic + screens
├── coach/                     rule-based brain coach
├── daily/                     daily + weekly challenge generation
├── util/                      day keys, tiers, achievements
├── sound/                     synthesised audio + haptics
└── ui/                        theme, components, screens, navigation
```

- **MVVM-ish:** `AppRepository` exposes a `StateFlow<AppData>`; screens collect it.
- **Persistence:** one JSON document in `filesDir`, written atomically
  (temp file + rename). No Room/KSP, so the build has no annotation processors.
- **Question generation:** every answer is *computed* from generated data, never
  hard-coded, so keys are correct by construction. Distractors are derived from
  the answer and de-duplicated. Each game tracks used prompts to avoid repeats.
- **Adding a game:** add a `GameDef` to `GameRegistry.all` pointing at an
  existing `EngineKind`. No other file changes.

### Tests
`app/src/test/.../EngineTest.kt` and `ContentTest.kt` (13 tests, all passing) cover:

- every question category × difficulty 1–5: 4 distinct options, valid answer
  index, non-blank prompt/explanation
- arithmetic series answers verified independently against the printed numbers
- no repeated prompts inside one game
- polyomino rotation/mirror invariants
- IQ report ranges, weak-area detection, sequential stage unlocking
- levels, achievements, JSON round-trip
- registry integrity: exactly 34 games, unique ids/titles, 7/7/7/7/6 split,
  every engine kind dispatched, every quiz game has a category
- daily-challenge determinism, weekly keying, completion tracking
- coach output shape for empty and populated profiles
- profile aggregate maths

---

## Known limitations

- The UI has **not been run on a device or emulator** during development — the
  build machine had no way to boot one. Logic is unit-tested; layout, animation
  timing and touch behaviour are compile-verified only.
- There is no server. "Cross-device" progress means export/import a backup file,
  not automatic sync. Real sync needs a backend (Firebase, Supabase, your API).
- The IQ estimate is a training benchmark, not psychometrics.
