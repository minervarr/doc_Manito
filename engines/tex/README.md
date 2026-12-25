# manito-tex

Text (outlines from the font engine's `font_core` through a per-face `vfe::OutlineCache`, HarfBuzz shaping when found) and MathTex (external latex and dvisvgm) converted to path pieces. No Vulkan.

Part of Manito. Public headers live under `include/manito/tex/`; that layout is
stable. License: AGPL-3.0-or-later (see SPDX headers; no LICENSE file exists in
the Manito repo yet, add one here when the repo is split).

## Targets

- `manito_tex (alias manito::tex)`: static library

## Dependencies

engines/path, the font engine (`framework/vulkan_font_engine`, only `font_core`, which builds its own FreeType), optional HarfBuzz (pkg-config). Default font: see `docs/fonts.tex` (`MANITO_FONT` overrides). At run time MathTex needs the latex and dvisvgm programs.

## Building

Inside the Manito monorepo the top-level CMakeLists adds this engine. It also
builds alone:

```
cmake -S engines/tex -B /tmp/build-tex -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build /tmp/build-tex -j6
ctest --test-dir /tmp/build-tex
```

Cache variables: MANITO_ENGINES_DIR (path), MANITO_FRAMEWORK_DIR, FONT_ENGINE_DIR.
Defaults assume the monorepo layout (`engines/` beside `framework/`). As a
submodule, pass them explicitly.

## Tests (engine-local, in `tests/`)

- `tex_svg_doc_test`
- `tex_text_test`
- `tex_font_select_test`
- `tex_mathtex_test`
