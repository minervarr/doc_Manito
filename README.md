# manito

SPLIT LAYOUT (T30 division into three independent repositories, siblings of each other):

| old path (monorepo Manito)                        | new location                                   |
|---------------------------------------------------|------------------------------------------------|
| CMakeLists.txt, cli/, scenes/, engines/*/{include,src,CMakeLists.txt}, packaging/ | src-manito (same paths) |
| framework/archive_engine (submodule)              | src-manito/framework/archive_engine -> https://github.com/minervarr/src-archive-engine.git |
| framework/app_shell (submodule, unused by build)  | removed; it now lives in src-vulkan-canvas-engine/app_shell |
| engines/*/tests/, engines/*/dev/size/, tests/     | test-manito (same paths; root CMakeLists.txt builds everything and registers all tests) |
| README.md, ROADMAP.tex, REFACTOR_ROADMAP.tex, docs/, engines/*/README.md | doc-manito (same paths) |
| Vk_Canvas_Lb_LAW / vulkan_font_engine / vk_compute siblings | ../src-vulkan-canvas-engine / ../src-vulkan-font-engine / ../src-vulkan-compute-engine (variables VK_CANVAS_DIR, FONT_ENGINE_DIR, VKC_DIR still override) |

Build and test: `cmake -S test-manito -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug && cmake --build build && ctest --test-dir build`.
The rest of this file is the original text.

# manito
