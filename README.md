# সুন্দরবনের শেষ নৌকা — Android project

একটি সম্পূর্ণ অফলাইন, landscape Bengali horror adventure-এর Android WebView project। কোনো Unity, ad SDK, analytics, tracking বা runtime network access নেই। গেমের HTML/CSS/JavaScript Android APK-র assets-এর ভিতরে bundled থাকে।

## ফোন থেকে APK বানানো (Banglish)
1. GitHub app ba browser diye GitHub-e login koro.
2. `New repository` চাপো, নাম দাও `sundarbans-last-boat`, Public বা Private যেকোনোটা।
3. এই ZIP extract kore project-er sob file/folder repository-r root-e upload koro. `.github/workflows/build.yml` hidden folder-tao upload korte hobe.
4. Repository-r `Actions` tab kholo. `Build Android APK` workflow select kore `Run workflow` চাপো.
5. Build complete hole workflow run-er niche `Artifacts` theke `sundarbans-last-boat-debug-apk` download koro.
6. ZIP extract kore `app-debug.apk` Android phone-e install koro. Prothom bar Android-e “Install unknown apps” permission dite hote pare.

## PC theke local build
- JDK 17, Android SDK Platform 35, Build Tools 35.0.0, Gradle 8.9 install koro.
- Project root-e `gradle assembleDebug` run koro.
- APK: `app/build/outputs/apk/debug/app-debug.apk`

## Controls
- Screen-er upor drag: charpashe takano.
- `লণ্ঠন` press-and-hold: lantern light.
- `দেখি / কথা`: current chapter action / interact.
- HUD: ডায়েরি, থলে, মানচিত্র, ইঙ্গিত, বিরতি.
- তিনটি local save slot; autosave approximately every 12 seconds.

## Current implementation notes
- Chapter progression, dialogue, four chapter-1 river puzzles, diary clues, fear meter, hint levels, inventory, map, save slots, chapter select and four endings are implemented in the bundled game.
- Visuals are procedural canvas artwork (layered mangrove silhouettes, water ripples/reflections, roots, fog, lantern radial light, grain and vignette); no external assets are downloaded.
- Audio is synthesized locally with Web Audio (low drone, filtered noise and puzzle tones). It is intentionally restrained and not a recorded field-sound library.
- Android wrapper requests no permissions and loads only `file:///android_asset/index.html`.

## Build verification
The source project is packaged here. The authoring environment used to prepare this ZIP did not have Android SDK, `adb`, or Gradle installed, so an APK was **not** built or device-tested here. GitHub Actions is configured to build the debug APK on a GitHub-hosted runner. Browser/device performance and the full 25–35 minute playthrough still require hands-on QA on target phones.
