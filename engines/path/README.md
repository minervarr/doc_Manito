# manito-path

Bezier path type and builders, partial paths, flattening and an SVG path parser. No GPU.

Part of Manito. Public headers live under `include/manito/path/`; that layout is
stable. License: AGPL-3.0-or-later (see SPDX headers; no LICENSE file exists in
the Manito repo yet, add one here when the repo is split).

## Targets

- `manito_path (alias manito::path)`: static library

## Dependencies

C++17 standard library only.

## Building

Inside the Manito monorepo the top-level CMakeLists adds this engine. It also
builds alone:

```
cmake -S engines/path -B /tmp/build-path -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build /tmp/build-path -j6
ctest --test-dir /tmp/build-path
```

Cache variables: MANITO_ENGINES_DIR, MANITO_FRAMEWORK_DIR (neither is actually used by this engine).
Defaults assume the monorepo layout (`engines/` beside `framework/`). As a
submodule, pass them explicitly.

## Tests (engine-local, in `tests/`)

- `path_path_test`
- `path_svg_path_test`
