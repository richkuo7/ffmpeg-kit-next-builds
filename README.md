# ffmpeg-kit-next-builds

LGPL FFmpeg builds for React Native, published with the complete recipe that
produced them.

This repository exists to satisfy the LGPL. It carries the licence texts, the exact
inputs needed to rebuild these binaries from source, and the released artifacts
themselves. It contains no proprietary code.

## Licence

The published binaries are licensed under the **GNU Lesser General Public License,
version 3**. See [`COPYING.LESSER`](COPYING.LESSER), which incorporates the GNU
General Public License version 3 in [`COPYING`](COPYING) by reference.

The build enables **no GPL component**. It carries `--enable-version3` and does not
carry `--enable-gpl`, `--enable-nonfree`, libx264, libx265, libxvid, vid.stab or
rubberband. You can confirm that yourself from the binaries — see *Verifying* below.

The FFmpeg libraries are built **shared** (`--enable-shared --disable-static`), so an
application that links them can be relinked against your own modified build by
replacing the frameworks or the `.so` files.

## Corresponding source

The source is FFmpegKitNext at a pinned commit, unmodified:

| | |
|---|---|
| Project | [`arthenica/ffmpeg-kit-next`](https://github.com/arthenica/ffmpeg-kit-next) |
| Tag | `v9.0.2` |
| Commit | `9f04bf1e3c97def70b98e198cb80a57b43ef5b45` |
| FFmpeg | 9.0.2 (`n9.0.2`) |

FFmpegKitNext downloads and builds FFmpeg itself; its own scripts pin the FFmpeg
source. No patches of ours are applied to either project.

## Rebuilding

Install [Nix](https://nixos.org) with flakes, and Xcode 26 or newer for the Apple
build. This release was built with Xcode 27.2. FFmpegKitNext supplies the Android
SDK and NDK through its own Nix shell. The Nix profiles are `xcode26` and
`android-r27d`.

```bash
git clone https://github.com/arthenica/ffmpeg-kit-next.git
cd ffmpeg-kit-next
git checkout --detach 9f04bf1e3c97def70b98e198cb80a57b43ef5b45
```

Then run the two builds with exactly these flags. `--speed` removes `--enable-small`
from the FFmpeg configure step. The iOS library scripts still pass `-Oz`, and the
Android library scripts still pass `-Os`. FFmpeg's own configure then appends `-O3`
when `--enable-small` is absent, and that last flag is the one Clang uses for FFmpeg.

```bash
./nix-ios.sh --profile xcode26 \
  --xcframework \
  --disable-arch-arm64e --disable-arch-arm64-mac-catalyst \
  --disable-arch-x86-64-mac-catalyst \
  --enable-lib-ios-videotoolbox --enable-lib-ios-audiotoolbox \
  --enable-lib-ios-zlib --enable-lib-ios-bzip2 --enable-lib-ios-libiconv \
  --enable-lib-libass --enable-lib-freetype --enable-lib-fontconfig \
  --enable-lib-libvpx --enable-lib-zimg --enable-lib-dav1d \
  --speed

./nix-android.sh --profile android-r27d \
  --disable-arch-x86 --disable-arch-arm-v7a \
  --enable-lib-android-zlib --enable-lib-android-media-codec \
  --enable-lib-libiconv \
  --enable-lib-libass --enable-lib-freetype --enable-lib-fontconfig \
  --enable-lib-libvpx --enable-lib-zimg --enable-lib-dav1d \
  --speed

cd react-native && ./copy_local_binaries.sh
```

`--enable-lib-libass` transitively enables freetype, fribidi, fontconfig, harfbuzz,
expat, libuuid and libiconv, and freetype in turn enables libpng and libjxl. All of
those are permissive or LGPL. libvpx, zimg and dav1d are permissive.

`--disable-arch-arm-v7a` disables the non-neon armeabi-v7a slice. The neon slice
(`arm-v7a-neon`, packaged as `armeabi-v7a`) stays.

The released tarball is that `react-native/` directory, renamed to `package/` so it
installs as an npm package, with `ios/Frameworks/` and `android/libs-maven/` included.
Pack it with AppleDouble files disabled:

```bash
COPYFILE_DISABLE=1 tar -czf ffmpeg-kit-next-react-native-9.0.2.tgz \
  -s '|^\./|package/|' -C react-native .
```

## What the releases contain

| Platform | Architectures |
|---|---|
| iOS | device `arm64`; simulator `arm64` + `x86_64` |
| Android | `arm64-v8a`, `armeabi-v7a` (neon), `x86_64` (API 24) |

Release tags are `v<upstream version>-<rebuild number>`, so `v9.0.2-1` is the first
published rebuild of upstream `v9.0.2`. A tag is never moved: each one names an exact
set of bytes, so any rebuild gets the next number.

The Intel simulator slice is built even though no shipped app runs on it. Without it,
Xcode on an Intel Mac cannot find the framework headers and reports a missing include,
which reads like a broken install.

### This asset

| | |
|---|---|
| File | `ffmpeg-kit-next-react-native-9.0.2.tgz` |
| Bytes | 99000908 |
| SHA-256 | `320707dacbc6912579747288dc3a1a03dd83e52f3aea6d483319922ff214927f` |
| iOS tree `ios/Frameworks` | `adbb46ca5ba35bdfe33dbf72cb8c03ba7ca2bd365f38294a30fb86b3e24d379c` |
| Android tree `android/libs-maven` | `9108c71320f857e4ef8e6b91c55980de10b56749a6b678314b3e5aa32155150a` |

The two tree digests are sha256 over a sorted manifest of `sha256  relative-path`
lines, one per file. They are the values in `ffmpeg-engine-pins.json`.

## Verifying

Read the configure line out of a shipped binary rather than trusting any metadata:

```bash
# iOS
strings -a package/ios/Frameworks/libavutil.xcframework/ios-arm64/libavutil.framework/libavutil \
  | grep -m1 -o -- "--prefix=.*" | tr ' ' '\n' | sort

# Android
unzip -o package/android/libs-maven/com/arthenica/ffmpeg-kit-next/9.0.2/ffmpeg-kit-next-9.0.2.aar -d aar
strings -a aar/jni/arm64-v8a/libavutil.so | grep -m1 -o -- "--prefix=.*" | tr ' ' '\n' | sort
```

The configure line names `libvpx`, `zimg` and `dav1d`. It does not name
`--enable-gpl`, `--enable-nonfree` or `--enable-small`. The libraries are dynamic.

A build is not bit-reproducible: FFmpeg embeds that configure line, and it carries
the build directory, the SDK path and a build-date stamp. What reproduces is the
content — the pinned commit plus the flag list above.

## Trademark and copyright

FFmpeg is copyright of the FFmpeg developers. This repository is not affiliated with
the FFmpeg project or with ARTHENICA.

---
Created with LLM: Grok 4.7 | high | Harness: Cursor
