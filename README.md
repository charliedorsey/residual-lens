# Residual Lens

**A human-in-the-loop viewer for multidimensional pattern discovery.** Map up to six scalar
dimensions onto the eye's three opponent channels, describe what you see, then turn those
observations into testable hypotheses.

[**→ Open the viewer**](https://charliedorsey.github.io/residual-lens/) · [read the method](docs/the-eye-in-the-loop.md)

![The Residual Lens viewer showing a 40×40 relative path field for wheel 210](assets/screenshot.png)

> **Came from LinkedIn, looking for the eighteen dark points?** Open the
> [viewer](https://charliedorsey.github.io/residual-lens/) — it starts on the W210 field.
> Click the third peel step, **relative path field**. On the right, switch **overlay all**
> to **isolate one**, set the luminance channel's **light** pole to *— none —* and its
> **dark** pole to **gradient**, and drag **fineness** down to `grid`.
>
> Thirteen dark cells jump out, and every one is a pair of gaps sharing a prime factor
> that wheel 210 does not contain: (22,44) and (66,66) share 11, (26,52) and (78,26)
> share 13. Nothing told the viewer about divisibility — the gradient channel found them
> because they are local exceptions to a smooth field.
>
> The other five of the eighteen (the 17s and 19s) sit just under the threshold. Raise
> **contrast** and they arrive — but so do the corner cells (2,80) and (80,2), which are
> the edge of the measured window, not arithmetic. Telling those two kinds of dark point
> apart is the entire subject of [The Eye in the Loop](docs/the-eye-in-the-loop.md).

Three names, three layers:

| | |
|---|---|
| **Residual Lens** | the tool in this repository |
| **Opponent Viewer** | the visualization mechanism it implements |
| [**The Eye in the Loop**](docs/the-eye-in-the-loop.md) | the research method it was built to serve |

---

## Why

Human vision is a very good compressor of unexplained geometry and a very bad statistician. It will
tell you "there are eighteen dark points" long before anyone can say *which* eighteen — but it will
also happily read a support mask, a coordinate artifact, or a renderer quirk as signal.

Residual Lens is built around that asymmetry. It renders a **residual** — data minus the structure
you already understand — in a way that lets a person describe it in ordinary language. The machine
then converts the description into exact candidate predicates, kills most of them, and folds the
survivor back into the scaffold. The field is re-rendered, and the pattern should be *gone*.

> see → name → permute → discriminate → derive → subtract → look again

The full argument, and a worked example from consecutive-prime residue wheels, is in
[The Eye in the Loop](docs/the-eye-in-the-loop.md). The prior art both rest on — the
consecutive-prime residue bias, the Hardy–Littlewood conjectures, opponent-process colour
theory, Tukey's subtractive loop — is set out in [Works cited](CITATIONS.md), which says
what each reference is cited *for*.

## How it works

Your retina does not send RGB to your brain. It sends three **opponent** contests: light vs dark,
red vs green, blue vs yellow. The visual system decodes all three at once and preattentively. The
viewer exploits this by wiring each contest to data of your choosing:

- **Data color** — which derived dimension pushes each channel, and in which direction. Each of the
  three channels takes a positive and a negative pole, so up to **six** scalar fields can be on
  screen simultaneously. Set one pole to *none* and the channel becomes a plain signed ramp.
- **Display palette** — what colors those contests come out as. This is a *display* choice, not a
  data choice. Every palette is monotonic in luminance and applies hue at constant brightness, so
  the geometry your eye extracts is identical across palettes. Switching palettes recolors; it
  cannot change the shape.
- **Fineness** — subdivides the grid, from raw cells (0) to a bilinearly interpolated continuous
  field (7). Useful for telling a lattice from an aliasing artifact.
- **Contrast** — gain on the channel contests before clipping to ±1.
- **Overlay / isolate** — see all three channels composited, or one at a time.

The **peel** strip along the top steps through a dataset's layers: raw → scaffold → residual → the
next residual, and so on. That progression is the point of the tool.

### Derived dimensions

Every layer automatically gets six dimensions computed from its grid, each normalized to `[0,1]`:

| dimension | meaning |
|---|---|
| `value` | min–max normalized raw value |
| `magnitude` | `abs(v) / max(abs(v))` — sign-blind intensity |
| `signed` | `0.5 + 0.5·v/max(abs(v))` — 0.5 is exactly zero |
| `gradient` | mean absolute difference to 4-neighbors — isolates points and edges |
| `rowdev` | value minus its row mean |
| `coldev` | value minus its column mean |

A dataset can ship its own dimensions in a layer's `dims` object; those are offered alongside the
derived ones, and a custom dimension with the same name wins.

**Unsupported cells matter.** A `null` in a grid means *no observation / structurally impossible*,
and is rendered as flat background rather than as an extreme value. Do not encode missing data as
`0` — a zero is a real, renderable value, and passing masked cells off as zeros is exactly the
failure mode described in §3 of the method note.

## Running it

It is one self-contained HTML file with no dependencies, no build step, and no network calls.

Use the [hosted viewer](https://charliedorsey.github.io/residual-lens/), or:

```bash
git clone https://github.com/charliedorsey/residual-lens.git && cd residual-lens && python3 -m http.server 8000
```

then open <http://localhost:8000>. Opening `index.html` straight off disk also works, but `file://`
blocks `fetch`, so the bundled datasets in `data/` will not appear in the dropdown — use **load your
own** to pick them manually.

Append `#<dataset-key>` to the URL to deep-link a dataset, e.g. `#gas210`.

## Data format

**load your own** accepts any JSON of this shape; **export current** writes it back out, so the
easiest way to start is to export a bundled dataset and edit it.

```jsonc
{
  "name": "W210 relative path field · support-normalized",
  "prov": "provenance line shown under the title — say where the numbers came from",
  "rowLabels": ["2", "4", "6"],          // one per row
  "colLabels": ["2", "4", "6"],          // one per column
  "rowAxis": "first modular gap d1 →",
  "colAxis": "second modular gap d2 →",
  "layers": [
    {
      "idx": "01",
      "title": "relative connected gas",
      "desc": "one line, shown in the peel strip",
      "unit": "permille",
      "grid": [[0.1, null, -0.3], []],   // rows × cols; null = unsupported
      "dims": { "signed": [[0.5]] },     // optional, values in [0,1]
      "qual": "a sentence of orientation for this layer",
      "verdictClass": "candidate",       // candidate (gold) | null (blue) | lawful (green)
      "verdictHTML": "<b>what this layer establishes.</b>",
      "probes": [
        { "p": "probe name", "r": "≈0.231", "d": "what the number means" }
      ]
    }
  ]
}
```

Only `layers[].grid` is actually required. Missing labels fall back to row/column indices, missing
prose falls back to empty, and missing `idx` is numbered from position — so
`{"layers":[{"grid":[[0,1],[2,3]]}]}` is a valid file. Grids need not be square, and different
layers may have different shapes, as long as they share the label arrays.

## Bundled datasets

- **[W210 relative path field](data/gas210_relative_path_viewer.json)** *(default)* — a 40×40 field
  of consecutive-prime gap pairs `(d1, d2)` on wheel 210, support-normalized, peeled connected gas →
  same-sum component → path field. This is the field the eighteen dark points were found in; the
  third layer is the one that shows them.
- **prime grammar · mod-30 transition** (built into `index.html`) — the 8×8 residue-class transition
  matrix measured on 8,000,000 consecutive primes, peeled raw → scaffold → residual → base half-gap
  → the 36 irreducible constants.

The W210 field arrives by `fetch`, so the grammar matrix paints first and the viewer swaps once W210
lands — unless the URL names a dataset or you have already chosen one. Over `file://`, where `fetch`
is blocked, the grammar matrix is what you get.

## Repository layout

```
index.html    the viewer — self-contained, no dependencies
data/         bundled datasets (JSON)
docs/         The Eye in the Loop — the methods vignette
CITATIONS.md  works cited, with what each reference is cited for
assets/       screenshot
```

## License

[MIT](LICENSE).
