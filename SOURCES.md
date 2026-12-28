# Sources and build

All binaries here were cross-compiled for Android with the **Android NDK r30**
(30.0.16248370), using the [mpv-android buildscripts](https://github.com/mpv-android/mpv-android)
with two changes to force an LGPL build:

- FFmpeg: configured **without** `--enable-gpl` (kept `--enable-version3`), so
  `CONFIG_GPL=0`.
- mpv: built with **`-Dgpl=false`**, and with `lua` and `libcurl` disabled.

The patched `ffmpeg.sh` and `mpv.sh`, plus `depinfo.sh` and `download-deps.sh`, are in
`buildscripts/`.

## Components

| Component | Version / ref | Upstream | License |
|---|---|---|---|
| mpv | ec87451 (master) | https://github.com/mpv-player/mpv | LGPL 2.1+ (`-Dgpl=false`) |
| FFmpeg | n9.1 | https://github.com/FFmpeg/FFmpeg | LGPL 2.1+ / v3 (no `--enable-gpl`) |
| libplacebo | 4cae5a1 | https://github.com/haasn/libplacebo | LGPL 2.1+ |
| dav1d | cb287e9 | https://github.com/videolan/dav1d | BSD 2-Clause |
| libass | 580dbad | https://github.com/libass/libass | ISC |
| freetype | 2.15.0 | https://gitlab.freedesktop.org/freetype/freetype | FTL / GPLv2 (FTL used) |
| fontconfig | 2.18.4 | https://gitlab.freedesktop.org/fontconfig/fontconfig | MIT-style |
| fribidi | 1.0.18 | https://github.com/fribidi/fribidi | LGPL 2.1+ |
| harfbuzz | 15.2.0 | https://github.com/harfbuzz/harfbuzz | MIT (Old) |
| libunibreak | 8.0.1 | https://github.com/adah1972/libunibreak | Zlib |
| libxml2 | 2.15.4 | https://gitlab.gnome.org/GNOME/libxml2 | MIT |
| mbedtls | 3.6.8 | https://github.com/Mbed-TLS/mbedtls | Apache 2.0 |
| libVLC | 3.7.8 | org.videolan.android:libvlc-all (VideoLAN) | LGPL 2.1 |
| mpv Kotlin binding (`dev.jdtech.mpv`, `libplayer.so`) | upstream commit not recorded | https://github.com/jarnedemeulemeester/libmpv-android | MIT (`LICENSES/libmpv-android-MIT.txt`) |
| C++ runtime (`libc++_shared.so`) | newer of the two | Android NDK, bundled with mpv/libVLC | NDK license |

libplacebo, dav1d, libass, freetype, fontconfig, fribidi, harfbuzz, libunibreak,
libxml2 and mbedtls are linked **statically** into `libmpv.so` / the FFmpeg libraries;
they are listed here for completeness and license compliance. The FFmpeg libraries are
shared `.so` that `libmpv.so` depends on.

## Reproducing

1. Clone the mpv-android buildscripts and the component sources at the versions above.
2. Apply the `buildscripts/` files here (LGPL flags).
3. Build with NDK r30 for `arm64` and `armv7l`, then strip the resulting `.so`.

## `aar/libmpv-lgpl.aar`

Built from the libmpv-android Gradle project with the LGPL `libmpv.so` and FFmpeg
libraries above. Only the `arm64-v8a` and `armeabi-v7a` folders are shipped; the x86 and
x86_64 builds were left out because they were not built in LGPL configuration.
