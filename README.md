# Studio Editor

A photo and video editor for Android. The editor (HTML, CSS and JavaScript) runs inside a WebView, with a Google AdMob banner at the bottom.

## Features
- **Photo:** 12 adjustments, 12 filters, auto enhance, crop and straighten, text, stickers, drawing, borders, undo and redo, compare with original
- **Video:** trim, speed (0.25x to 4x), volume, background music, fade in and out, save a frame
- Everything is processed on the device. Files are not uploaded.

## Project layout
| Path | What it is |
|---|---|
| `app/src/main/assets/index.html` | The whole editor UI and logic |
| `app/src/main/java/.../MainActivity.kt` | WebView, file picker, saving, AdMob banner, consent form |
| `app/build.gradle.kts` | Build settings and the AdMob banner ad unit IDs |
| `app/src/main/AndroidManifest.xml` | AdMob App ID |
| `docs/index.html` | Privacy policy page (host it with GitHub Pages) |
| `play_store/icon-512.png` | Play Store icon |

## Build
1. Open the folder in Android Studio and let Gradle sync.
2. Run the **debug** build on a phone. It uses Google's test banner.
3. **Build > Generate Signed App Bundle** for the release `.aab`. It uses the real ad unit.

Target API 36, minSdk 29, Kotlin, `play-services-ads`.

## AdMob
- App ID: set in `AndroidManifest.xml`
- Banner ad unit: `BANNER_ID` in `app/build.gradle.kts` (release uses the real unit, debug uses the test unit)
- Do not click your own live ads.

## Privacy policy
Host `docs/index.html` with GitHub Pages (Settings > Pages > Branch `main`, folder `/docs`) and use that link in Google Play Console.
