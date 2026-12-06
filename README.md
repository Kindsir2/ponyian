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
| Look around | Move the pointer |
| Pause / resume | `Space` |

## What changed from the original

- Added procedural peonies (`addPeony`) — layered, ruffled petals with a golden
  stamen centre, in three colourways.
- Re-arranged the flowers into a bouquet with stems gathered at a single root.
- More foliage framing the bunch, plus extra buds for height.
- Lighter point cloud on coarse-pointer devices.
