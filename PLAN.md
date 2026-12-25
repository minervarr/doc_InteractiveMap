# Equal Earth Atlas — plan, findings, decisions

Status: implemented 2026-11-21; milestones M0–M7 complete, all headless probes
pass in Debug and Release. This document is the source of truth for the build.
If context is lost, read this first; `README.md` is the user-facing summary.

---

## 1. Goal

A native C++ desktop app that renders a world map in the **Equal Earth** equal-area
projection, where clicking a country highlights it and **Ctrl+click** adds a second
country for side-by-side comparison, with as much per-country data as can be
sourced from official/public datasets.

One screen. No backend. No web view. No Rust, no FFI.

---

## 2. Scope

### v1 (agreed unless contradicted)

- World map, Equal Earth, true relative areas.
- Hover: country outline + name.
- Click: select country A. Click again elsewhere: replace A.
- Ctrl+click: set/replace country B (the comparison country). Ctrl+click on a
  selected country clears it.
- Two-country comparison panel: same indicator rows for A and B, delta column.
- Per-country panel: name, ISO3, continent/subregion, area, population, GDP,
  GDP per capita, density, and the rest of the indicator set (section 7).
- Zoom (wheel, about the cursor) and pan (drag). Resize re-fits.
- Bundled data snapshot. No network at runtime.
- Shareable state via CLI: `interactive_map --select FRA,DEU` and a "copy
  selection" action that copies that command. (Native app: no URLs.)

### Explicitly not v1

- Android (assumed; confirm).
- Projection switcher (Eckert IV / Mollweide / Hammer / Robinson). The projection
  is a function pointer from day one so this is a later drop-in.
- Distortion ledger (Mercator area ÷ true area), population-weighted distortion,
  scatter plots. Design keeps room for it; not built.
- Search field, keyboard navigation, animations, themes, localisation UI
  (NE ships names in 40+ languages, but v1 shows English).

---

## 3. Decisions log

| # | Decision | Why |
|---|----------|-----|
| D1 | Pure C++, no Rust, no FFI | User requirement; the engine has no C ABI. |
| D2 | Build against `libs_minervarr/Vk_Canvas_Lb_LAW/core` + `platform/linux` | Verified; `App_shell` expects a different revision (`core/{base,input,layout,draw,gpu}` does not exist here). |
| D3 | Add `Canvas::polygon()` to the vendored canvas | No filled-polygon API exists; fills are nonzero-winding line records. Additive, ~35 lines. |
| D4 | Add `Canvas::useFrontShapes()` | Borders and UI must draw **after** winding fills; `frontShapeVerts` is the only layer above them. Additive, ~25 lines. |
| D5 | Geometry from Natural Earth 110m, not the supplied SVG | The SVG has no country identity and ~4× the renderer's curve budget. |
| D6 | Data from World Bank API, pinned snapshot | Official, keyless, CC BY 4.0, ~170 countries per indicator. |
| D7 | No runtime network | Reproducible, demo-safe; refresh is an explicit data step. |
| D8 | No triangulation / tessellator | The winding fill handles concavity, islands and holes directly. |
| D9 | Fonts via MSDF quads (engine path) | Text is a separate vertex buffer drawn last, so it never XORs the map. |
| D10 | App at repo root, libs compiled via `add_subdirectory` | Keeps the engine pristine except D3/D4/D11. |
| D11 | Fix the winding colour rule in `coverage.slang` | Adjacent countries share edges; "nearest crossing" is order-dependent and mis-colours whole regions. Choose the nearest crossing whose sign matches `totalWinding`. |
| D12 | UI text via `RasterFont`, not `MsdfFont` | The MSDF bake of InterVariable produces channel-conflict wedges in `t`/`i`/`r`/`G` cells, rendered as black blobs. Per-size rasterization is the engine's tested text path and needs no disk cache (57 ms for 4,560 cells). |
| D13 | Pin Inter v4.0, OFL 1.1 | The panel needs a compact UI face; Inter is the documented default. Pinned by tag commit and SHA-256 in `data/PROVENANCE.md`. |
| D14 | Panel always visible; map fitted to its left | The data is the point of the app, not a modal. `Camera::set_window` fits the projection into `width - 432 px`; the panel overlays nothing. |
| D15 | Raise `MAX_WINDING_PER_TILE` 256 → 1024 | The map fitted beside the panel concentrates 110m edges: 681 curves in one tile at 800×500, 363 at 1024×700. The 256 cap silently dropped edges (holes). 1024 covers every tested size with headroom; memory at 1080p is ~33 MB, allocated lazily. The SDF tile cap stays 256. Propagated to `curve_rasterizer.hh` and `tools/coverage_test` so every consumer of the shared shaders allocates the same stride. |
| D16 | Add read-only `WaylandWindow::buffer_scale()` | Fifth engine edit, recorded under §9.3 before making it. Wayland delivers pointer/wheel positions in logical surface units while the renderer and Canvas draw in buffer pixels (logical × integer scale); the app cannot convert without the window's scale, and `scale_` is private. One inline getter, no behaviour change. All conversion stays in the app (`buffer_coord()`), so other engine consumers are unaffected. |
| D17 | Scroll the panel table, not the whole panel | At <720 px window height the 29 rows cannot fit. Scrolling only the rows keeps the country/comparison header and provenance footer visible, and uses the engine's existing clip (text quads and SDF rects both honor it, tile-granular). Wheel over the panel moves 3 rows per notch; a scrollbar appears only when the table overflows. No new engine primitive. |

---

## 4. Repository layout

```
interactiveMap/
├── PLAN.md                  ← this file
├── README.md                build, controls, verification, limitations
├── CMakeLists.txt
├── src/
│   ├── main.cc              args, Wayland/headless hosts, input, frame assembly
│   ├── app.hh / app.cc      camera, projection, hit-test, borders, tile check
│   ├── geo.hh               Equal Earth forward projection
│   ├── world.hh / world.cc  Country/Polygon/Ring model, GeoJSON load, area
│   ├── data.hh / data.cc    WB join, per-country Value table, NE fallbacks
│   ├── indicators.hh / .cc  the 29 series (code, label, unit, decimals)
│   ├── json.hh / json.cc    minimal JSON reader (no dependency)
│   ├── ui.hh / ui.cc        right panel, comparison table, tooltip
│   ├── format.hh / format.cc compact/fixed/signed formatting
│   └── image_io.hh          PPM writer for headless output
├── tests/                   headless probes: m1_fill, m2_map, m3_interaction,
│                            m4_panel, text_probe
├── data/
│   ├── raw/                 pinned downloads — never edited
│   └── PROVENANCE.md        URLs, dates, licences, SHA-256
├── assets/
│   └── fonts/               InterVariable.ttf + OFL licence
├── docs/                    screenshot.png + MANIFEST.md
└── libs_minervarr/          vendored engine (do not restructure)
```

Build output: `build/interactive_map`, with `build/assets/` beside it
(`FileAssetReader` resolves `<exe_dir>/assets/` via `/proc/self/exe`).

---

## 5. Engine facts (verified by reading the code)

Files under `libs_minervarr/Vk_Canvas_Lb_LAW/`.

### 5.1 Rendering model

- Overlay curve record = **20 floats (80 B)**. Line record:
  `rec[0]=6` (line), `rec[1..4]=x0,y0,x1,y1`, `rec[9..12]=RGBA`,
  `rec[13]=0`, `rec[14..17]=bbox`. Capsule: `rec[0]=3`, `rec[13]=radius`.
- The coverage compute shader walks curves per 16×16 tile. For each pixel it
  counts signed crossings to the right: **`totalWinding != 0` → filled**
  (nonzero winding, not even-odd).
  - Consequence: overlapping rings union instead of cancelling.
  - Consequence: holes require the inner ring wound opposite. Verified in NE:
    South Africa's outer ring is CW, its Lesotho hole is CCW.
  - The current colour rule is "colour of the crossing nearest to the pixel's
    right" (`coverage.slang`, pass 2). **This is wrong for shared borders:** a
    shared border produces two coincident crossings with opposite signs, so the
    first emitted country wins the tie and the whole side of a country whose
    nearest right crossing is that border takes the neighbour's colour.
    Simulated in Python: with B emitted before A, a pixel inside A reads B;
    emitting A first hides the bug. Order must not decide colour.
  - **Fix (D11):** take the nearest crossing whose sign matches `totalWinding`.
    That is the exit crossing of the region containing the pixel. Verified
    equivalent for glyphs (text unaffected) and for the Lesotho hole.
- Curves beyond the per-tile cap are **silently dropped** (`min(..., cap)`).
  `MAX_CURVES = 32768`, `TILE_SIZE = 16`. SDF records keep
  `MAX_CURVES_PER_TILE = 256`; winding records use `MAX_WINDING_PER_TILE = 1024`
  (D15). The SDF shape pass (`frontShapeVerts`) is a plain triangle pipeline,
  not tiled, so borders/panel have no per-tile cap.
- SDF strokes (capsules) are composited **before** winding fills inside the
  shader, so a border drawn as a capsule in the normal curve buffer is hidden
  under the country fill.

### 5.2 Composite order (`Renderer::draw`, `core/renderer.hh`)

1. camera frame
2. background image quads
3. `shapeVerts` (SDF primitives — *behind* everything else)
4. `overlay_curves` (winding fills + inline SDF capsules)
5. foreground image quads
6. `frontShapeVerts` (SDF primitives — **above** fills)
7. MSDF text quads

So: fills → buffer 4; borders, panels, chips → buffer 6; all text → buffer 7.

`Canvas::triangle()` uses the SDF path only when `shapes_` is set
(`Canvas::useShapes`); by default `shapes_ == nullptr` and it emits winding
records. The app will not call `useShapes` for the map.

### 5.3 Capacity facts

- Frame serialization: two frames in flight, **except** when `overlay_curves` is
  non-empty (the compute rasterizer is single-buffered). The map always has
  curves → every frame serializes. Budget accordingly.
- Overlay curve record: 80 B. NE 110m: **10,654 vertices / 289 rings**
  → ~0.85 MB of fill records per frame.
- Front shape vertex = 14 floats; quad = 6 verts = 336 B. Stroking all 10,654
  border segments = **~3.6 MB/frame**. Cache this buffer; rebuild only on
  camera/selection change.
- Per-frame CPU copy ≈ 4.5 MB ≈ well under 1 ms; GPU vertex load negligible.

### 5.4 Platform

- `platform/linux` builds `vk_canvas_wayland`: raw Wayland + xdg-shell
  (generated by `wayland-scanner`), `wayland-cursor`, `xkbcommon`.
- Consumer loop: `WaylandDisplay` → `WaylandWindow` → `WaylandSurfaceProvider` →
  `FileAssetReader` → `Renderer(provider, assets, 3)`; poll `display.dispatch()`,
  `window.take_resized()` → `renderer.notifyResized()`.
- Shaders: 12 total, compiled by `cmake/VceShaders.cmake` with
  `VCE_SLANGC=/usr/bin/slangc`:
  - font engine: `composite_vert`, `composite_frag`, `tiling`, `coverage`,
    `msdf_vert`, `msdf_frag` (the Windows consumer's list omits the last two;
    without them text silently has no pipeline)
  - canvas: `overlay_vert`, `overlay_frag`, `image_vert`, `image_frag`,
    `shape_vert`, `shape_frag`
  Output to `<build>/assets/shaders/*.spv`; exe must sit at the build root.
- Environment verified: Wayland session, Vulkan 1.4, Intel UHD + NVIDIA,
  `slangc` at `/usr/bin/slangc`, cmake/ninja/clang present, `VULKAN_SDK` unset.

---

## 6. The supplied SVG (`Equal-Earth-Outline.svg`)

4,150,153 bytes; `viewBox="0 0 1224 792"`.

- **It is Equal Earth.** Landmark fit: Gibraltar, Singapore, Sri Lanka, Cape York,
  Iceland, Bering Strait land within 0.4–3.2 px of the projection prediction;
  Cape Horn/Falklands 7–8 px (simplified tips); one Tasmania probe 19 px because
  it was placed south of the island.
- Framing: map bbox x 53.2–1170.5, y 137.3–681.0 → **1117.3 × 543.7 px**,
  centre **(611.85, 409.15)**, scale **206.4 px per projection unit**.
  Aspect 2.055 = Equal Earth's 2.054.
- Contents: 949 `<polygon>` + 240 `<path>` + 1 `<polyline>` + 4 `<g>`.
  594 elements with class `st1` (black 0.2 px) and 594 with `st2`
  (white 0.2 px): each shape is drawn twice to fake a hairline. One cyan frame
  (`#3cafd6`, 0.4 px), one stray 0.3 px dot.
- **No identity**: no `<text>`, no `id`, no `data-*`, no grouping by country.
  ≈1,290 unique closed rings, ≈120k unique points, in arbitrary clusters.
- Filling a throwaway copy confirms the rings are country-shaped and separated by
  the stroke gap — a real country map with the identities stripped.
- The cyan frame traces the **exact** Equal Earth boundary, flat pole edges
  included (733 points, within ~1 px). Equal Earth's poles are line segments,
  not points: the top/bottom edges run from x = −1.603589 to +1.603589 at
  y = ±1.317363.
- Budget: ~120k points vs 32,768 winding records → ~4× over, even after dropping
  the duplicate pass.

**Verdict:** visual reference and framing calibration only. Never the data source.

**Cross-check (2026-11-20):** projecting the pinned Natural Earth data with the
formula in §13 at this exact framing and overlaying the two silhouettes gives a
uniform match; only coastline hairline fringes remain. The official geometry and
the reference drawing agree.

---

## 7. Data

### 7.1 Sources (pinned; see `data/PROVENANCE.md`)

- **Geometry:** Natural Earth `ne_110m_admin_0_countries.geojson`, v5.1.2,
  commit `f1890d9f152c896d250a77557a5751a93d494776`. Public domain.
  177 features, 289 rings, 10,654 vertices. 839 KB.
- **Indicators:** World Bank API, `mrnev=1` (most recent non-null value per
  economy). Snapshot fetched 2026-11-20; API `lastupdated` 2026-11-11.
  29 indicators, 29 files, 1.6 MB raw (2.4 MB including the NE geometry).
  CC BY 4.0.
- Both are "official" in the sense that matters: NE is the canonical public-domain
  vector basemap; World Bank is the publisher of the indicator series.

### 7.2 Join key

```
key = ISO_A3        if ISO_A3 not in {"-99", ""}
      ISO_A3_EH     else if valid
      ADM0_A3       otherwise
```

`ISO_A3` is `-99` for Norway, France, N. Cyprus, Somaliland, Kosovo in this
release; fallback resolves all five.

Exceptions:
- `KOS` → World Bank `XKX` (Kosovo).
- No WB series for: `ATA`, `ATF`, `CYN`, `ESH`, `FLK`, `SOL`, `TWN`.
  Fall back to NE `POP_EST` / `GDP_MD` (with their `POP_YEAR` / `GDP_YEAR`) and
  mark them as NE estimates in the UI.
- WB rows whose ISO3 is not in NE are aggregates (`AFE`, `ARB`, `EAP`, …) or
  small economies absent from 110m; drop them.
- `countryiso3code == ""` rows: drop.

Coverage per indicator ranges from 93/177 (central government debt — sparse) to
170/177 (population) after the Kosovo override; 7 countries have no World Bank
series at all (listed above). The UI must show "—" freely, not fake a zero.

### 7.3 Indicator set (29)

People: `SP.POP.TOTL`, `SP.POP.GROW`, `SP.POP.0014.TO.ZS`,
`SP.POP.65UP.TO.ZS`, `SP.POP.TOTL.FE.ZS`, `SP.DYN.LE00.IN`, `SP.DYN.TFRT.IN`,
`SP.DYN.CBRT.IN`, `SP.DYN.CDRT.IN`, `SP.DYN.IMRT.IN`, `SP.URB.TOTL.IN.ZS`.

Economy: `NY.GDP.MKTP.CD`, `NY.GDP.PCAP.CD`, `NY.GDP.MKTP.PP.CD`,
`NY.GDP.PCAP.PP.CD`, `GC.DOD.TOTL.GD.ZS`, `BX.KLT.DINV.WD.GD.ZS`,
`SL.UEM.TOTL.ZS`, `SL.TLF.CACT.ZS`, `SI.POV.GINI`.

Land / energy: `AG.LND.TOTL.K2`, `AG.SRF.TOTL.K2`, `EN.GHG.CO2.PC.CE.AR5`,
`EG.ELC.ACCS.ZS`, `IT.NET.USER.ZS`, `EN.ATM.PM25.MC.M3`.

Society: `MS.MIL.XPND.GD.ZS`, `SH.XPD.CHEX.GD.ZS`, `SE.XPD.TOTL.GD.ZS`.

Every value keeps its observation year; the panel shows "2024" not "now".

### 7.4 Area

True area is computed from the lon/lat rings by projecting to Equal Earth and
taking the shoelace area, then `× R²` (R = 6371.0088 km). The EE Jacobian is
exactly cos φ, so this is exact for the polygon (not an approximation).
Sanity: Russia 16.92M, Canada 9.98M, Brazil 8.54M, Australia 7.70M km².

Caution: `admin_0_countries` attaches overseas territories to the sovereign
(France includes French Guiana → 643,807 km²). WB `AG.LND.TOTL.K2` for France is
metropolitan. The UI must label the shape's area as "polygon area", not claim it
equals the WB land area.

---

## 8. Rendering design

### 8.1 Model

```cpp
struct Ring    { std::vector<float> lonlat; };       // x,y pairs
struct Country { std::string name, iso3, ...;
                 std::vector<Ring> rings;
                 float areaKm2;
                 std::vector<Value> values; };       // indexed by indicator
```

Load once at startup: parse GeoJSON → countries. Do **not** project at load
(zoom/pan would invalidate it); project on camera change into a parallel
`screenXY` array. Colours change per hover without re-projecting.

### 8.2 Frame

```
clear(white)

for each country c:
    colour = c == hovered ? hoverFill
           : c == B       ? bFill
           : c == A       ? aFill
           : baseFill
    for each ring r in c:
        canvas.polygon(r.screenXY, r.n, colour);      // winding fill

canvas.useFrontShapes(&front);                        // NEW (D4)
for each country c:
    for each ring r:
        canvas.polyline(r.screenXY, r.n, borderPx, ink);  // 0.7 px
// hovered/selected: borderPx = 2.0, accent colour
panel(), chip(), tooltip()                            // SDF rects
canvas.useFrontShapes(nullptr)

msdf text quads                                       // always last

renderer.draw(curves, 0, {}, {}, textQuads, {}, front);
```

### 8.3 Hit-testing

Screen space, no inverse projection: cursor → bbox prefilter per country →
**signed crossing count** on the projected rings, the same rule the fill uses,
so hit-test and pixels can never disagree (including the Lesotho hole).
10.6k vertices; worst case trivial. Zoom/pan changes only the camera.

### 8.4 Camera

`screen = centre + zoom * (projected - mapCentre) + pan`. Wheel zooms about the
cursor (solve for pan so the point under the cursor stays fixed). Drag pans.
Zoom is clamped to [1×, 40×]. Pan limits are the difference between the
projection and the **map area** (window minus the panel): a larger map must
keep covering the area, a shorter one may move within its margins. Clamping
only when the map is larger would silently break cursor-anchored zoom on the
short axis — the M3 probe caught exactly that.

### 8.5 Text

`RasterFont::open(assets, "fonts/InterVariable.ttf")`, bake Latin-1 at the UI
sizes (10–24 px), `renderer.initMsdf(...)`, then `Canvas::text` → `textQuads`.
No disk cache; 3,990 cells cost ~55 ms at startup. `MsdfFont` was tried first
and rejected: its bake of this variable font corrupts thin glyph cells (D12).

### 8.6 Borders: known cost

Every border is a capsule chain in `frontShapeVerts` (~3.6 MB/frame). Cache the
buffer and rebuild only when camera or selection changes. Sharp vertices notch
by up to half the stroke width; invisible at 0.7 px, visible at 2 px — add a
vertex disc if it shows.

---

## 9. Library changes (vendored, additive only)

`libs_minervarr/Vk_Canvas_Lb_LAW/core/canvas.hh` / `canvas.cc`:

```cpp
// Filled polygon: n vertices, implicitly closed, nonzero-winding fill.
// Emits n line records (type 6) into out_; applies xform_ per vertex.
void polygon(const float* xy, int count, Color c);

// Route subsequent SDF primitives (rect, rectOutline, segment, polyline)
// into `out`, which the host passes as Renderer::draw(..., frontShapeVerts).
void useFrontShapes(std::vector<float>* out) { frontShapes_ = out; }
```

Implementation notes:
- Store rings **without** the duplicated closing vertex. `polygon()` closes
  implicitly; for a border chain, append the first point to the scratch buffer
  before calling `polyline()`.
- `polygon()` must **not** take the SDF path (`shapes_`), even if set: there is no
  concave SDF polygon. Always winding.
- Skip degenerate/non-finite edges (same guards as `polyline()`).
- `clipFrom_(start)` at the end, as `triangle()` does.
- Reuse a scratch `std::vector<float>` for the transformed ring to avoid a heap
  allocation per country per frame.
- `useFrontShapes` takes precedence over `shapes_` in the four primitive methods.
- No behaviour change for existing Canvas consumers when unused.

### 9.2 Coverage shader (Slang)

File: `first_party/vulkan_font_engine/shaders_src/coverage.slang`, winding pass
(types 4/5/6).

Current: one `nearestX` + one `windingColor`. Change: two slots, one per
crossing sign, and after the loop select the slot whose sign matches
`totalWinding`:

```
if (contrib != 0) {
    totalWinding += contrib;
    int s = (contrib > 0) ? 0 : 1;
    if (curveNearX < nearestX[s]) { nearestX[s] = curveNearX; color[s] = ...; }
}
if (totalWinding != 0)
    use color[totalWinding > 0 ? 0 : 1];
```

~15 lines. This is required for per-country fills; without it the shared-border
tie mis-colours whole regions (see §5.1). For text the result is identical: the
exit crossing of a glyph is the nearest crossing of the same sign as its winding
number. Verify M1 with two adjacent squares in both emission orders.

### 9.3 Rule

Five changes total:
1. `Canvas::polygon()` (canvas).
2. `Canvas::useFrontShapes()` (canvas).
3. `coverage.slang` D11 colour rule (shader).
4. `MAX_WINDING_PER_TILE` 256 → 1024 (overlay.hh, tiling.slang, coverage.slang),
   recorded as D15 when the M1/M4 size sweep tripped the old cap.
5. `WaylandWindow::buffer_scale()` (platform/linux), recorded as D16 for the
   logical→buffer pointer conversion. Read-only, no behaviour change.

Any further engine change stops here and is recorded before it is made.

---

## 10. Milestones

Each milestone ends with something runnable and a written result.

**M0 — skeleton (done 2026-11-20)**
Root `CMakeLists.txt`; `add_subdirectory(core)`, `add_subdirectory(platform/linux)`;
window 1280×800; clear + one rect. Accept: window opened under Wayland, correct
colours, shaders built. The shader set needed two more than the Windows consumer:
`msdf_vert`/`msdf_frag` from the font engine, or text silently has no pipeline.

**M1 — fill + front border (done 2026-11-20)**
`polygon()` and `useFrontShapes()` added; D11 fixed in `coverage.slang`.
Verified by `tests/m1_fill.cc` (`build/m1_fill_probe`), a headless probe in the
engine's own style (HeadlessSurfaceProvider + readback, exit 77 if unavailable):
- two adjacent squares in both emission orders keep their own colours;
- a concave C fills, its mouth stays empty;
- a hole wound opposite the outer ring stays empty;
- an enclave drawn inside that hole fills;
- borders and a selection outline in `frontShapeVerts` cover the fills.

Result image: `/tmp/opencode/m1/m1_sheet.png` (96 dpi, 960×600).

Two probe lessons, worth keeping:
- Readback + `setPresentEnabled(false)` holds the acquired image. A headless
  swapchain has only 4 images, so the 5th `draw()` blocks in acquire forever.
  One frame per readback; for a multi-case image, put all cases in one frame.
- A 1.5 px stroke is not fully opaque at its centre pixel after sRGB blending;
  the shared-edge check tolerates 18/255 rather than 10.

Deferred to M2 (needs real geometry): max winding curves per 16×16 tile. The
probe replicates the tiler's registration rule on the actual `Canvas` buffer and
reports the maximum and the number of over-cap tiles (D15).

**M2 — the map (done 2026-11-21)**
Natural Earth loads through `src/json.cc` + `src/world.cc`; `src/app.cc`
projects and draws. `interactive_map --headless --svg-view --size 1224x792`
renders one frame with no window; `tests/m2_map.cc` (`build/m2_map_probe`)
asserts the dataset counts and pixels.

Results:
- 177 countries, 289 rings, 10,365 unique vertices. The GeoJSON's 10,654
  includes each ring's repeated closing vertex; the loader drops one per ring.
- Zero skipped rings, zero bad polygons.
- 10,343 winding records after dropping zero-length edges.
- Winding capacity: max **113**/tile at the 1224×792 calibration, **53**/tile
  at 1920×1080 fit, but **681**/tile at 800×500 and **363**/tile at 1024×700
  when the map is fitted beside the panel. The original 256 cap silently dropped
  edges at those sizes; D15 raised it to 1024. A sweep of 640×400 … 1920×1080
  now reports zero over-cap tiles.
- South Africa's Lesotho hole is exact; an enclave shows through.
- NE silhouette vs the reference drawing, both filled: bbox within 2 px,
  centroid within 1.3 px, IoU 0.935. The uncovered reference pixels are
  coastline detail (110m vs the reference's ~120k points), not a transform
  error.
- Antarctica is a thin band at the bottom by projection, not a bug: its
  projected y range is only -1.317..-1.131. Where the fill has gaps, a Python
  point-in-polygon on the same projected ring gives winding 0 at the same
  pixels. The band and its notches are the geometry.

Verification image: `/tmp/opencode/m2/m2_map.png`. Next milestone: M3.

**M3 — interaction (done 2026-11-21)**
Camera (zoom about the cursor, pan with clamp, reset), screen-space hit-test,
hover, click/Ctrl+click, A/B fills, selection outlines, tooltip, resize.
`tests/m3_interaction.cc` checks Paris→France, central Germany, Lesotho inside
South Africa's hole, inland South Africa, Moscow, central USA, Buenos Aires;
ocean hits nothing; zoom keeps the projected point under the cursor fixed; a
huge pan stops with the projection covering the window.

The real window path was validated under a nested headless Sway: Vulkan
swapchain, panel, font and layout all render. That compositor's seat exposes no
pointer capability (`capabilities: 0`), so synthetic clicks cannot be injected;
the click/camera logic is covered by the probe, and the engine's Wayland input
translation is shared with its own backends.

Performance (Release, headless, present enabled, 100 frames after 5 warm-up):
**2.88 ms/frame at 1280×800 (347 fps)** and **3.15 ms/frame at 1920×1080
(318 fps)**. Curves make every frame serialize in the compute rasterizer, but
the budget is 16.6 ms. Startup in Release: geometry 6 ms, 29 indicators 6 ms,
raster font (3,990 cells) 55 ms.

**M4 — data panel (done 2026-11-21)**
All 29 indicators load and render. Single-country card: name, ISO/continent,
polygon area, density, and every indicator with its observation year.
Comparison table: A, B and delta, with group gaps and alternating rows. Hover
tooltip with the country name. `tests/m4_panel.cc` asserts the joined values,
the seven NE fallbacks, missing-value behaviour, compact/fixed formatting,
negative-zero cleanup, panel pixels and a dark tooltip chip.

Text: **RasterFont** at fixed UI sizes (10–24 px), not MSDF (D12). The earlier
MSDF attempt left black wedge artifacts in thin glyphs; the atlas cells showed
the corruption at bake time, not a layout or UV bug.

**M5 — data integrity (done 2026-11-21)**
29 files, join rule `ISO_A3 → ISO_A3_EH → ADM0_A3`, `KOS → XKX`. Coverage
93/177 to 170/177. 23 individual NE values in 8 countries; the documented seven
with no WB series are all present as NE estimates and marked `*`. France's
government-debt row is genuinely missing from the WB series; Germany's latest
is 1990. Aggregates are dropped because their ISO3 is not a map key.

**M6 — polish (done 2026-11-21)**
`--select FRA,DEU`, `Ctrl+C` copies the same command and shows a 2.5 s toast,
README, `docs/screenshot.png` with provenance, build/test instructions.
`R` resets the camera, `Esc` quits.

**M7 — HiDPI pointer mapping + panel scrolling (done 2026-11-21)**
Closes the two limitations README listed after M6, with no new drawing
primitives:
- Wayland pointer/wheel positions are logical surface units; the renderer is
  buffer pixels. `WaylandWindow::buffer_scale()` (D16) plus `buffer_coord()` give
  one conversion at the `AppInput` event boundary. Hover, click, drag, wheel,
  tooltip and panel hit-testing all share buffer pixels; drag slop stays 4
  logical px at any scale.
- Below ~720 px window height the 549 px compare table overflows. `draw_ui`
  scrolls only the rows (D17): header and source footer stay fixed, the existing
  Canvas clip (text quads and SDF) cuts at `rowsBottom`, wheel over the panel
  moves 3 rows and clamps, and a 3 px scrollbar appears only on overflow.

Verified by `m3_interaction_probe` (a scale-2 logical Paris click still hits
France; a logical panel point still lands inside the panel) and
`m4_panel_probe` at 1280×640 (both views report overflow; 0 at 1280×800;
alternating stripes move exactly 18 px with scroll; rows stay clipped above the
footer; the last group is reachable at max scroll; scrollbar thumb/track pixels).

End-to-end (`docs/E2E.md`): the windowed Release build was driven under a
nested headless Sway 1.12 with a test-only `wlr-virtual-pointer` /
`wlr-virtual-keyboard` client injecting real events.
- Scale 1, 1280×800: click Paris selects France; Ctrl+click Germany compares;
  Ctrl+C yields `interactive_map --select FRA,DEU`; wheel over the panel
  scrolls 0→54→108→136→82 px with the footer fixed; four wheel notches + drag
  pan; `R` returns pixel-identically to the baseline; a drag does not click.
- Scale 2, 1280×800 logical / 2560×1600 buffer: logical clicks (538,223) and
  (557,216) reach France and Germany, proving the buffer-scale conversion
  (without it, (538,223) lands in the Atlantic). Clipboard matches.
- Screenshots: `docs/verify/scale1-*.png`, `docs/verify/scale2-compare.png`.

One test-harness fact: wlroots buffers virtual-pointer axis events until a
`frame` event, while buttons and motion deliver immediately. The injector must
send `frame` after each axis or every wheel notch is silently dropped.

**Verification status:** M1–M7 probes pass headlessly; the windowed path renders
and presents, and pointer/keyboard interaction passes end-to-end in nested
Sway at scale 1 and scale 2. Remaining unexercised environment: a physical
HiDPI monitor and fractional scaling (Wayland buffer scale is integral).

---

## 11. Risks

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Shared border colour tie | whole regions take a neighbour's colour | D11 shader fix; M1 reverses emission order to prove it |
| Winding tiles over capacity drop edges | holes in dense coastlines at small window sizes | D15 raised the cap to 1024; CPU tiler replica checks every headless run |
| Frames serialize because curves are non-empty | lower fps ceiling | measure in M3; reduce records if needed; accept for a static view |
| 3.6 MB/frame of border quads | CPU copy cost | cache front buffer; rebuild on change only |
| Sharp capsule joins notch | cosmetic at 2 px | vertex discs |
| MSDF glyph corruption in a variable font | black blobs in `t`/`i`/`r`/`G` | switched to RasterFont (D12); probe text at 11–48 px |
| Panel table taller than the window | rows running under the footer or off-panel | D17 scrolls the rows only; M4 probe asserts the clip at 1280×640 |
| ISO join gaps | missing data for 7 countries | NE `POP_EST`/`GDP_MD` fallback, marked `*` |
| NE polygon area ≠ WB land area | misleading comparison | label clearly; don't equate them |
| Antimeridian rings | smeared polygons | NE splits at ±180; assert no |Δlon| > 180 in a ring |
| HiDPI / buffer scale | mis-hit: Wayland pointer is logical, renderer is buffer pixels | D16 exposes the scale; `buffer_coord()` converts once at the event boundary; M3 probe and scale-2 E2E run both assert it |

---

## 12. Open questions (defaults in brackets)

1. **Android in v1?** [no] — still unanswered; v1 ships Wayland-only.
2. **Font:** decided: Inter v4.0, OFL, pinned (D13). Rasterized per size (D12).
3. **"4. no"**: no Android, or "the v1 scope is not enough"? Still unclear. If
   v1 is too small, the missing piece has not been named.
4. **Map labels:** hover/selection only, as built. Permanent labels are a later
   layer; they need collision/placement.
5. **Zoom/pan in v1?** yes, built (1×–40×, cursor-anchored).
6. **News angle:** hook only, as built; the app stands alone.

---

## 13. Appendix

### Equal Earth (Šavrič, Patterson, Jenny 2018)

```
θ  = asin( (√3/2) · sin φ )
t  = θ²
h  = A1 + A2·t + A3·t³ + A4·t⁴          // t³ = θ⁶, t⁴ = θ⁸
h' = A1 + 3A2·t + 7A3·t³ + 9A4·t⁴

x  = 2√3 · λ · cos θ / (3 · h')
y  = θ · h

A1 = 1.340264   A2 = -0.081106
A3 = 0.000893   A4 =  0.003796

x ∈ [-2.70663, +2.70663]   y ∈ [-1.31737, +1.31737]
Jacobian = cos φ (unit sphere)
```

Test vectors (lon, lat → x, y), for the unit test added in M1:

```
(0, 0)        -> ( 0.000000,  0.000000)
(180, 0)      -> ( 2.706630,  0.000000)
(180, 60)     -> ( 2.039060,  1.088301)
(0, 90)       -> ( 0.000000,  1.317363)
(180, 90)     -> ( 1.603589,  1.317363)
(180, -90)    -> ( 1.603589, -1.317363)
(-67.27, -56) -> (-0.791924, -1.032428)
(18.47, -34.36) -> (0.254283, -0.673670)
```

Screen transform from the SVG calibration:
`px = 611.85 + 206.4·x`, `py = 409.15 − 206.4·y` at 1224×792.

### Area from a projected ring

```
A = |Σ (x_i·y_{i+1} − x_{i+1}·y_i)| / 2        // EE units
km² = A · R²,  R = 6371.0088 km
```

### Verification convention

No windows during development. Everything is checked through headless probes
(see `tests/m1_fill.cc`) that render with `HeadlessSurfaceProvider`, read the
frame back and assert pixels, writing a PPM/PNG for visual inspection. The app
itself gains a `--headless WxH --out file.ppm` path in M2 so full-map frames can
be inspected without a compositor. Windows are opened only for the final
interaction check.

### Build commands (target)

```
cmake -S . -B build -G Ninja -DVCE_SLANGC=/usr/bin/slangc
cmake --build build
./build/interactive_map
```

### Data refresh (explicit, not at runtime)

```
curl -L <NE url at tag> -o data/raw/ne_110m_admin_0_countries.geojson
curl -L "https://api.worldbank.org/v2/country/all/indicator/<CODE>?format=json&per_page=400&mrnev=1" \
     -o data/raw/wb_<CODE>.json
# then update SHA-256 in data/PROVENANCE.md
```
