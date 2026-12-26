# manito

SPLIT LAYOUT (T30 division into three independent repositories, siblings of each other):

| old path (monorepo Manito)                        | new location                                   |
|---------------------------------------------------|------------------------------------------------|
| CMakeLists.txt, scenes/, engines/*/{include,src,CMakeLists.txt} | src_Manito (same paths) |
| cli/ (the `manito` command line), packaging/ | test_Manito/cli, test_Manito/packaging (refactor 2026-12-26: developer tool) |
| framework/archive_engine (submodule)              | removed 2026-12-26 (unused by the build) |
| framework/app_shell (submodule, unused by build)  | removed; it now lives in src_VkCanvasLbLaw/app_shell |
| engines/*/tests/, engines/*/dev/size/, tests/     | test_Manito (same paths; root CMakeLists.txt builds everything and registers all tests) |
| README.md, ROADMAP.tex, REFACTOR_ROADMAP.tex, docs/, engines/*/README.md | doc_Manito (same paths) |
| Vk_Canvas_Lb_LAW / vulkan_font_engine / vk_compute siblings | ../src_VkCanvasLbLaw / ../src_VulkanFontEngine / ../src_VkCompute (variables VK_CANVAS_DIR, FONT_ENGINE_DIR, VKC_DIR still override) |

The `manito` executable is now built by test_Manito (target `manito`, build/manito). See src_Manito/ESSENCE.tex for the boundary.

Build and test: `cmake -S test_Manito -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug && cmake --build build && ctest --test-dir build`.
The rest of this file is the original text.

# manito
