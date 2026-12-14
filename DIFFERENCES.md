# How RoDiAn (Python) differs from the published method and from the MATLAB app

RoDiAn was published as a MATLAB app (Segabinazzi et al. 2026, *Rock Mech Rock Eng*,
https://doi.org/10.1007/s00603-026-05805-4). The Python version follows that method. This file
lists every place where its results can differ from the MATLAB app's, and why.

* **Not listed here:** changes to the interface, the reports and the file handling that do not
change any result.

## Differences from the published method

Only two results are computed in a way the paper does not describe.

||What Python does|What the paper and the MATLAB app do|Why|
|-|-|-|-|
|**A. Sliding area of a wedge** |Each wedge face is the outline of the scanned points near the plane, **closed on the line where the two planes meet** inside the block.|The outline of the scanned points only.|A scan sees the outside of the block, never the wedge line inside it. Without the line the outline closes with a straight chord across the face and the part of the face behind it is not counted: on the example blocks the wedge areas were about 60 % of the face. The two faces of a wedge physically meet along that line.|
|**B. Safety factor of a wedge** |The normal force on each face comes from the equilibrium of the wedge (Hoek \& Bray). If one face would lift off, the wedge slides on the other face alone.|The full weight of the wedge acts on each of the two faces.|The two normal forces must together balance the weight; putting the full weight on both counts it twice for wide wedges and misses the wedging effect of narrow ones. MATLAB's value is in the element's tooltip on the Stability tab.|

## The same method, computed geometrically

These follow the published method, but replace sampling with geometry or remove an
inconsistency between two parts of the MATLAB app. Results change only slightly, or only in
particular cases.

||Python|MATLAB app|Effect|
|-|-|-|-|
|**1. Contact with the wall**|One geometric test for planes, wedges and the KSI: the infinite plane, within the block's footprint on the facade, against the wall plane.|Three separate tests on sampled grids, which could disagree for the same plane.|Elements close to the tolerance or to the edge of the footprint.|
|**2. Contact of a wedge**|The wedge line is extended across the block's footprint, as planes are.|The line stops at the block's outline.|A wedge whose line ends a little short of the wall is no longer classed as free fall.|
|**3. Facade frame**|One orthogonal frame with the true normal of an inclined facade.|A horizontal normal in two of the three tests.|Only for facades that are not vertical.|
|**4. Wedge daylight test**|The plunge is compared with the facade's apparent dip along the wedge's trend.|With the facade's true dip.|Only for facades that are not vertical.|
|**5. KSI class limits** |Contiguous classes.|Gaps of 0.01 between classes.|Values falling exactly in a gap.|
|**6. Volume of the moving part** |The block's convex hull cut by the plane(s), computed geometrically.|The hull of the grid-averaged points on one side.|For planes usually 1–3 % larger; for wedges up to about 20 % on the example blocks, because the scan has no points along the wedge line inside the block. It is the volume of a convex model of the block: an upper estimate on concave blocks.|
|**7. Sliding area, points used** |Every point of the cloud, within the buffer on both sides of the plane, as for single planes; for a wedge, only points on the wedge's side of the other plane. The buffer is set for each element and recorded in the report.|For wedges, a 1 mm grid average and only the wedge's side of each face's plane; one slider for all.|About 2 % at the median on the scanned outline of wedge faces.|

## Different conventions

||Python|MATLAB app|Why|
|-|-|-|-|
|**8. Moving part**|Chosen from the kinematic result: the part above the plane(s) for sliding, the part detached from the wall for free fall. It can be switched by hand.|The user picks a side or flips the planes.|The side MATLAB calls "1" depends on the arbitrary sign of the plane's normal.|
|**9. Free-fall wedge, Mohr–Coulomb** |Safety factor 0 when neither face carries the moving part.|A value computed with the full weight on each face.|Nothing holds a part that hangs below both planes.|

