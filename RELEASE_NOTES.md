# RoDiAn 2.0.0 (Python version)

Released: **15 December 2026** · Windows 10 / 11 (64-bit)

The first release of RoDiAn in Python. It runs without MATLAB and without the MATLAB Runtime:
a standard Windows installer, nothing else to install. The version number continues from the
MATLAB app.

The method is published in:

> Segabinazzi E, Salvatici T, Gigli G, Riquelme AJ, Intrieri E (2026). RoDiAn: A Tool for
> Kinematic and Dynamic Stability Analysis of Discrete Blocks in Masonry and Engineered Rock
> Structures. *Rock Mechanics and Rock Engineering*.
> https://doi.org/10.1007/s00603-026-05805-4

## Download and install

- **Windows:** `RoDiAn-2.0.0-Windows-Setup.exe` (about 210 MB). It installs for your user only,
  with no administrator password. The installer is not signed with a commercial certificate:
  when Windows shows *"Windows protected your PC"*, click **More info**, then **Run anyway**.
  The installer can copy the seven example blocks to `Documents\RoDiAn examples`.
- **macOS and Linux:** not available yet (a macOS app is planned).
- **SHA-256** of the installer: `AC7611178CE703D9F3212B833A1A7B080DCDF6CFF56DCCF84C9EB4AEF046AF0D`

Start with the tutorial ([docs/TUTORIAL.md](docs/TUTORIAL.md)): one example block, from the point
cloud to the report, in about ten minutes.

## Limits of this version

- The installer is for Windows only, and it is unsigned (see above).
- The window needs at least 1320 × 720 points on screen (see the
  [README](README.md#windows-10-or-11-64-bit)).

## Citation, licence, contact

- Please cite the paper above if you use RoDiAn ([CITATION.cff](CITATION.cff)).
- RoDiAn 2.0.0 is free to use for non-commercial purposes, and is distributed only from this
  page ([LICENSE.txt](LICENSE.txt)). The installer includes third-party software under its own
  licences ([THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)).
- Bugs and questions: the repository's
  [Issues](https://github.com/eugeniosegabinazzi-DST-UNIFI/RoDiAn-Python/issues).
