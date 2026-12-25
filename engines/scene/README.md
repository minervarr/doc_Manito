# manito-scene

Mobjects, camera, Manim-style animations and the Canvas renderer. CPU only: it emits draw records and never touches Vulkan.

Part of Manito. Public headers live under `include/manito/scene/`; that layout is
stable. License: AGPL-3.0-or-later (see SPDX headers; no LICENSE file exists in
the Manito repo yet, add one here when the repo is split).

## Targets

- `manito_scene (alias manito::scene)`: static library

## Dependencies

engines/anim, engines/path, framework/vk_canvas (target vk_canvas_draw).

## Building

Inside the Manito monorepo the top-level CMakeLists adds this engine. It also
builds alone:

```
cmake -S engines/scene -B /tmp/build-scene -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build /tmp/build-scene -j6
ctest --test-dir /tmp/build-scene
```

Cache variables: MANITO_ENGINES_DIR (anim, path), MANITO_FRAMEWORK_DIR (vk_canvas), VK_CANVAS_DIR (optional direct override).
Defaults assume the monorepo layout (`engines/` beside `framework/`). As a
submodule, pass them explicitly.

## Tests (engine-local, in `tests/`)

- `scene_scene_test`
