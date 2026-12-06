# Lily & Peony Bouquet

![Preview](preview.png)

A single-file WebGL point-line artwork of a gathered bouquet: three lilies,
three ruffled peonies (blush, coral and cream), a drooping lily, buds and
foliage. Built on [Kenzamn/lily](https://github.com/Kenzamn/lily).

## Run

No build step or dependencies — just open `lily.html` in a browser.
`index.html` redirects there automatically.

To serve the folder locally:

```sh
python3 -m http.server 8765
```

Then visit <http://localhost:8765/>.

## Controls

| Action | Control |
| --- | --- |
| Rotate | Move the pointer, or drag (mouse / touch) |
| Zoom | Scroll, pinch, or `+` / `-` |
| Reset view | `0`, double-click, or double-tap |
| Pause / resume | `Space` |

Touch is fully supported: one finger drags to rotate, two fingers pinch to
zoom, and double-tap resets. The canvas scales to the viewport and adapts to
orientation changes.

## Framing

The bouquet is **auto-framed**: at load it samples the whole point cloud across
the idle sway range, then fits and centres the artwork to whatever viewport it
finds. It fills phone screens edge-to-edge (portrait and landscape) and larger
displays without clipping — no hard-coded zoom to retune per device.

## What changed from the original

- Added procedural peonies (`addPeony`) — layered, ruffled petals with a golden
  stamen centre, in three colourways.
- Re-arranged the flowers into a bouquet with stems gathered at a single root.
- More foliage framing the bunch, plus extra buds for height.
- Added pointer, touch, wheel, pinch and keyboard camera controls.
- Responsive auto-framing that fits and centres the bouquet on any screen.
- Mobile optimisations: lower-DPR rendering, reduced point/line counts, no
  antialiasing or motion maths on coarse-pointer devices, and resize handling
  for orientation changes.
