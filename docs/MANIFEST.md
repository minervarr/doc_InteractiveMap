# docs/MANIFEST

Derived artifacts kept because the README references them by path.

## screenshot.png

![source](screenshot.png)

- Command: `build-release/m4_panel_probe` (working directory `/tmp/opencode/final_shot`)
- Inputs: `data/raw/ne_110m_admin_0_countries.geojson`,
  `data/raw/wb_*.json`, `assets/fonts/InterVariable.ttf`
- Renderer: `HeadlessSurfaceProvider`, 1280×800, one frame, SDR sRGB swapchain
- Tool: project build 2026-11-21, engine commit as vendored under
  `libs_minervarr/Vk_Canvas_Lb_LAW` (now `libs_minervarr/_old/`; current framework: `libs_minervarr/vk_canvas`)
- Source hashes: `data/PROVENANCE.md`
- The image was copied from `/tmp/opencode/final_shot/m4_panel.png` unchanged.

Regenerate with:

```sh
cmake --build build-release
cd /tmp && /path/to/build-release/m4_panel_probe
magick m4_panel.ppm screenshot.png
```

## verify/*.png

Raw `grim` captures from the end-to-end interaction run documented in
`E2E.md`. They are kept because the nested compositor + injected-input setup is
expensive to rebuild and the result is not deterministic from a unit test.

- Command: `grim` against nested `sway 1.12`, `WLR_BACKENDS=headless`, with a
  wlr virtual pointer/keyboard; app driven with real click, wheel, drag and key
  events.
- Inputs: the same pinned data/font as `screenshot.png`; Release build.
- `scale1-hover.png`, `scale1-compare.png`: 1280×800 buffer, output scale 1.
- `scale1-scroll640.png`: same app resized to a 1280×640 output, table at max
  scroll.
- `scale2-compare.png`: 1280×800 logical output at scale 2, i.e. a 2560×1600
  buffer; the click coordinates were logical (538,223) and (557,216).
- Images were copied unchanged from `/tmp/opencode/e2e/final/`.
