# Tutorial: one block, from the point cloud to the report

This walk-through uses **B12**, one of the seven example blocks shipped with RoDiAn (sandstone
blocks of the facade of Palazzo Pitti, Florence). It takes about ten minutes. The values typed
below are those given with the examples (`README_PARAMETERS.txt` in `Documents\RoDiAn examples`
when the installer copied them); for your own blocks you enter your own — RoDiAn never fills
them in.

## 1. Start RoDiAn

The window has three tabs: **Block**, **Stability** and **Batch processing**. Each tab has its
steps on the left: the step to do next is highlighted, finished steps get a tick. The 3D view is
in the middle, the results appear on the right.

![RoDiAn at start-up](tutorial/01_start.png)

## 2. Open the example block

On the **Block** tab, under *Point cloud (TXT)…*, click **or open an example block** and choose
**B12_WEDGES**. RoDiAn loads its point cloud (100,000 points with colour) and its six
discontinuity planes; steps 1 and 2 are ticked.

With your own data you would click *Point cloud (TXT)…* and *Planes (CSV)…* instead (see
[Your own data](../README.md#your-own-data)).

![B12 loaded: steps 1 and 2 done, step 3 shows the example's values](tutorial/02_example_loaded.png)

Step 3 shows the values given with the example. Type them in:

| Field | Value |
|---|---|
| Facade dip dir. | 325 |
| Facade dip | 90 |
| Friction angle φ | 25 |

## 3. Run the kinematic analysis

Click **Run analysis**. RoDiAn finds 13 wedges among the six planes and tests every plane and
wedge. The tables on the right list each element with its outcome; the 3D view shows them in
their class colour (the legend is at the bottom left).

![The kinematic analysis of B12](tutorial/03_kinematics.png)

For B12:

- **Plane 3** (dip 57.7°, dip direction 322°) can slide and reaches the wall: **KSI 92.4,
  class V** (KSI 80–100). The other five planes are stable.
- **Wedges 1–2 and 1–3** can slide (KSI 33.5 and 32.1, class II), **wedge 2–3** too (KSI 77.0,
  class IV), and **wedge 3–6** (KSI 45.8, class III).
- **Wedge 3–4** does not reach the wall and cannot slide: **free fall**, class **VII**. The other
  wedges are stable.

Click a row to highlight its element in the 3D view, or click an element in the view. **Hover a
row** to read why it got its outcome, test by test. The view buttons (*Street*, *Side*, *Top*,
*Oblique*) and the display options (the sliders button) change what you see; the camera button
saves the view as an image.

![Plane 3 selected, seen from the street](tutorial/04_plane3_selected.png)

The *wall-contact tolerance* under step 4 (8.0 mm for B12) is 5 % of the block's depth, as in
the paper.

## 4. Compute the stability

Open the **Stability** tab. Step 1 is already done (6 of B12's 19 elements can fail). Fill in
the material, again with the example's values (shown as hints):

| Field | Value |
|---|---|
| Density | 2700 kg/m³ |
| Barton–Bandis φ / JRC / JCS | 25 / 12 / 50 MPa |

Mohr–Coulomb is optional: leave it empty, or fill both criteria to compare them.

![The Stability tab with the material values](tutorial/05_stability_inputs.png)

Click **Compute stability**. The right panel lists the elements that can fail with their volume
and safety factors. Then click **plane 3** in the table (or in the 3D view): it is shown in large
type with its moving part in the 3D view (teal):

- **Plane 3:** moving part 27.3 dm³ (73.8 kg), **safety factor 1.74** (Barton–Bandis), residual
  driving force −451.8 N (negative: the resistance exceeds the driving force).
- **Sliding area:** 0.181 m², the outline of the scanned points within the **area buffer** of
  plane 3 (1 mm to start). The picture under the card shows those points and the area they
  enclose, with the face cut from the block's hull dashed for comparison (0.192 m²).
  Check that the points follow the plane's trace on the block: if they leave gaps, raise the
  buffer with the *Area buffer* slider; if they catch other surfaces, lower it. The buffer is
  kept for each element and printed in the report. *How is the sliding area measured?* under the
  picture explains it.
- **Free-fall** elements have FS 0 with Barton–Bandis (wedge 3–4). A wedge that slides on one
  face only shows that face next to its value: wedge 2–3 reads *1.74 (plane 3)*, the same as
  plane 3's own FS, because its other face lifts off.

![The stability of B12, plane 3 selected](tutorial/06_stability_results.png)

*Switch part* chooses another side of the plane as the moving part (marked * in the table and
the report); *Automatic part* goes back.

## 5. Export the report

Click **Report…** under the results: choose the language (English or Italian) and **Export
PDF…** or **Export HTML…**. The report from the Stability tab includes the stability; the one
from the Block tab has the kinematic analysis only.

The PDF has two pages. The first holds the parameters, a summary (the most susceptible element,
the lowest safety factor, how many elements can fail), the table of the elements that can fail
with their stability results, and the materials. The second holds the four views:

| Results | Views |
|---|---|
| ![Report, page 1](tutorial/07_report_page1.png) | ![Report, page 2](tutorial/07_report_page2.png) |

The HTML page holds the same report next to a 3D view you can rotate and click, in one file that
opens offline in any browser. Click any plane or wedge, the stable ones too, to see its outcome,
the reason and the tests.

## 6. A whole facade

The **Batch processing** tab analyses every block of a folder (each TXT with its CSV of the same
name) with one set of parameters, and shows them together in their own coordinates — a whole
facade when the blocks were scanned together. *Reports…* writes a report per block, a facade
summary, and the **facade maps**: the planar and the wedge class of every block on A3 sheets at
scale.

The seven example blocks lie in two groups about 40 m apart: they work in Batch, but they don't
make a facade picture. Use a folder of blocks from one facade.

## Next

- [README](../README.md): installation, your own data, what the results mean, the licence.
- [DIFFERENCES.md](../DIFFERENCES.md): where this version differs from the paper and the
  MATLAB app, and why.
