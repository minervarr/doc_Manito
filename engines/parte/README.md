# manito-parte

Resumable, mergeable intermediate part files (.manitoparte): lossless RGBA8 frames (zlib), SHA-256 per frame, manifest with scene hash, settings, versions and GPU fingerprint. See docs/parte.tex in the Manito repo.

Part of Manito. Public headers live under `include/manito/parte/`; that layout is
stable. License: AGPL-3.0-or-later (see SPDX headers; no LICENSE file exists in
the Manito repo yet, add one here when the repo is split).

## Targets

- `manito_parte (alias manito::parte)`: static library
- `parte_cmp`: pixel comparison tool for two part files

## Dependencies

engines/render, the scenes library (top-level scenes/, target manito_scenes, which pulls engines/scene and engines/tex), zlib, framework/vk_canvas.

## Building

Inside the Manito monorepo the top-level CMakeLists adds this engine. It also
builds alone:

```
cmake -S engines/parte -B /tmp/build-parte -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build /tmp/build-parte -j6
ctest --test-dir /tmp/build-parte
```

Cache variables: MANITO_ENGINES_DIR (render, scene, tex...), MANITO_SCENES_DIR (the scenes library, default ../../scenes), MANITO_FRAMEWORK_DIR.
Defaults assume the monorepo layout (`engines/` beside `framework/`). As a
submodule, pass them explicitly.

## Tests (engine-local, in `tests/`)

- `parte_format_test`
- `parte_join_test`
- `parte_resume_test`
- `parte_reject_test`
