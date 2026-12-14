# Third-party software in RoDiAn

RoDiAn is distributed under its own licence (`LICENSE.txt`). The Windows app also
contains the software below, each under its own licence; RoDiAn's licence does not limit
your rights under these licences. The full texts are in the `licenses` folder (in the
installed app: next to `RoDiAn.exe`).

| Package | Version | Licence |
|---|---|---|
| Python | 3.13.2 | PSF License |
| certifi | 2026.7.22 | Mozilla Public License 2.0 (MPL 2.0) |
| charset-normalizer | 3.5.2 | MIT |
| contourpy | 1.4.0 | BSD-3-Clause |
| cycler | 0.12.1 | BSD License |
| fonttools | 4.66.1 | MIT |
| idna | 3.20 | BSD-3-Clause |
| kiwisolver | 1.5.1 | BSD License |
| matplotlib | 3.11.2 | Python Software Foundation License |
| numpy | 2.5.3 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 |
| packaging | 26.3 | Apache-2.0 OR BSD-2-Clause |
| pandas | 3.0.6 | BSD License |
| pillow | 12.3.0 | MIT-CMU |
| platformdirs | 4.12.2 | MIT |
| pooch | 1.9.0 | BSD-3-Clause |
| pyinstaller | 6.22.3 | GNU General Public License v2 (GPLv2) |
| pyparsing | 3.3.3 | MIT |
| PySide6 | 6.11.2 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only |
| PySide6_Addons | 6.11.2 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only |
| PySide6_Essentials | 6.11.2 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only |
| python-dateutil | 2.9.0.post0 | BSD License; Apache Software License |
| pyvista | 0.49.0 | MIT |
| pyvista-validation | 0.2.2 | MIT |
| pyvistaqt | 0.13.1 | MIT License |
| QtPy | 2.4.3 | MIT License |
| requests | 2.34.2 | Apache Software License |
| scipy | 1.18.1 | BSD License |
| scooby | 0.12.0 | MIT |
| setuptools | 84.2.1 | MIT |
| shiboken6 | 6.11.2 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only |
| six | 1.17.0 | MIT License |
| typing_extensions | 4.16.0 | PSF-2.0 |
| tzdata | 2026.4 | Apache-2.0 |
| urllib3 | 2.8.0 | MIT |
| vtk | 9.7.1 | BSD License |

## Qt and PySide6: LGPL-3.0

The app contains the Qt 6 libraries (Copyright (C) The Qt Company Ltd. and other
contributors) and PySide6 / shiboken6 6.11.2, used under the GNU Lesser General Public
License v3.0 (`licenses/Qt/LGPL-3.0.txt`, with the GNU General Public License v3.0 it
builds on, `licenses/Qt/GPL-3.0.txt`). They are separate files in the app's
`_internal\PySide6` folder, so you can replace them with a compatible build of your own;
RoDiAn's licence allows reverse engineering as far as needed to debug such a replacement.
Source code: Qt 6.11.2: https://download.qt.io/official_releases/qt/6.11/6.11.2/ (later
https://download.qt.io/archive/qt/6.11/6.11.2/); PySide6 and shiboken6 6.11.2:
https://code.qt.io/cgit/pyside/pyside-setup.git (tag v6.11.2). If these links stop
working, the author provides the source code on request. Qt WebEngine (used for the PDF
export) contains Chromium, whose third-party licences are listed in the Qt WebEngine
documentation (https://doc.qt.io/qt-6/qtwebengine-licensing.html).

## PyInstaller

`RoDiAn.exe` contains the PyInstaller bootloader (GPL-2.0-or-later with the PyInstaller
bootloader exception, which allows its use with programs under any licence) and its
run-time hooks (Apache-2.0): `licenses/pyinstaller/`.

## Fonts

IBM Plex Sans (© IBM Corp.), SIL Open Font License 1.1: `licenses/IBM-Plex-Sans/OFL.txt`.
