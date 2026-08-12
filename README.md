# 988 FM Android Project — repaired

This is the Android Studio project exported by Google AI Studio, with the missing Android resources restored so it is buildable in principle.

## Included fixes
- Exact 988 logo assets included in `res/drawable-nodpi/`.
- Transparent logo used by the app UI to avoid a white rectangle.
- Missing Play/Pause vector drawables restored.
- Missing play-button background restored.
- Missing `Theme.Radio988FM` style restored.
- Launcher icons and adaptive icons restored.
- Media3 ExoPlayer playback service retained.
- 988 AAC live stream URL retained.
- Auto-play and background playback retained.
- Footer text simplified; no Tesla wording.

## Build
Open the project root in Android Studio, let Gradle sync, then:
Build > Build Bundle(s) / APK(s) > Build APK(s)

Debug APK should be produced under:
`app/build/outputs/apk/debug/app-debug.apk`

## Important
The exact radio stream and app behavior should be tested on the TS10 head unit. Network/firmware restrictions can affect autoplay or background playback.
