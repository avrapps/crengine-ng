# Building CREngine-NG

This document covers building the CREngine-NG native library for all supported platforms.

Source: [CoolReader-NG / crengine-ng](https://gitlab.com/coolreader-ng/crengine-ng)

## Prerequisites (All Platforms)

- CMake 3.22+
- C++17 compiler
- Git (for FetchContent dependencies on Android)

## Directory Layout

```
PDFViewer/
├── libs/
│   ├── crengine-ng/              # CREngine-NG source (this repo)
│   └── ebook_reader/
│       └── src/main/cpp/
│           ├── CMakeLists.txt          # Android build
│           ├── CMakeLists-desktop.txt  # Desktop (macOS/Linux/Windows) build
│           ├── cr_jni_bridge.cpp       # JNI bridge (Android)
│           ├── cr_jni_bridge_desktop.cpp  # JNI bridge (Desktop)
│           └── build-jni-macos/
│               └── CMakeLists.txt      # macOS JNI (links pre-built static lib)
```

---

## Android

The Android build is handled automatically by Gradle via the NDK CMake integration.

### Requirements

- Android Studio (latest stable)
- Android NDK (installed via SDK Manager)
- CMake 3.22.1 (installed via SDK Manager)

### Build

```bash
# Full module build (includes native compilation)
./gradlew :ebook_reader:assembleDebug

# Or as part of the full app bundle
./gradlew :androidApp:bundleRelease
```

### How It Works

Gradle invokes `libs/ebook_reader/src/main/cpp/CMakeLists.txt` which:
1. Uses FetchContent to download dependencies (freetype, harfbuzz, fribidi, libunibreak, libpng, libjpeg-turbo)
2. Builds crengine-ng as a static library from `libs/crengine-ng/`
3. Links everything into `libcrengine_jni.so` (the JNI shared library)

The NDK provides zlib. All other dependencies are fetched from source.

### Supported ABIs

The default build targets all ABIs configured in `build.gradle.kts`. To restrict:

```kotlin
// In ebook_reader/build.gradle.kts
android {
    defaultConfig {
        ndk {
            abiFilters += listOf("arm64-v8a", "x86_64")
        }
    }
}
```

### Clean Native Build

```bash
# Remove cached CMake build artifacts
rm -rf libs/ebook_reader/.cxx
./gradlew :ebook_reader:assembleDebug
```

---

## macOS

Two-step process: first build the crengine-ng static library, then build the JNI shared library.

### Requirements

- Xcode Command Line Tools (`xcode-select --install`)
- Homebrew dependencies:
  ```bash
  brew install cmake freetype harfbuzz fribidi libunibreak libpng jpeg-turbo
  ```
- JDK 11+ (for JNI headers) — e.g., Temurin:
  ```bash
  brew install --cask temurin
  ```

### Step 1: Build crengine-ng Static Library

```bash
cd libs/ebook_reader/src/main/cpp

mkdir build-macos && cd build-macos

cmake ../../../../../crengine-ng \
    -DCMAKE_BUILD_TYPE=Release \
    -DCRE_BUILD_SHARED=OFF \
    -DCRE_BUILD_STATIC=ON \
    -DBUILD_TOOLS=OFF \
    -DENABLE_UNITTESTING=OFF \
    -DUSE_COLOR_BACKBUFFER=ON \
    -DUSE_GIF=ON \
    -DUSE_NANOSVG=ON \
    -DUSE_CHM=ON \
    -DUSE_ANTIWORD=ON \
    -DUSE_MD4C=ON \
    -DUSE_FONTCONFIG=OFF \
    -DWITH_LIBPNG=ON \
    -DWITH_LIBJPEG=ON \
    -DWITH_LIBWEBP=OFF \
    -DWITH_LIBJXL=OFF \
    -DWITH_FREETYPE=ON \
    -DWITH_HARFBUZZ=ON \
    -DWITH_FRIBIDI=ON \
    -DWITH_LIBUNIBREAK=ON \
    -DWITH_ZSTD=OFF \
    -DWITH_UTF8PROC=OFF

cmake --build . --parallel
```

This produces `build-macos/crengine/libcrengine-ng.a`.

> **libunibreak 7+ (current Homebrew)** no longer ships `linebreakdef.h` or exports
> `lb_init_break_context` / `lb_get_char_class`, which CREngine uses. Build against libunibreak
> 6.1 instead: the iOS build fetches it to `build-ios-arm64/_deps/libunibreak-src` (or clone
> `https://github.com/adah1972/libunibreak`, tag `libunibreak_6_1`). In Step 1 add
> `-DCMAKE_C_FLAGS="-I/opt/homebrew/include -I<unibreak>/src" -DCMAKE_CXX_FLAGS="<same>"`, and
> in Step 2 pass `-DUNIBREAK_SRC_DIR=<unibreak>` so it is compiled into the JNI library. CMake's
> `FindJNI` also needs a full JDK (`JAVA_HOME`); Android Studio's bundled JBR has no headers.

### Step 2: Build JNI Shared Library

```bash
cd libs/ebook_reader/src/main/cpp/build-jni-macos

mkdir build && cd build

cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build . --parallel
```

This produces `libcrengine_jni.dylib`.

### Step 3: Place the Library

Copy the output to the Compose Desktop resources directory:

```bash
# For Apple Silicon (arm64)
mkdir -p composeApp/src/jvmMain/resources/native/macos-arm64/
cp libs/ebook_reader/src/main/cpp/build-jni-macos/build/libcrengine_jni.dylib \
   composeApp/src/jvmMain/resources/native/macos-arm64/

# For Intel (x64)
mkdir -p composeApp/src/jvmMain/resources/native/macos-x64/
cp libcrengine_jni.dylib \
   composeApp/src/jvmMain/resources/native/macos-x64/
```

### One-Liner (Apple Silicon, Release)

```bash
cd libs/ebook_reader/src/main/cpp && \
  rm -rf build-macos && mkdir build-macos && cd build-macos && \
  cmake ../../../../../crengine-ng -DCMAKE_BUILD_TYPE=Release \
    -DCRE_BUILD_SHARED=OFF -DCRE_BUILD_STATIC=ON -DBUILD_TOOLS=OFF \
    -DENABLE_UNITTESTING=OFF -DUSE_COLOR_BACKBUFFER=ON -DUSE_FONTCONFIG=OFF \
    -DWITH_LIBPNG=ON -DWITH_LIBJPEG=ON -DWITH_FREETYPE=ON -DWITH_HARFBUZZ=ON \
    -DWITH_FRIBIDI=ON -DWITH_LIBUNIBREAK=ON -DWITH_LIBWEBP=OFF -DWITH_LIBJXL=OFF \
    -DWITH_ZSTD=OFF -DWITH_UTF8PROC=OFF && \
  cmake --build . --parallel && \
  cd ../build-jni-macos && rm -rf build && mkdir build && cd build && \
  cmake .. -DCMAKE_BUILD_TYPE=Release && \
  cmake --build . --parallel
```

---

## iOS (KMP — Kotlin Multiplatform)

The iOS build uses `CMakeLists-ios.txt` which fetches all dependencies from source (freetype, harfbuzz, fribidi, libunibreak, libpng, libjpeg-turbo), builds crengine-ng as a static library, and builds the C bridge (`libcrengine_bridge.a`) for Kotlin/Native cinterop.

### Requirements

- Xcode 15+
- CMake 3.22+ (`brew install cmake`)

### Build for iOS Device (arm64)

The build uses a wrapper `CMakeLists.txt` that includes `CMakeLists-ios.txt` with the correct paths. Run from the project root:

```bash
cd libs/ebook_reader/src/main/cpp

# Create wrapper source directory
rm -rf build-ios-arm64
mkdir -p build-ios-arm64/ios-src

cat > build-ios-arm64/ios-src/CMakeLists.txt << 'EOF'
cmake_minimum_required(VERSION 3.22.1)
project(crengine_ios LANGUAGES C CXX)
set(EBOOK_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../.." CACHE PATH "" FORCE)
set(CRENGINE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../crengine-ng" CACHE PATH "" FORCE)
include("${EBOOK_CPP_DIR}/CMakeLists-ios.txt")
EOF

# Configure
cmake -S build-ios-arm64/ios-src \
      -B build-ios-arm64 \
      -DCMAKE_SYSTEM_NAME=iOS \
      -DCMAKE_OSX_ARCHITECTURES=arm64 \
      -DCMAKE_OSX_DEPLOYMENT_TARGET=15.0 \
      -DCMAKE_BUILD_TYPE=Release \
      -Wno-dev

# Build
cmake --build build-ios-arm64 --parallel
```

This produces all required static libraries in `build-ios-arm64/`:
- `libcrengine_bridge.a` — C bridge with `cr_doc_*` / `cr_engine_*` functions
- `crengine-ng/crengine/libcrengine-ng.a` — core engine
- `libfribidi.a`, `libunibreak.a` — text layout
- `_deps/freetype-build/libfreetype.a` — font rendering
- `_deps/harfbuzz-build/libharfbuzz.a` — text shaping
- `_deps/libpng-build/libpng16.a` — PNG support
- `_deps/libjpeg-turbo-build/libjpeg.a` — JPEG support

### Build for iOS Simulator (arm64, Apple Silicon)

```bash
cd libs/ebook_reader/src/main/cpp

mkdir -p build-ios-sim-arm64/ios-src

cat > build-ios-sim-arm64/ios-src/CMakeLists.txt << 'EOF'
cmake_minimum_required(VERSION 3.22.1)
project(crengine_ios LANGUAGES C CXX)
set(EBOOK_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../.." CACHE PATH "" FORCE)
set(CRENGINE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../crengine-ng" CACHE PATH "" FORCE)
include("${EBOOK_CPP_DIR}/CMakeLists-ios.txt")
EOF

cmake -S build-ios-sim-arm64/ios-src \
      -B build-ios-sim-arm64 \
      -DCMAKE_SYSTEM_NAME=iOS \
      -DCMAKE_OSX_ARCHITECTURES=arm64 \
      -DCMAKE_OSX_SYSROOT=iphonesimulator \
      -DCMAKE_OSX_DEPLOYMENT_TARGET=15.0 \
      -DCMAKE_BUILD_TYPE=Release \
      -Wno-dev

cmake --build build-ios-sim-arm64 --parallel
```

### How It Links into KMP

The `composeApp/build.gradle.kts` references the pre-built libraries via `linkerOpts`:

```kotlin
val crengineLibDir = "$rootDir/libs/ebook_reader/src/main/cpp/build-ios-arm64"
iosTarget.binaries.all {
    linkerOpts("-L$crengineLibDir/crengine-ng/crengine")
    linkerOpts("-L$crengineLibDir")
    linkerOpts("-lcrengine_bridge")
    linkerOpts("-lcrengine-ng")
    linkerOpts("-L$crengineLibDir/_deps/freetype-build", "-lfreetype")
    linkerOpts("-L$crengineLibDir/_deps/harfbuzz-build", "-lharfbuzz")
    linkerOpts("-L$crengineLibDir/_deps/libpng-build", "-lpng16")
    linkerOpts("-L$crengineLibDir/_deps/libjpeg-turbo-build", "-ljpeg")
    linkerOpts("-lfribidi", "-lunibreak", "-lz", "-lc++")
    linkerOpts("-framework", "CoreFoundation", "-framework", "CoreText")
}
```

The cinterop def file at `composeApp/cinterop/crengine/crengine.def` generates Kotlin bindings from `cr_bridge.h`.

### Important

You must build the native libraries **before** running the KMP iOS build (Gradle or Xcode). If you see undefined symbol errors like `_cr_doc_open` or `_cr_engine_init`, it means `libcrengine_bridge.a` is missing — re-run the CMake build above.

### Clean Rebuild

```bash
cd libs/ebook_reader/src/main/cpp
rm -rf build-ios-arm64
# Then re-run the configure + build steps above
```

---

## Troubleshooting

### CMake can't find crengine-ng

Ensure the submodule is initialized:
```bash
git submodule update --init libs/crengine-ng
```

### Android build fails with missing headers

Clean the CMake cache and rebuild:
```bash
rm -rf libs/ebook_reader/.cxx
./gradlew :ebook_reader:assembleDebug
```

### macOS: "library not found" for fribidi/harfbuzz

Install via Homebrew:
```bash
brew install fribidi harfbuzz freetype
```

### iOS: Undefined symbols (`_cr_doc_*`, `_cr_engine_*`)

This means `libcrengine_bridge.a` is missing or wasn't built. Run the iOS CMake build:
```bash
cd libs/ebook_reader/src/main/cpp
rm -rf build-ios-arm64
# Follow the iOS build steps in the section above
```

Verify the library exists after building:
```bash
ls libs/ebook_reader/src/main/cpp/build-ios-arm64/libcrengine_bridge.a
```

### iOS: Undefined symbols for dependencies (freetype, harfbuzz, etc.)

Make sure all dependency static libraries are present in `build-ios-arm64/`:
```
libcrengine_bridge.a, crengine-ng/crengine/libcrengine-ng.a,
libfribidi.a, libunibreak.a,
_deps/freetype-build/libfreetype.a, _deps/harfbuzz-build/libharfbuzz.a,
_deps/libpng-build/libpng16.a, _deps/libjpeg-turbo-build/libjpeg.a
```
If any are missing, clean and re-run the full CMake build.

---

## CMake Options Reference

| Option | Default | Description |
|--------|---------|-------------|
| `CRE_BUILD_SHARED` | ON | Build shared library (.so/.dylib) |
| `CRE_BUILD_STATIC` | ON | Build static library (.a) |
| `BUILD_TOOLS` | ON | Build command-line tools |
| `ENABLE_UNITTESTING` | OFF | Build unit tests |
| `USE_COLOR_BACKBUFFER` | ON | Color rendering |
| `USE_GIF` | ON | GIF image support |
| `USE_NANOSVG` | ON | SVG support |
| `USE_CHM` | ON | CHM format support |
| `USE_ANTIWORD` | ON | DOC format via antiword |
| `USE_MD4C` | ON | Markdown support |
| `USE_FONTCONFIG` | OFF | Fontconfig (Linux desktop only) |
| `USE_LOCALE_DATA` | ON | Unicode locale data |
| `WITH_LIBPNG` | ON | PNG support |
| `WITH_LIBJPEG` | ON | JPEG support |
| `WITH_LIBWEBP` | OFF | WebP support |
| `WITH_LIBJXL` | OFF | JPEG XL support |
| `WITH_FREETYPE` | ON | FreeType font rendering |
| `WITH_HARFBUZZ` | ON | HarfBuzz text shaping |
| `WITH_FRIBIDI` | ON | Bidi text support |
| `WITH_LIBUNIBREAK` | ON | Unicode line breaking |
| `WITH_ZSTD` | OFF | Zstandard compression |
| `WITH_UTF8PROC` | OFF | UTF-8 processing |
| `OFFLINE_BUILD_MODE` | OFF | Skip FetchContent (use pre-provided deps) |

## License

CREngine-NG is licensed under GPL-2.0. See [LICENSE](./LICENSE).
