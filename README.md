# Condensate Analysis App

Version 1.0.0

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24293415.svg)](https://doi.org/10.5281/zenodo.24293415)

The Condensate Analysis App is a cross-platform, local Python application for reproducible microscopy image review, cleaning, segmentation, colocalization, and condensate quantification. It replaces manual Photoshop background cleanup with documented NumPy, SciPy, and scikit-image processing and programmatically runs the required Fiji/ImageJ operations.

## What the app can do

- **Colocalization:** Fiji/ImageJ Pearson correlation and directional Manders coefficients for **condensate vs. marker**, **condensate vs. condensate**, and **diffuse marker vs. diffuse marker**. The diffuse-marker workflow requires no condensate detection. Run PCC/Manders on its own or with condensate count/size.
- **Image preparation and review:** Two- and three-channel fluorescence TIFFs, cell or nuclear ROI selection and cropping, blinded keep/reject review, and interactive background cleaning with raw/cleaned previews and saved settings.
- **Condensate count and size:** Puncta detection, watershed separation, and Fiji Analyze Particles measurements of counts, area, and equivalent diameter.
- **Manual partition coefficients:** ROI-based comparison of condensate and dilute-phase fluorescence with a background reference.
- **Fixed-cell MS2 and condensate measurements:** Fluorescence intensity and distances, manual annotations, optional nuclear segmentation, and raw intensity inputs.
- **Quality control and reporting:** Reviewable masks and overlays, recorded thresholds and channel assignments, and Excel exports.

### Choosing the input for each colocalization pairing

- **Condensate vs. diffuse marker:** Set the condensate channel to **Condensate / puncta** and the diffuse channel to **Marker / protein signal**. Choose **Auto-cleaned image** to clean the condensate channel and preserve the raw diffuse fluorescence in the same crop.
- **Condensate vs. condensate:** Set both channels to **Condensate / puncta**. Choose **Auto-cleaned image** to clean both.
- **Diffuse marker vs. diffuse marker:** Set both channels to **Marker / protein signal** and choose **Raw cropped image** to compare their fluorescence before background cleaning.

**Raw cropped image** uses every channel before background cleaning. **Auto-cleaned image** applies cleaning only to channels assigned **Condensate / puncta**. Check the raw-versus-cleaned preview before running PCC/Manders or count/size.

The original TIFF images are not overwritten. Cleaned images are saved as derived files and can be selected as inputs for subsequent PCC/Manders and condensate count/size analyses. Workflows that require raw intensity values retain a separately selectable raw or untouched-acquisition source.

## Availability and scope

This repository contains the versioned source code used for the public software release. It deliberately does **not** include Fiji/ImageJ, JACoP, a Python installer, microscopy data, experiment state, logs, thumbnails, generated results, or historical working copies. Fiji/ImageJ and JACoP are third-party software and must be installed separately.

The browser interface is served only on `127.0.0.1`; image data are processed locally and are not uploaded to an external service.

## Requirements

- macOS or 64-bit Windows
- Python 3.11 or newer
- Fiji/ImageJ with the JACoP plugin for PCC/Manders workflows
- the Python packages pinned in `requirements.txt`

Fiji is available from <https://fiji.sc/>. After installing Fiji, install JACoP through Fiji's updater or place `JACoP_.class` in the Fiji `plugins` directory. The setup checker verifies the Python dependencies, Fiji executable, and JACoP installation.

## Installation

### macOS

1. Install Python 3.11 or newer and Fiji/ImageJ with JACoP.
2. Download or clone this repository into a writable folder.
3. Double-click `Setup macOS.command` once.
4. Double-click `CHECK INSTALLATION.command`.
5. Double-click `OPEN CONDENSATE ANALYSIS APP.command`.

If Fiji is installed somewhere other than `/Applications/Fiji.app`, set `FIJI_EXECUTABLE` to the Fiji launcher before starting the app.

### Windows

1. Install 64-bit Python 3.11 or newer and Fiji/ImageJ with JACoP.
2. Download or clone this repository into a writable folder.
3. Run `setup_windows.bat` once.
4. Run `CHECK INSTALLATION WINDOWS.bat`.
5. Run `run_app_windows.bat`.

The app searches common Fiji locations. You can set the `FIJI_EXECUTABLE` environment variable to the complete Fiji executable path when needed.

### Command line

```bash
python3 -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
python condensate_analysis_app.py
```

Open the local address printed in the terminal. Stop the app with `Ctrl+C`.

## Analysis overview

1. Select a raw-image folder and output location.
2. Run preprocessing and ROI cropping, or load an existing compatible job folder.
3. Review every ROI and mark it keep or reject before viewing downstream quantitative measurements.
4. Assign channel roles and, when cleaning is used, adjust the background-suppression controls while inspecting the preview. The app saves the cleaned derivative and its parameters.
5. Select the appropriate input source and run PCC/Manders, condensate count/size, partition coefficient, or fixed-cell MS2 analysis.
6. Inspect the QC overlays and exported workbook before statistical analysis.

See [docs/ANALYSIS_METHODS.md](docs/ANALYSIS_METHODS.md) for calculations and [docs/REPRODUCIBILITY.md](docs/REPRODUCIBILITY.md) for reporting and provenance guidance.

## Reproducibility notes

- Version 1.0.0 uses the exact Python package versions in `requirements.txt`.
- Analysis parameters, thresholds, channel assignments, ROI decisions, and source paths are stored in the job state and/or exported workbooks.
- The app does not resize or spatially resample images and does not perform a Z-projection.
- Data and generated workbooks are ignored by Git to reduce the risk of accidental public release.
- A syntax-level release check is provided by `python -m compileall .`; Fiji-dependent numerical validation requires representative microscopy images and a working Fiji/JACoP installation.

## Citation

Please cite the version-specific record for this release:

Oke, David (2026). *Condensate Analysis App* (Version 1.0.0). Zenodo. https://doi.org/10.5281/zenodo.24293415

Citation metadata are also provided in [`CITATION.cff`](CITATION.cff).

## Authorship and development

The software was designed and developed by David Oke using AI-assisted coding. Scientific decisions, workflow design, testing, parameter selection, and responsibility for the released software remain with the author.

## License

This software is released under the [MIT License](LICENSE).

## Third-party software

Fiji/ImageJ and JACoP are not distributed in this repository. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Acknowledgments

This software was developed by David Oke during his doctoral research in the laboratory of Dr. Allan Albig in the Biomolecular Sciences PhD Program at Boise State University. The author thanks Dr. Albig for doctoral supervision, scientific mentorship, and for providing the research environment in which the microscopy-analysis needs addressed by this software were identified. Software development was independently undertaken and funded by the author.
