# End-to-end interaction check

Run 2026-11-21, Release build (`build-release/interactive_map`), vendored engine
as committed. This closes the pointer-injection gap left after M6/M7.

## Environment

- Compositor: `sway 1.12`, nested with `WLR_BACKENDS=headless`,
  `WLR_HEADLESS_OUTPUTS=1`; no physical input devices.
- Input: a small test-only Wayland client using
  `wlr-virtual-pointer-unstable-v1` and `wlr-virtual-keyboard-unstable-v1`.
  Pointer moves are absolute in logical output coordinates; buttons, vertical
  axis and evdev keycodes are injected. wlroots buffers virtual-pointer axis
  events until a `frame` event, so the injector sends one after every axis.
- Screenshots: `grim` against the nested compositor. No window on the user's
  desktop and no native screenshot scaling.
- Coordinates below are logical; the app converts them to buffer pixels with
  `buffer_coord()`.

## Scale 1 — 1280×800 output, 1280×800 buffer

| Input | Expected | Observed |
|---|---|---|
| move (428,264) | hover Paris | France outline + "France" tooltip |
| click | select A | France amber; panel shows France |
| Ctrl down, move (443,258), click, Ctrl up | select B | France amber, Germany blue, comparison table |
| Ctrl+C | copy launch command | clipboard `interactive_map --select FRA,DEU`; toast visible |
| output resized to 1280×640, wheel over panel at (1000,400), 3 notches | scroll table to its clamp | table scrolled to the last group, footer fixed, scrollbar present |
| wheel up 1 notch | scroll back 3 rows | table moved by 54 buffer px |
| 4 wheel notches on the map + drag | zoom and pan | map enlarged and shifted |
| `R` | reset camera | screenshot pixel-identical to the pre-zoom baseline |
| drag ending over ocean | no selection | panel stayed empty; drag is not a click |

The initial drag test at 1× zoom correctly did nothing: `Camera::clamp_pan()`
has no pan range until the projection is wider than the window.

## Scale 2 — 1280×800 logical, 2560×1600 buffer

The output advertised scale 2, so the app's surface was 2560×1600 buffer pixels
for a 1280×800 logical size. The same UI layout lands at exactly twice the
buffer coordinates.

| Input | Buffer target | Observed |
|---|---|---|
| move (538,223) → app sees (1076,446) | Paris | France tooltip |
| click | | France amber + panel |
| Ctrl+click (557,216) → app sees (1114,432) | Germany | comparison with Germany blue |
| Ctrl+C | | clipboard `interactive_map --select FRA,DEU` |

A click without the logical→buffer conversion would have been interpreted as
buffer (538,223), in the Atlantic west of Europe, and selected nothing. The
selection proves the scale-2 path. Because UI sizes are fixed buffer pixels,
the panel is 200 logical pixels wide on this output (see README limitations);
hit-testing matches the pixels exactly.

## Images

All are raw grim captures, no cropping or resizing.

- `scale1-hover.png` — tooltip over France, 1280×800.
- `scale1-compare.png` — France A / Germany B comparison, 1280×800.
- `scale1-scroll640.png` — 1280×640 window, table scrolled to the clamp.
- `scale2-compare.png` — scale-2 comparison, 2560×1600 buffer.

## Reproduce

The compositor and injector are test scaffolding, not app dependencies. Any
Wayland client that can create a wlr virtual pointer/keyboard can replay the
coordinates above; the app needs only its normal `build-release/assets/`
directory. Start the app fullscreen on a headless output, resolve the nested
`WAYLAND_DISPLAY` and `SWAYSOCK`, then send:

```
move 428 264
click
key 29 1
move 443 258
click
key 29 0
key 29 1
key 46 1
key 46 0
key 29 0
```

For the short-window case, change the output to 1280×640, move to (1000,400)
and send `axis 15` three times. Keycodes are evdev: 29 = LeftCtrl, 46 = C,
19 = R, 1 = Esc.
