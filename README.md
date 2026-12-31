# Draggable Stepper for Jetpack Compose

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ardakazanci/Custom-Stepper-JetpackCompose?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

A number stepper you drag instead of tap. Pull it right to count up or left to count down, and hold it there to count faster.

<img src="docs/preview.webp" width="400" alt="Stepper dragged right to count up and left to count down">

## How it works

- The count changes once the drag passes 150 px, and the delay between steps drops from 500 ms to 30 ms.
- `Animatable` with a bouncy spring returns the box to the center.
- `AnimatedContent` slides the numbers.

## Compatibility

The shadow uses the `dropShadow` API from Compose UI 1.9.0-alpha04. Later versions changed it, so adjust that call if you use a newer Compose.

## Run it

Clone the repository, open it in Android Studio and run the `app` configuration on a device or emulator with Android 7.0 (API 24) or later. To build from the terminal, use `./gradlew assembleDebug`.

To use the code in your own project, start from [`MainActivity.kt`](app/src/main/java/com/ardakazanci/stepper/MainActivity.kt).

## License

[Apache License 2.0](LICENSE)
