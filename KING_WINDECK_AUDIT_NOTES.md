# KING WINDECK 10 – Audit and maintenance notes

## Changes in this pass
- Fixed the containers empty-state view so it is hidden again when containers exist after a reload.
- Re-runs the existing container-list layout animation after each list refresh.
- Added short press/release scale-and-opacity feedback to the Run and Menu controls.
- Corrected the native Makefile's guest-library sync destination from the obsolete `qubevm` module path to `KingWindeck`.
- Updated the Android CI workflow's obsolete `qubevm` module paths and build task to `KingWindeck`; CI now verifies the Gradle-configured release APK signature rather than attempting a second, mismatched signing operation.
- Marked `gradlew` executable so it can be run directly on Unix-like build environments.

## Validation performed
- ZIP archive integrity checked.
- All 318 Android XML resource/manifest files parsed successfully.
- Android CI workflow YAML parsed successfully.
- Confirmed 372 Java source files and the ARM64 native library bundle are present.

## Important limitations
- A full Android build was not possible in this environment: the Gradle wrapper needs to download Gradle 9.8.2, but network/DNS access to `services.gradle.org` was unavailable.
- No Android device/emulator runtime test was available. Therefore this package is a source-level maintenance pass, not a claim that every game is now playable.
- Direct3D 11 Feature Level 10.0 support depends on the device's Vulkan/GPU driver and the selected Wine/DXVK/VKD3D stack. App-side changes cannot guarantee support on every Mali GPU or for every game.
