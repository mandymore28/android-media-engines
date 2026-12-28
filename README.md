# Android media engines (LGPL)

Prebuilt native media libraries for Android, built in **LGPL** configuration so an
application can link them **dynamically** and stay closed-source, as the LGPL allows.
No GPL components are included.

## Engines

| Engine | Library | License | Build note |
|---|---|---|---|
| mpv | `libmpv.so` | LGPL | built with `-Dgpl=false` |
| FFmpeg | `libav*.so`, `libsw*.so` | LGPL (v2.1+/v3) | configured without `--enable-gpl` |
| libVLC | `libvlc.so`, `libvlcjni.so` | LGPL 2.1 | VideoLAN prebuilt |

The shared C++ runtime (`libc++_shared.so`, from the Android NDK) is required by the
libraries above.

## ABIs

Binaries are separated by ABI so they never conflict. Each `.so` is compiled for one
ABI and lives in that ABI's folder. Use only the set that matches the device or the
APK's ABI split; never mix `.so` from different ABIs.

- `arm64-v8a` — 64-bit ARM (most phones and tablets)
- `armeabi-v7a` — 32-bit ARM (older devices)

## Layout

```
mpv/<abi>/libmpv.so
ffmpeg/<abi>/libavcodec.so libavformat.so libavutil.so libavfilter.so libavdevice.so libswscale.so libswresample.so
libvlc/<abi>/libvlc.so libvlcjni.so
common/<abi>/libc++_shared.so
aar/libmpv-lgpl.aar
```

`<abi>` is `arm64-v8a` or `armeabi-v7a`.

## mpv as an Android library (`aar/`)

`aar/libmpv-lgpl.aar` packages mpv for Gradle projects: the Kotlin binding
`dev.jdtech.mpv.MPVLib` (`classes.jar`), its JNI glue `libplayer.so`, and the LGPL
`libmpv.so` and FFmpeg libraries, for **arm64-v8a** and **armeabi-v7a** only.
minSdk 26 (Android 8.0).

- The `libmpv.so` and FFmpeg `.so` inside it are byte-identical to `mpv/<abi>/` and
  `ffmpeg/<abi>/`. Use either the `.aar` or the loose `.so`, not both.
- It bundles its own `libc++_shared.so`, which differs from `common/<abi>/`. If your app
  also ships libVLC, add `pickFirsts += "lib/*/libc++_shared.so"` and put the copy from
  `common/<abi>/` in `src/main/jniLibs/<abi>/`.
- Use: copy it to `app/libs/`, add `flatDir { dirs("app/libs") }` to the repositories in
  `settings.gradle.kts`, and depend on it with
  `implementation(group = "", name = "libmpv-lgpl", ext = "aar")`.
- SHA-256: `676e51c88d5eae0b1b8d8c3123818a02fc3bdc2bb5d9ea6a0a4821c5b8475bd3`

## Other content

`prisma/` holds encrypted themes for the Prisma IPTV Player app. They are not media
engines and are not covered by the LGPL; see `prisma/REGISTRO.md`.

`sonido/sundee-orquesta/` holds Sundee Orquesta, an SF3 orchestral sound bank for the MIDI
player, built from VSCO 2 Community Edition and released as **CC0 1.0**. It is split in three
parts because of GitHub's file size limit; see `sonido/sundee-orquesta/REGISTRO.md`.

## Minimum Android

- mpv (`libmpv.so`): **Android 8.0 (API 26)** or newer.
- FFmpeg: API 23+ (built against API 23).
- libVLC: per VideoLAN (API 17+).

For the full set, target **Android 8.0+**.

## Using them

Load the libraries at runtime with `System.loadLibrary` / `System.load` (dynamic
linking). Keeping them as separate, replaceable `.so` files is what satisfies the
LGPL when the calling application is closed-source.

## Licenses

Full texts are in `LICENSES/`. LGPLv3 incorporates GPLv3 by reference, so the GPLv3
text is included for that reason only — none of these binaries are under the GPL.

## Source and reproducing the build

See `SOURCES.md` for the exact upstream versions, URLs and build flags, and the
build scripts under `buildscripts/`.
