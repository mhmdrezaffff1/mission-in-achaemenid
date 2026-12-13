# Mission in Achaemenid — Android project

**Developer label:** AI MHMD REZA  
**Version:** 1.3.0  
**Orientation:** Landscape  
**Language:** English  
**Package:** `com.almhmdreza.achaemenid`

## What is included
- Android Studio project using a native Android WebView wrapper and a local HTML5 Canvas game.
- Main menu, profile portrait inspired by Cyrus the Great, three playable missions plus a Chapter I boss finale, The Immortal Guardian boss fight with three phases, ally-reveal ending, “To Be Continued” Chapter I finale, coin rewards, shop/customization for outfits and swords.
- Settings for music, sword/enemy/player sound effects, four control layouts, and graphics quality.
- Original Persian-inspired instrumental motif synthesized in-browser with Web Audio. It is not a commercial recording.
- Touch controls and keyboard support for desktop browser testing.
- Local save data using browser storage.

## Build the APK
1. Install Android Studio (current stable) with Android SDK Platform 35.
2. Open this folder as an existing Gradle project.
3. Allow Gradle sync to finish.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

This environment did not contain Android SDK/Gradle, so this delivery is the complete editable Android Studio source project, **not a compiled APK**. It must be built with Android Studio before installing on a phone.

## Controls
- Layout 1: virtual D-pad + attack
- Layout 2: joystick + attack
- Layout 3: tap-to-move + attack
- Layout 4: compact buttons + attack
- On desktop: WASD / arrow keys to move, Space to attack, Esc to pause.

## Notes
The current game is a polished 2D/2.5D prototype built for mobile WebView, not a full 3D Unity/Unreal production. All game text and UI are in English. The Cyrus portrait is an artistic interpretation, not a verified historical likeness.
