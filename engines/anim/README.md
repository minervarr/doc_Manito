# manito-anim

Pure-logic animation core: timeline, rate functions and tweens. No GPU, no external libraries.

Part of Manito. Public headers live under `include/manito/anim/`; that layout is
stable. License: AGPL-3.0-or-later (see SPDX headers; no LICENSE file exists in
the Manito repo yet, add one here when the repo is split).

## Targets

- `manito_anim (alias manito::anim)`: static library

## Dependencies

C++17 standard library only.

## Building

Inside the Manito monorepo the top-level CMakeLists adds this engine. It also
builds alone:

```
cmake -S engines/anim -B /tmp/build-anim -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build /tmp/build-anim -j6
ctest --test-dir /tmp/build-anim
```

Cache variables: MANITO_ENGINES_DIR, MANITO_FRAMEWORK_DIR (neither is actually used by this engine).
Defaults assume the monorepo layout (`engines/` beside `framework/`). As a
submodule, pass them explicitly.

## Tests (engine-local, in `tests/`)

- `anim_rate_test`
- `anim_timeline_test`
- `anim_tween_test`
