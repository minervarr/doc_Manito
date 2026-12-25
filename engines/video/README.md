# manito-video

Quality presets and the ffmpeg rawvideo pipe (HEVC NVENC by default, x265 and x264 fallbacks, lossless master).

Part of Manito. Public headers live under `include/manito/video/`; that layout is
stable. License: AGPL-3.0-or-later (see SPDX headers; no LICENSE file exists in
the Manito repo yet, add one here when the repo is split).

## Targets

- `manito_video (alias manito::video)`: static library

## Dependencies

C++17 standard library. At run time the ffmpeg program (NVENC test needs an NVIDIA GPU and skips otherwise).

## Building

Inside the Manito monorepo the top-level CMakeLists adds this engine. It also
builds alone:

```
cmake -S engines/video -B /tmp/build-video -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build /tmp/build-video -j6
ctest --test-dir /tmp/build-video
```

Cache variables: MANITO_ENGINES_DIR, MANITO_FRAMEWORK_DIR (neither is actually used by this engine).
Defaults assume the monorepo layout (`engines/` beside `framework/`). As a
submodule, pass them explicitly.

## Tests (engine-local, in `tests/`)

- `video_video_test`
- `video_nvenc_test`
