# TectoniQ-3D

**A QGIS plugin for the interpretation of geological sections and for 3D geological modelling.**

TectoniQ-3D brings section interpretation, map data and three-dimensional models together in a single, persistent QGIS environment. Seismic reflection profiles (SEG-Y) and calibrated section images are interpreted directly in QGIS. Every digitized horizon, fault and dip is stored both in section space and as a georeferenced 3D geometry, together with its source section, calibration and geological attribution. From the same interpretation the plugin builds two kinds of model:

- an **explicit model**: horizon and fault surfaces interpolated between the digitized sections and saved as triangulated meshes;
- an **implicit model**, computed with [GemPy](https://www.gempy.org/) from the same observations, using a geological database of horizons, units and faults that the user edits and validates.

TectoniQ-3D is developed at the SismoLab-3D laboratory of INGV (Istituto Nazionale di Geofisica e Vulcanologia). It is **experimental software**: see [Status and known limitations](#status-and-known-limitations).

## Main features

- **Workspace**: one self-contained folder with a GeoPackage database and JSON configuration, in open formats that can be read outside the plugin. Edits can be undone and redone.
- **Sections**: SEG-Y import, calibration of section images from their axis ticks, and sketch sections without an image. Each interpreted line is stored as a section/map pair.
- **Geological database**: horizons, stratigraphic units, fault systems and their relations. GemPy takes its structure from this database.
- **Time–depth conversion**: conversion of SEG-Y lines, images and interpretations between two-way time and depth, with a linear velocity law per unit.
- **Well Manager**: well trajectories (vertical or deviated), stratigraphic logs and LAS curves. Wells are shown on sections and in 3D, and the stratigraphic contacts can be used as GemPy inputs.
- **Volumetric data**: import of cell-based volumes such as seismic tomography, resistivity or model grids. Volumes can be shown in 3D, sliced, filtered by property and intersected with sections.
- **3D viewer** (PyVista/VTK): sections, interpretations, meshes, DEM, wells, dips, volumes and GemPy results in one scene, with slicers and image export.
- **Interoperability**: generic ASCII, GOCAD, DXF and volumetric imports, and GOCAD/CSV exports.

## Downloads

The files are attached to the releases and are not in the repository file list:

| File | Release | Size | Content |
|---|---|---|---|
| `TectoniQ-3D_v1.0.1_plugin_noGemPy_20261216.zip` | [v1.0.1](https://github.com/framae80/TectoniQ-3D/releases/tag/v1.0.1) | 145 MB | The plugin, ready to install in QGIS, with its bundled Python packages (`vendor/`). GemPy is not included: see [Installation](#installation) |
| `TectoniQ-3D_synthetic_example_dataset_20261203.zip` | [v1.0](https://github.com/framae80/TectoniQ-3D/releases/tag/v1.0) | 262 MB | A complete example workspace built on a fully synthetic geological model |

## Requirements

- **QGIS 3.40 LTR on Windows** is the tested environment (Python 3.12).
- The plugin zip includes NumPy, pandas, Matplotlib, Pillow and PyVista/VTK, built for Windows and Python 3.12.
  - On other operating systems or Python versions, rebuild `vendor/site-packages` from `requirements.txt` (see `vendor/build_vendor_bundle.ps1`).
- The following packages are installed separately:
  - **GemPy** (gempy 2025.2.0, gempy_engine 2025.2.0, gempy_viewer 2025.1.6), for the implicit model. Install it with the script provided with the plugin (see [Installation](#installation)). Without GemPy, everything except the GemPy tab works.
  - **segyio**, for importing and converting SEG-Y files. Without it, everything else still works.
  - **PyTorch** (CPU), for the GemPy PyTorch backend. Install it with `tools/install_pytorch_qgis.ps1`.
  - **ffmpeg**, for recording videos of the 3D view.

## Installation

1. Download `TectoniQ-3D_v1.0.1_plugin_noGemPy_20261216.zip` from the [v1.0.1 release page](https://github.com/framae80/TectoniQ-3D/releases/tag/v1.0.1). Do **not** unzip it.
2. In QGIS, open **Plugins → Manage and Install Plugins… → Install from ZIP**, select the file and click **Install Plugin**.
3. Open the plugin from the toolbar or the Plugins menu. The TectoniQ-3D dock appears.
4. To use the GemPy tab, install GemPy:
   1. Close QGIS.
   2. Open the plugin folder. It is usually `%APPDATA%\QGIS\QGIS3\profiles\default\python\plugins\TectoniQ-3D`.
   3. In its `tools` folder, run `install_gempy.ps1`: right-click it and choose **Run with PowerShell**, or run it from a PowerShell window:
      ```
      powershell -ExecutionPolicy Bypass -File install_gempy.ps1
      ```
      It finds the QGIS Python automatically. If it does not, add `-QgisPython "C:\Program Files\QGIS 3.40.0\apps\Python312\python.exe"`, adapted to your installation.
   4. Restart QGIS.

   The script downloads the three GemPy packages from PyPI into the plugin's `vendor\site-packages` folder. It then applies three small TectoniQ-3D patches (`tools/gempy_patches`). Without them, a fault set to offset only specific groups offsets nothing. Run the script again after every reinstall or update of the plugin, because QGIS replaces the plugin folder. `install_gempy.ps1 -Check` reports the installed versions and patches.
5. (Optional) To import SEG-Y files, install segyio for the Python that ships with QGIS. Open the **OSGeo4W Shell** and run:
   ```
   python -m pip install --user segyio==1.9.14
   ```
   Then restart QGIS.

## Synthetic example dataset

The example dataset is **entirely synthetic**. No real place, dataset or publication is involved. A "true" geological model of an extensional basin was defined analytically:

- three horizons and four units (Upper Fill, Lower Fill, Flysch, Carbonate Basement);
- two normal faults, one of which dies out inside the model.

Every input was derived from this model: DEM, geological map, 10 SEG-Y lines, 3 section images, picks, dips, 2 wells with LAS logs and a small P-wave tomography. Because of this, the models built by the plugin can be compared with a known geometry. The coordinates are a fictional grid in metres (EPSG:32662 is used only because the plugin needs an EPSG code).

Contents of the zip:

- `Workspace_Synthetic_TectoniQ3D_Example/`: the TectoniQ-3D workspace, ready to open. Its `README.md` lists the contents, how it was built and the statistics against the true model.
- `SPEC.md`: the specification of the synthetic model (geometry, units, faults, velocities).
- `data/`: the raw synthetic inputs (SEG-Y, section images, wells, tomography).
- `generator/`, `model/`, `layout/`, `docs/`: the scripts that generate the true model and the data, and the model outputs.

To open the example:

1. Unzip the file.
2. In QGIS, open `Workspace_Synthetic_TectoniQ3D_Example/Synthetic_TectoniQ3D_Example.qgz`. It loads the DEM, the hillshade and the geological map.
3. In the TectoniQ-3D dock, click **Set Workspace** and choose the `Workspace_Synthetic_TectoniQ3D_Example` folder.
4. Explore:
   - the sections in the Calibration/Mapping tab;
   - the objects in the Objects tab;
   - the explicit model and the tomography in the 3D View tab;
   - the wells in the Well Manager;
   - the implicit model in the GemPy tab: **Prepare Inputs**, **Validate**, **Compute**. With unchanged inputs, the plugin reuses the stored GemPy result instead of recomputing it.

## Status and known limitations

TectoniQ-3D is experimental and under active development. It has been used mainly on Windows with QGIS 3.40. Known issues in this version:

- **gempy_engine 2025.2.0 fault-drift bug.**
  - **Symptom:** in groups offset by faults, a few grid cells per evaluation chunk receive a wrong fault term. They appear as isolated cells of another unit in the lithology block.
  - **Cause:** `gempy_engine/modules/kernel_constructor/_kernels_assembler.py`, `create_scalar_kernel`.
  - **In the example dataset:** the stored GemPy result was computed with a corrected kernel. A new **Compute** in QGIS with this plugin version will show the isolated cells again.
  - A fix will be included in a later release.
- **Faults are infinite in GemPy.** A fault that dies out is offset along its whole plane. The finite-fault option is experimental.
- **Volume overlay on time-converted depth sections.** On depth sections converted from time with a datum, the volume overlay is drawn at the wrong elevation. On elevation sections it is correct.
- **Explicit surfaces between widely spaced sections.** These may need relaxed triangulation settings (per object, in the 3D View tab).

Please report problems through the [issue tracker](https://github.com/framae80/TectoniQ-3D/issues).

## Documentation

The plugin zip contains a user manual (`docs/user_manual/`) and the help file `docs/TectoniQ_3D_Help.pdf`. A technical report describing the plugin and the synthetic case study is in preparation.

## Author

Francesco E. Maesano – INGV, SismoLab-3D (francesco.maesano@ingv.it)

## License

Copyright (C) 2026 Francesco E. Maesano (SismoLab-3D, INGV)

TectoniQ-3D is free software, released under the [GNU General Public License, version 3 (GPL-3.0)](LICENSE). You may use, study, change and redistribute it under the terms of that licence. If you distribute a modified version, it must be released under the same licence with its source code. The software comes with no warranty.

The Python packages bundled in `vendor/` keep their own licences, which are included in their folders.

## Acknowledgements

TectoniQ-3D builds on QGIS, GemPy, PyVista/VTK, NumPy, pandas, Matplotlib and segyio. We thank their developers and communities.

GemPy (gempy, gempy_engine, gempy_viewer) is © the GemPy developers and is licensed under the European Union Public Licence 1.2 (EUPL-1.2). It is not distributed with TectoniQ-3D. The patches in `tools/gempy_patches` are modifications of GemPy, distributed under the same licence.
