# <img src="docs/icon.svg" width="40" height="40" align="absmiddle" alt=""> purnesh.dive

An experimental port of OpenAI's Skydive to Android. **[Install Here](https://github.com/purneshwar-01/purnesh.dive/releases/latest)**

purnesh.dive requires access to OpenAI’s Skydive, which is currently available to **ChatGPT Pro** users in supported regions outside the EU, Switzerland and the UK. See the [OpenAI announcement](https://openai.com/index/meet-skydive/) for full eligibility criteria.

You’ll also need an ARM64 phone running **Android 13 or later**.

[Install the latest APK](https://github.com/purneshwar-01/purnesh.dive/releases/latest)

## How to use

1. Unpack the purnesh.dive package.
2. Sign in with ChatGPT.
3. Tap **Enable app access**, then turn on [**purnesh.dive Controls**](docs/controls.jpg) in Android’s Accessibility settings.
4. Tap **Start**.

On Samsung Galaxy, go to **Accessibility → Installed apps → purnesh.dive Controls** and turn on the top switch.

To launch from Quick Settings, open the **•••** menu, choose **Add to Quick Settings**, and confirm. Tap the purnesh.dive tile to start a session. When it shows **Active**, tap it again to stop sharing.

To add a home screen widget, open the **•••** menu and choose [**Add Widget to Home**](docs/widget.png). Tap Dive in the widget to start a session. The widget stays empty until the session ends and Dive returns.

During a session, purnesh.dive shares your screen and microphone audio with OpenAI. Return to purnesh.dive and tap **Stop** to end sharing. Sessions end automatically after 10 minutes.

## Develop

Use JDK 21, Android SDK 37, Build Tools 37.0.0 or 36.0.0, and Node 24+. Set `JAVA_HOME` and `ANDROID_HOME`.

For a debug build, run `./gradlew assembleDebug` and install `app/build/outputs/apk/debug/app-debug.apk`.
Look for **purnesh.dive Dev** and **purnesh.dive Controls (Dev)** when testing alongside the release app.

```sh
./gradlew testDebugUnitTest lintRelease
node --test tests/*.test.mjs
./gradlew connectedDebugAndroidTest  # Set ANDROID_SERIAL first
```

The [device benchmark](docs/benchmark.md) runs locally without a ChatGPT account.

## Release

Bump `versionCode` and `versionName` in `app/build.gradle.kts`. Point `SKYDROID_KEY_DIR` (default `~/.local/share/skydroid`) at the original `release.p12` (alias `skydroid`) and its one-line `password` file.

Run `./scripts/release.sh` to test, sign, and verify. Attach `purnesh-dive.apk` and `purnesh-dive.apk.sha256` from `app/build/outputs/apk/release/` to a private GitHub Release.

---

[MIT License](LICENSE). Built by **Purneshwar** ([GitHub](https://github.com/purneshwar-01/purnesh.dive) · [Instagram @purnesh.builds](https://instagram.com/purnesh.builds) · [Email](mailto:purneshwar.dev@gmail.com)). Not affiliated with OpenAI.
