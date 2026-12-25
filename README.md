SPLIT LAYOUT (T30 division into three independent repositories, siblings of each other):

| old path (monorepo interactiveMap)                | new location                                   |
|---------------------------------------------------|------------------------------------------------|
| CMakeLists.txt, src/, assets/fonts/, data/raw/, packaging/ | src-interactive-map (same paths) |
| tests/                                            | test-interactive-map (same path; root CMakeLists.txt builds everything and registers all 6 tests) |
| README.md, PLAN.md, Equal-Earth-Outline.svg, docs/, data/PROVENANCE.md | doc-interactive-map (same paths) |
| ../Vk_Canvas_Lb_LAW, ../vulkan_font_engine, ../vk_compute (siblings) | ../src-vulkan-canvas-engine, ../src-vulkan-font-engine, ../src-vulkan-compute-engine (VK_CANVAS_DIR, FONT_ENGINE_DIR, VKC_DIR still override; no submodules, the original had none) |

Pinned map data (data/raw: Natural Earth geojson + 29 World Bank json, 2.4 MB) stays in src_ because the app reads it at run time; nothing is downloaded and no tiles exist.
Build and test: `cmake -S test-interactive-map -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug && cmake --build build && ctest --test-dir build`.
The rest of this file is the original text (it still names the old paths).

# Equal Earth Atlas

A native C++ world map in the Equal Earth projection. Every country is drawn at
its true relative area. Click one country to inspect 29 indicators from the
World Bank; Ctrl+click a second to compare them side by side.

![Equal Earth Atlas](docs/screenshot.png)

No web view, no backend, no runtime network. Geometry, indicators and the font
are pinned files in this repository (see `data/PROVENANCE.md`).

## Build

Requirements: a C++17 compiler, CMake ≥ 3.22, Ninja, Vulkan, Wayland
(`wayland-client`, `wayland-cursor`, `xkbcommon`, `wayland-protocols`), and
`slangc` from the Vulkan SDK (or distribution package).

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/interactive_map
```

The framework is built by the same CMake project from the SHARED checkouts that sit next to
this folder: `../Vk_Canvas_Lb_LAW`, `../vulkan_font_engine` (and `../vk_compute`, unused here); see "Framework
checkouts" below. `FileAssetReader` resolves assets relative to the executable, so the binary must stay at the
build root next to `assets/`.

### Install as a package (Arch Linux)

```sh
cd packaging/arch && makepkg -f      # builds equal-earth-atlas-*.pkg.tar.zst
sudo pacman -U equal-earth-atlas-*.pkg.tar.zst
```

Then start "Equal Earth Atlas" from the application menu.

### Framework checkouts

There is one copy of each first-party library for ALL the apps, in the folder that holds this one:

```
<parent>/Vk_Canvas_Lb_LAW      https://github.com/minervarr/Vk_Canvas_Lb_LAW
<parent>/vulkan_font_engine    https://github.com/minervarr/vulkan_font_engine
<parent>/vk_compute            (local, optional)
```

CMake finds them by default; override with `-DVK_CANVAS_DIR=... -DFONT_ENGINE_DIR=...`. There is no per-app copy
(the old `libs_minervarr/` checkouts were removed).

## Controls

| Input | Action |
|---|---|
| Click a country | Select it as A (amber) |
| Ctrl+click | Add/replace B (blue); on A or B, clears that slot |
| Click empty ocean | Clear A |
| Hover | Outline + name tooltip |
| Wheel | Zoom about the cursor (1×–40×) |
| Wheel over the panel | Scroll the indicator table (3 rows per notch) |
| Drag | Pan |
| `R` | Reset zoom and pan |
| `Ctrl+C` | Copy `interactive_map --select FRA,DEU` to the clipboard |
| `Esc` | Quit |

Selection can also be set at launch:

```sh
./build/interactive_map --select FRA,DEU
```

## Data

- **Geometry:** Natural Earth 110m `admin_0_countries` v5.1.2, public domain.
  177 features, 289 rings, 10,365 unique vertices.
- **Indicators:** World Bank Open Data, 29 series, latest non-null value per
  economy (`mrnev=1`), snapshot 2026-11-20, CC BY 4.0. Coverage is 93/177
  (central government debt) to 170/177 (population).
- **Font:** Inter v4.0, SIL Open Font License 1.1.

Each value carries its observation year. Seven countries have no World Bank
series at all (Antarctica, French Southern and Antarctic Lands, Northern Cyprus,
Western Sahara, Falkland Islands, Somaliland, Taiwan); their population and GDP
come from Natural Earth and are marked `*`. A missing value is shown as `-`,
never as zero.

The panel's **area** is the area of the polygon Natural Earth draws, which
attaches overseas territories to the sovereign (France includes French Guiana).
World Bank `AG.LND.TOTL.K2` is a different quantity; both are shown, not equated.

## Verification

Development runs headless, through the engine's `HeadlessSurfaceProvider`; no
window is opened.

```sh
cd build
./m1_fill_probe            # concave fill, hole, shared-border colour, borders
./m2_map_probe             # the real map at the SVG calibration, tile pressure
./m3_interaction_probe     # hit-tests, zoom-about-cursor, pan clamp, colours
./m4_panel_probe           # joins, fallbacks, formatting, panel, tooltip, scroll clip
./text_probe               # raster text at 11/16/24/48 px
./interactive_map --headless --select FRA,DEU --out panel.ppm
./interactive_map --headless --no-ui --svg-view --size 1224x792 --out map.ppm
```

Each probe writes a PPM in the working directory and exits non-zero on a failed
assertion. Convert with `magick out.ppm out.png`.

`--headless` renders through the same swapchain, shaders, canvas and draw calls
as the window. The window path was also driven end-to-end under a nested
headless Sway with an injected virtual pointer and keyboard: hover, click,
Ctrl+click, panel wheel scrolling, map zoom, drag-pan, `R`, `Ctrl+C` and a
scale-2 output. Coordinates and results are in `docs/E2E.md`; the screenshots
are in `docs/verify/`.

## Architecture

```
src/
  main.cc        argument parsing, Wayland/headless hosts, input, frame assembly
  app.cc/hh      Equal Earth → screen camera, projection, hit-test, tile check
  world.cc/hh    GeoJSON → Country/Polygon/Ring, polygon area
  data.cc/hh     World Bank files → per-country Value table, NE fallbacks
  indicators.*   the 29 series: code, label, unit, decimals
  format.*       compact/fixed/signed formatting, one place
  ui.cc/hh       right-hand panel and hover tooltip
  json.cc/hh     minimal JSON reader
  geo.hh         Equal Earth forward projection
tests/           core_cpu_test (no GPU) and headless probes (m1–m4, text)
```

Run everything with `ctest --test-dir build` (the GPU probes skip themselves
when headless Vulkan is unavailable).

Rendering order: winding fills (`Canvas::fillPolygons`, one call per country so
holes such as Lesotho's stay empty) → borders and UI chrome in
`frontShapeVerts` → raster text quads. Borders and panel must be in the front
SDF layer because the winding fill pass draws over ordinary SDF primitives.

## Known limitations

- 110m geometry only: small islands and detailed coastlines are simplified.
- The panel is a fixed 400 px column. Its 29-row table scrolls when the window
  is shorter than roughly 720 px; the country/comparison header and the source
  footer stay fixed. There is no horizontal scrolling and no scrollbar drag.
- HiDPI: pointer and wheel coordinates are converted from Wayland's logical
  units to buffer pixels with the window's integer `buffer_scale()`. Scale 2
  was exercised end-to-end on a nested output (`docs/E2E.md`); fractional
  scaling and a physical HiDPI monitor were not available.
- UI text has fixed pixel sizes (10–24 px), not a system font scale.
- Android is out of scope for v1; the engine is portable but the host is
  Wayland-only.
- No projection switcher, search, labels-on-map or animations in v1.

## Rendering cost

Frames are drawn on demand: the app sleeps in `poll()` until input, a resize
or the end of the "Copied" toast, and draws nothing while idle (0 CPU ticks
over 3 s). Panning and zooming apply instantly, one frame per input event. On
this machine (Intel UHD, 1280x800) an unchanged frame costs about 2 ms and a
frame whose view changed (zoom oscillation, whole world visible) about 56 ms.
