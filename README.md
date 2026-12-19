# Vp-wear
A video player on wear os watch 

# Watch Video

Send videos from your Android phone to your Wear OS smartwatch and play them right on your wrist.

The project has two apps that work together:

- **Phone app** (`app`): pick a video, choose a quality, and send it to your watch.
- **Watch app** (`wear`): receives videos, shows a library, and plays them.

## Features

- **Video compression** on the phone before sending: 480p, 720p, or Original
- **WiFi transfer** for speed, with automatic fallback to Bluetooth
- **Bluetooth transfer** that works anywhere your watch is connected
- **Live progress** on both the phone and the watch (progress ring on the watch)
- **Watch library**: list, play, and delete videos
- **Playback controls**: play/pause, seek ±10 seconds, speed (0.5x to 2x), zoom/fit, and a progress bar

## How it works

1. The phone app compresses the video with Media3 Transformer (if you chose 480p or 720p).
2. If "Use WiFi when possible" is on, the phone serves the file once from a small local web server and sends the watch a one-time link over the Wear OS Data Layer.
3. The watch downloads the file over WiFi. If that fails or times out, the phone sends it over Bluetooth instead.
4. The watch saves the video in its app storage and plays it with ExoPlayer.

WiFi transfer needs the phone and the watch on the same WiFi network.

## Tech stack

- Kotlin and Jetpack Compose (phone), Compose for Wear OS (watch)
- Wear OS Data Layer (`play-services-wearable`)
- Media3: Transformer and Effect (compression), ExoPlayer and UI (playback)
- Gradle, built with GitHub Actions

## Build without a computer (GitHub Actions)

You do not need Android Studio. GitHub builds the apps for you.

1. Create a repository on GitHub (public repositories get free build minutes).
2. Upload `project.zip` to the repository (**Add file → Upload files**).
3. Create the file `.github/workflows/build.yml` (**Add file → Create new file**) with this content:

```yaml
name: Build
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: unzip -o project.zip
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.7
      - run: gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: phone-apk
          path: app/build/outputs/apk/debug/*.apk
      - uses: actions/upload-artifact@v4
        with:
          name: watch-apk
          path: wear/build/outputs/apk/debug/*.apk
```

4. Open the **Actions** tab and wait for the build to finish.
5. At the bottom of the finished run, download the `phone-apk` and `watch-apk` artifacts. Each one is a zip, so extract it to get the `.apk` file.

If you have a computer, you can also extract `project.zip`, open the folder in Android Studio, and run both modules.

## Install

**Phone**

1. Open `app-debug.apk` and allow installs from your browser or file manager when asked.

**Watch** (sideload over WiFi)

1. On the watch, open Settings → System → About and tap **Build number** 7 times.
2. In Developer options, turn on **ADB debugging** and **Debug over Wi-Fi**.
3. Install **Wear Installer** on both the phone and the watch from Google Play.
4. Open Wear Installer on the watch and note the IP address it shows.
5. Enter that IP address in Wear Installer on the phone.
6. In the Downloads tab, choose `wear-debug.apk` and tap **Install**. Accept the debugging prompt on the watch.
7. Turn ADB debugging off afterward to save battery.

Menu names can differ between watch brands.

## Use

1. Open **Watch Video Sender** on the phone and tap **Pick video**.
2. Choose 480p, 720p, or Original, and leave WiFi on if both devices share a network.
3. Tap **Send to watch**. Keep the watch app open while it transfers.
4. On the watch, tap a video to play it. Tap the screen to show or hide the controls.

## Updating

Each GitHub build is signed with a new temporary debug key, so a new build cannot install over an older one. **Uninstall both the old phone app and the old watch app before installing a new build.** Both apps must come from the same build for the phone and watch to talk to each other.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| "No connected watch found" | Make sure the watch is paired and shows as connected in its companion app. |
| WiFi transfer falls back to Bluetooth | Check that both devices are on the same WiFi network and that the watch's WiFi is on. |
| "App not installed" when updating | Uninstall the old version first (see Updating). |
| Video does not appear on the watch | Keep the watch app open and wait a few seconds; the list refreshes every 2 seconds. |
| Compression fails | Try Original quality, or a different video. |

## Limitations

- Debug builds only, with no Play Store release.
- Large videos transfer slowly over Bluetooth, so use compression or WiFi.
- Video playback depends on the formats your watch supports. Compressed videos are H.264 MP4.

## Project structure

```
app/    Phone app (picker, compression, sending)
wear/   Watch app (receiver, library, player)
```
