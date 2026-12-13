# Development report — Mission in Achaemenid

## Product identity
- Title: **Mission in Achaemenid**
- Branding: **Al mhmdreza**
- UI language: English
- Platform target: Android phones
- Orientation: Landscape
- Package ID: `com.almhmdreza.achaemenid`
- Version: 1.0.0

## Implemented in this source prototype
1. Main menu with Start Game, Shop, Customization, Missions, Settings, About, and Exit.
2. Player profile with an AI-created artistic portrait inspired by Cyrus the Great.
3. Three missions with progressively larger collectible goals and gold/XP rewards.
4. Gold currency and local save data for progress, level, owned equipment, and equipped items.
5. Shop containing three outfits and three swords.
6. Customization screen to equip owned outfits and swords.
7. Settings for music, sound effects, character voice, graphics preset, and four control layouts.
8. Touch D-pad, attack/interact buttons, tap-to-move option, and keyboard support for browser testing.
9. Synthesized Persian-inspired instrumental motif and synthesized sword, enemy, player-hit, coin, and completion effects.
10. Landscape-locked Android WebView wrapper and Android Exit bridge.

## Assets
- `cyrus_profile.png`: generated historical-fantasy portrait used for the player profile.
- `title_art.png`: generated visual reference artwork for the title/menu background.
- `app_icon.xml`: simple vector emblem placeholder.

## Technical architecture
- Android shell: Kotlin Activity + Android WebView.
- Game layer: HTML5 Canvas and JavaScript.
- Persistence: localStorage inside WebView.
- Audio: Web Audio API synthesis; no external music/audio files or copyrighted recording.
- Rendering: 2D/2.5D canvas prototype. It is not a full 3D engine game.

## Known limitations / QA status
- This is a playable prototype foundation, not a finished commercial game.
- The title background is concept art; generated lettering inside the background is not used as the live menu text. The actual menu is rendered separately in English.
- The portrait is an artistic interpretation and should not be treated as a historically authenticated likeness of Cyrus.
- Device-specific performance, touch feel, and audio need testing on the target Android phone.
- The APK has **not** been compiled in this environment because Android SDK and Gradle are not installed here. The delivered ZIP is an Android Studio source project. Build the APK in Android Studio using the instructions in `README.md`.

## Build output expected after Android Studio build
`app/build/outputs/apk/debug/app-debug.apk`


## Version 1.3.0 — Chapter I finale
- Corrected developer branding to AI MHMD REZA.
- Added Chapter I: The Curse of Immortality.
- Added The Immortal Guardian as a four-stage mission finale with three combat phases and a boss health bar.
- Added the post-battle story scene: the Guardian becomes an ally and reveals a greater threat; the chapter ends with “TO BE CONTINUED...”.
- JavaScript syntax checked with Node.js. Device/Android APK testing has not yet been performed.
