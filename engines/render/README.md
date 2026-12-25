# manito-render

Offline (headless) frame renderer on top of vk_canvas_engine: draws records into RGBA frames, with an X11 surface fallback for drivers without VK_EXT_headless_surface.

Part of Manito. Public headers live under `include/manito/render/`; that layout is
stable. License: AGPL-3.0-or-later (see SPDX headers; no LICENSE file exists in
the Manito repo yet, add one here when the repo is split).

## Targets

- `manito_render (alias manito::render)`: static library
- `render_probe, render_blend_probe`: probe executables (render_blend_probe is a ctest test)

## Dependencies

framework/vk_canvas (vk_canvas_engine, Vulkan), slangc to compile shaders into <build>/assets/shaders, optional X11.

## Building

Inside the Manito monorepo the top-level CMakeLists adds this engine. It also
builds alone:

```
cmake -S engines/render -B /tmp/build-render -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build /tmp/build-render -j6
ctest --test-dir /tmp/build-render
```

Cache variables: MANITO_FRAMEWORK_DIR (vk_canvas), VK_CANVAS_DIR (optional direct override).
Defaults assume the monorepo layout (`engines/` beside `framework/`). As a
submodule, pass them explicitly.

## Tests (engine-local, in `tests/`)

- `render_blend_probe`
