# RoDiAn

**Rock Discontinuity Analyzer** // kinematic and dynamic stability analysis of discrete blocks
in masonry and engineered rock structures, from 3D point clouds.

RoDiAn tells you, for each stone block of a facade, which of its discontinuity planes and
wedges can slide or fall, how susceptible each one is (the Kinematic Susceptibility Index,
KSI), and, for the ones that can fail, the volume and mass of the moving part, the sliding
area and the safety factor. It works on a point cloud of the block (from LiDAR or
photogrammetry) and on the discontinuity planes you fit in CloudCompare.

This is the **Python version** of the [MATLAB RoDiAn app](https://github.com/eugeniosegabinazzi-DST-UNIFI/RoDiAn):
it does not need MATLAB or the MATLAB Runtime. The method is described in the paper below;
every place where this version differs from the paper or the MATLAB app is listed, with the
reason, in [DIFFERENCES.md](DIFFERENCES.md). What is new in each version:
[RELEASE_NOTES.md](RELEASE_NOTES.md).

> Segabinazzi E, Salvatici T, Gigli G, Riquelme AJ, Intrieri E (2026). RoDiAn: A Tool for
> Kinematic and Dynamic Stability Analysis of Discrete Blocks in Masonry and Engineered Rock
> Structures. *Rock Mechanics and Rock Engineering*.
> https://doi.org/10.1007/s00603-026-05805-4

![RoDiAn: the stability of the example block B12](docs/tutorial/06_stability_results.png)

## Contents

- [Install](#install)
- [First steps: the tutorial](#first-steps-the-tutorial)
- [Your own data](#your-own-data)
- [What RoDiAn computes](#what-rodian-computes)
- [Outputs](#outputs)
- [Reading the results](#reading-the-results)
- [Differences from the MATLAB app](#differences-from-the-matlab-app)
- [How to cite](#how-to-cite) · [Licence](#licence) · [Contact](#contact)

## Install

Download the installer for your system from the
[**Releases**](https://github.com/eugeniosegabinazzi-DST-UNIFI/RoDiAn-Python/releases) page.

### Windows (10 or 11, 64-bit)

1. Run `RoDiAn-<version>-Windows-Setup.exe`. It installs RoDiAn for your user only, so it
   does not ask for an administrator password.
2. **"Windows protected your PC"**: the installer is not signed with a commercial certificate,
   so Windows SmartScreen warns about it the first time. Click **More info**, then
   **Run anyway**.
3. Accept the licence ([LICENSE.txt](LICENSE.txt): free for non-commercial use).
4. Choose whether to add a desktop shortcut and to copy the example blocks to
   `Documents\RoDiAn examples` (both ticked by default), then **Install**.

RoDiAn appears in the Start menu. To remove it: *Settings → Apps → RoDiAn → Uninstall* (the
copied examples stay in Documents).

**Screen:** RoDiAn needs at least 1320 × 720 points on screen. On a 1920 × 1080 laptop set to
150 % (*Settings → System → Display → Scale*), part of the window is cut off: choose 125 %, or
use an external monitor. Maximise the window (double-click its title bar) on smaller screens.

### macOS and Linux

There is no version for macOS or Linux yet; a macOS app is planned for a later release.

## First steps: the tutorial

[**docs/TUTORIAL.md**](docs/TUTORIAL.md) walks through one of the example blocks shipped with
RoDiAn (B12, from the facade of Palazzo Pitti in Florence) from opening it to the PDF
report, in about ten minutes. In the app, the **Block** tab has *or open an example block* under
the *Point cloud* button; the installer can also copy the examples to `Documents\RoDiAn examples`.

## Your own data

RoDiAn needs two files per block, with the same name: the point cloud (`.txt`) and the
discontinuity planes (`.csv`).

### The point cloud (TXT)

One point per line: `X Y Z`, optionally followed by `R G B` (0–255 or 0–1). Columns may be
separated by spaces, tabs, commas or semicolons, with a decimal point (`12.345`, not `12,345`:
a file saved with a decimal comma is refused); header lines such as CloudCompare's
`//X Y Z R G B` are skipped. Any coordinate system works (local or georeferenced), in metres;
a point spacing of 1–5 mm is recommended. One block per file.

### The discontinuity planes (CSV, from CloudCompare)

1. Open the block's point cloud in [CloudCompare](https://www.cloudcompare.org).
2. For each discontinuity: trace it with the **Point list picking** tool, select the traced
   points and run **Tools → Fit → Plane**.
3. Select all the fitted planes and run **Tools → Batch export → Export plane info**; save the
   CSV next to the TXT, with the same name.

RoDiAn reads the columns `Cx Cy Cz` (centre), `Nx Ny Nz` (normal), `Dip` and `Dip dir`;
other columns are ignored. Planes are numbered in the file's order.

### The parameters

RoDiAn has **no default values**: you enter every parameter, and each is checked against its
valid range.

| Where | Parameter | Range | Notes |
|---|---|---|---|
| Block, Batch | Facade dip direction | 0–360° | The direction the facade faces. Fit a plane to the wall in CloudCompare and read it with the *Geological compass* tool. |
| Block, Batch | Facade dip | 0–90° | 90° for a vertical wall. |
| Block, Batch | Friction angle φ | 0–90° (less than 90) | Used by the kinematic tests. |
| Stability | Density ρ | > 0 kg/m³ | For the weight of the moving part. |
| Stability | Barton–Bandis: φ, JRC, JCS | 0–90° (less than 90), 0–20, > 0 MPa | Optional; fill this criterion, Mohr–Coulomb or both. |
| Stability | Mohr–Coulomb: φ, cohesion c | 0–90° (less than 90), ≥ 0 kPa | Optional. |

The results depend strongly on the facade orientation you enter: check it carefully. The
strength values (Barton–Bandis, Mohr–Coulomb) can also be set per plane (*Per-plane values…* on
the Stability tab).

## What RoDiAn computes

The app has three tabs, each with numbered steps on the left; the next step to do is
highlighted.

- **Block:** the kinematic analysis of one block. For every plane and every wedge (pair of
  planes whose intersection line crosses the block) RoDiAn tests whether it can slide
  (direction close to the facade's, steeper than φ, shallower than the facade) and whether it
  reaches the wall plane. Elements that can slide and reach the wall get a KSI (classes I–V);
  those that can slide but do not reach it are *sliding without wall contact* (VI); those that
  cannot slide and do not reach it are *free fall* (VII); the others are *Stable*. The 3D view
  shows every element in its class colour; the tables explain each outcome (hover a row).
- **Stability:** for the elements that can fail: the moving part of the block (shown in 3D;
  *Switch part* chooses another side), its volume and mass, the sliding area on each plane, and
  the safety factor with Barton–Bandis and/or Mohr–Coulomb.
- **Batch processing:** every block of a folder (each TXT with its CSV) with the same
  parameters, shown together as the whole facade; click an element to see its block.

## Outputs

| Output | From | What it holds |
|---|---|---|
| PDF report | Block, Stability (*Report…*) | Two pages: parameters, a summary, the elements that can fail (from the Stability tab with their volume, area, mass and safety factors, and the materials), four views. English or Italian. |
| Interactive HTML page | Block, Stability (*Report…*) | The same report next to a 3D view you can rotate and click: clicking any plane or wedge shows its outcome, the reason and the tests. One file, opens offline in any browser. |
| Reports for a whole folder | Batch (*Reports…*) | One report per block plus a facade summary (PDF and/or HTML; the HTML facade page shows every block in 3D). |
| Facade maps | Batch (*Reports…*) | The planar and the wedge zonation of the facade, one A3 sheet each at a standard scale (PDF, SVG or PNG). |
| Image | Every tab (camera button) | The 3D view at twice its size on screen (PNG). |

## Reading the results

- **Classes**, from the most to the least stable: *Stable* → **KSI I** (0–20) → II → III → IV →
  **V** (80–100) → **VI** (sliding, no contact with the wall) → **VII** (free fall). Maps and
  summaries use this order: a block's class is that of its worst element.
- **The facade maps** show each block's geometric predisposition to detachment, from the
  orientation and position of its discontinuities. They do not show where or when the facade
  will fail.
- **Safety factors below 1 are common.** RoDiAn considers friction only (and cohesion if you
  enter it with Mohr–Coulomb); mortar, infill and cementation are ignored, which is
  conservative. Read the FS as a relative ranking; the **residual driving force** (Barton–Bandis,
  in N) is the force to be resisted, useful for stabilisation design.
- **Barton–Bandis at facade stresses:** the normal stress on a block's joint is usually so low that
  JCS/σn ≥ 100, where the criterion uses a friction angle of 70° (as in the MATLAB app). The
  Barton–Bandis FS in these cases does not depend on JRC, JCS or φ.
- **Sliding area** (Stability tab, the picture under the selected element): the area used to
  calculate the safety factor is the outline of the scanned points close to the plane. Check
  in the picture that it makes sense compared with the points: on a scan with too few points
  the outline misses part of the face and the area is too small; raise the *Area buffer* then.
  For a wedge, each face is closed on the line where the two planes meet inside the block (the
  dotted edges): the scan has no points there.

## Differences from the MATLAB app

The Python version follows the published method. **[DIFFERENCES.md](DIFFERENCES.md) lists
every difference and why it was made**. The main ones:

- **two results are computed differently from the published method:** the sliding area of a
  wedge is closed on the line where its two planes meet, which the scan cannot see (the
  published outline of the scanned points left that part of each face out), and the wedge
  safety factor uses the normal forces from equilibrium (MATLAB's value is in the element's
  tooltip on the Stability tab);
- volumes and wedge lines are computed geometrically from the block's convex hull instead of
  by sampling (the hull models the block as convex: on concave blocks the volume is an upper
  estimate);
- the sliding area follows the published method (the scanned points within a buffer of the
  plane, checked on a picture), with the buffer set for each element and recorded in the
  report;
- a wedge's contact with the wall is tested on its intersection line extended across the
  block's footprint, as planes are (the app stopped the line at the block's outline);
- new: interactive HTML reports, Italian reports, batch processing of whole facades, facade
  maps.

## How to cite

If you use RoDiAn, please cite the paper above. [CITATION.cff](CITATION.cff) has the details
(GitHub's *Cite this repository* button).

## Licence

Copyright © 2025–2026 Eugenio Segabinazzi, Università degli Studi di Firenze. All rights
reserved. RoDiAn 2.0.0 is **free to use for non-commercial purposes** (research, teaching,
non-profit work) and is distributed only from this repository's
[Releases](https://github.com/eugeniosegabinazzi-DST-UNIFI/RoDiAn-Python/releases) page: see
[LICENSE.txt](LICENSE.txt) and [NOTICE](NOTICE). For commercial use, contact the author.
The Windows app includes third-party software under its own licences
([THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), [licenses](licenses)). The example blocks
come from the MATLAB RoDiAn release. *About* in the app shows the version and the licence.

## Contact

Report bugs and ask questions in the repository's
[**Issues**](https://github.com/eugeniosegabinazzi-DST-UNIFI/RoDiAn-Python/issues), or write to
eugenio.segabinazzi@unifi.it.
