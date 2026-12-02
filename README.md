# Baz Quran (Android)

An Android version of the Baz Quran handheld app, with the same pixel "Pea Soup" look.

## Build
1. Unzip, then in Android Studio choose **File > Open** and pick the `BazQuran` folder.
2. Let Gradle sync. The first sync downloads the Android tools, so it can take a few minutes.
   If Studio offers to upgrade the Android Gradle Plugin, accepting is fine.
3. Plug in your phone with USB debugging on and press **Run**, or use
   **Build > Build App Bundle(s) / APK(s) > Build APK(s)** and install `app/build/outputs/apk/debug/app-debug.apk`.

## Files
- `PixelView.kt`: the whole screen (pixel drawing, touch, menus, reciter list)
- `Engine.kt`: player, saved state, downloads, sleep timer
- `PlaybackService.kt`: background playback, media notification, lock screen
- `DownloadService.kt`: keeps downloads going in the background
- `Reciters.kt`: mp3quran.net reciter list
- `PixelFont.kt`, `Surahs.kt`: the 5x7 font and surah names from the handheld app

## Ayah ranges
Long-press a surah (or MENU) > **Play ayah range**. Pick FROM / TO (hold +/- to go fast),
REPEAT (1x, 2x, 3x, 5x, 10x or forever) and the voice. Ayah-by-ayah audio comes from
everyayah.com; reciters that have it show "+ ayahs" in the reciter list. While a range plays,
the footer buttons become <AYAH / AYAH>. Played ayahs are cached (200 MB), so repeats
don't download again.

## Controls
- Tap a surah to play it, and tap it again to pause. Long-press a surah for its menu.
- Footer buttons: back 10s, play/pause, forward 10s, menu.
- Drag the progress bar to seek. Tap the reciter name (top right) to change reciter.
- Tap the now-playing panel to jump to the playing surah in the list.
- Downloads are saved in Android/data/com.baz.quran/files/Music.

## Updates
Built-in updater: the app checks GitHub Releases on launch and offers new versions.
Set it up once and see how to publish an update in **RELEASING.md**.
