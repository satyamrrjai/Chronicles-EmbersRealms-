# Chronicles of the Ember Realm — Android + llama.cpp

This repository contains an Android WebView fantasy campaign app with a native llama.cpp JNI CPU backend.

## GitHub Actions build

1. Extract the contents of this ZIP directly into the **root** of a GitHub repository. The `.github` and `app` folders must be at the repository root.
2. Commit and push to `main` or `master`, or open **Actions → Android APK Build → Run workflow**.
3. When the run succeeds, download the `Chronicles-EmberRealm-debug-apk` artifact from the workflow run.

The workflow uses Java 17, Android SDK 35, build-tools 35.0.0, NDK 27.2.12479018, CMake 3.22.1, and Gradle 8.9. It uses `android-actions/setup-android@v4`; this avoids the removed Google SDK package named `tools` that caused the original setup failure.

## Build locally

Open this project directory in Android Studio with JDK 17 installed. Install Android SDK 35, NDK 27.2.12479018, and CMake 3.22.1 through SDK Manager, then run `:app:assembleDebug`.

## Local model

Use **Import GGUF model** in the app to select a compatible GGUF model. The selected file is copied to app-private storage at `files/models/current.gguf`. The app does not include model weights. A compact quantized model is recommended for phones; available RAM and device thermal limits determine practical model size.

## Native dependency

CMake fetches llama.cpp from its upstream `master` branch during the native build. This means upstream API changes can affect future builds. If the native compile fails after the Android SDK setup succeeds, inspect the CMake/C++ compiler error in the Actions log; it is a separate issue from the removed SDK `tools` package. For fully reproducible builds, pin llama.cpp to a tested commit after a successful build.

## Verification status

The workflow has been corrected for the reported `Failed to find package 'tools'` failure and the package has been checked for its expected project layout. This environment does not have the Android SDK/NDK or an Android device, so an APK has **not** been compiled or device-tested here. A successful GitHub Actions run is still required to verify the native llama.cpp/JNI compilation and produce the APK.
