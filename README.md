<h1 align="center">Setup and Fit ICA on Raw MEG/EEG Data</h1>

<p align="center">
  Fits an ICA decomposition to raw MEG/EEG data with MNE-Python, with optional pre-filtering, and outputs the ICA solution, component plots and an HTML QC report with EOG/ECG scores.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.675"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.675-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Fits an ICA decomposition to raw MEG/EEG data with MNE-Python, with optional pre-filtering, and outputs the ICA solution, component plots and an HTML QC report with EOG/ECG scores.**

Fits `mne.preprocessing.ICA` (`fastica`, `infomax` or `picard`) on the raw data and saves the solution as `ica.fif`. When both `l_freq` and `h_freq` are set, the loaded data are band-pass filtered in memory first (the filtered data are not saved); `picks` restricts the fit to one channel type and `decim` fits on every Nth sample to save time. The App plots component topographies and properties, computes the explained variance per channel type, and writes an HTML QC report and a `product.json` embedding the component images. When `eog_ch`/`ecg_ch` are given, the report shows which components correlate with EOG/ECG artifacts, but no component is removed (the saved ICA carries no exclusions). Use it before the `ICA-apply` App to remove ocular or cardiac artifacts.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `neuro/meeg/mne/ica` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 4 CPUs · 32 GB memory · 2 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.675](https://doi.org/10.25663/brainlife.app.675) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `mne` | `neuro/meeg/mne/raw` | yes | Continuous MEG/EEG data in MNE raw `.fif` format, to decompose with ICA. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/ica` | Fitted ICA decomposition (`ica.fif`). |
| `out_figs` | — | Topographic plot of the first 20 components (`components_topo.png`) and property plots of the selected components (`component_NN.png`); not archived, shown in `product.json`. |
| `out_report` | `report/html` | HTML QC report with the ICA decomposition, component properties and EOG/ECG scores (`report.html`). |

<details>
<summary><b>Parameters</b> (14)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `n_components` | number | `20` (blank: `None`) | Number of principal components (from the pre-whitening PCA step) passed to the ICA algorithm: a whole number of components, or a fraction of explained variance to keep (e.g. `0.999`). A blank value passes `None`, MNE's own default. The registered form is blank by default, so on brainlife.io this is `None` unless you enter a value; `20` applies only when the key is absent from `config.json` (e.g. local runs). |
| `l_freq` | number | `None` | Low cut-off (Hz) of the band-pass filter applied to the loaded data before fitting. Filtering happens only when both `l_freq` and `h_freq` are set; the filtered data is not saved. |
| `h_freq` | number | `None` | High cut-off (Hz) of the band-pass filter applied before fitting (see `l_freq`). |
| `method` | enum | `fastica` | ICA algorithm passed to `ICA(method=...)`: `fastica`, `infomax` or `picard`. Use `fit_params` for extended-Infomax/Picard options. |
| `noise_cov` | string | `None` | Noise covariance for pre-whitening, passed unchanged to `ICA(noise_cov=...)`, which expects an MNE `Covariance` object: a file path is not loaded by this App, so leave it blank (channels are then z-standardized by type). |
| `random_state` | number | `42` (blank: `None`) | Seed of the random number generator, for reproducible fits. A blank value passes `None` (unseeded: results can differ between runs). The registered form is blank by default, so on brainlife.io fits are unseeded unless you enter a seed; `42` applies only when the key is absent from `config.json` (e.g. local runs). |
| `max_iter` | string (`auto`) or number | `auto` | Maximum number of iterations during the fit. `auto` lets MNE use 1000 for `fastica` and 500 for `infomax`/`picard`. A blank value also gives `auto`. The registered type is string, so on brainlife.io a numeric entry arrives as a string and MNE rejects it (only `auto` is accepted); a whole number works only in a local `config.json`. |
| `allow_ref_meg` | boolean | `false` | Allow ICA on MEG reference channels. |
| `eog_ch` | string | `None` | EOG channel name used to preview EOG artifact components in this App's own report (`find_bads_eog`). Blank: no EOG preview. No component is excluded. |
| `ecg_ch` | string | `None` | ECG channel name used to preview ECG artifact components in this App's own report (`find_bads_ecg`). Blank: no ECG preview. No component is excluded. |
| `picks_to_plot` | number | `5` | Number of components (the first N, capped at the number fitted) for which detailed property plots are saved. A blank value gives 5. The registered type is string, so on brainlife.io a non-blank entry arrives as a string and fails (`TypeError`); leave it blank there. A number works only in a local `config.json`. |
| `fit_params` | object | `None` | Extra options for the ICA estimator (`FastICA`, `picard()`, `infomax()`), as a JSON object passed unchanged to `ICA(fit_params=...)`; MNE rejects a plain string. The registered type is string, so this is usable only in a local `config.json`; leave it blank on brainlife.io. |
| `decim` | number | `None` | Decimation factor applied only during fitting (`ica.fit(raw, decim=N)`): every Nth sample is used to fit, while the saved ICA and all other data are unaffected. Blank: no decimation. |
| `picks` | enum | `None` (all data channels) | Channels the ICA is fit on (`ica.fit(raw, picks=...)`): `meg`, `mag`, `grad` or `eeg`. Blank keeps MNE's default, every data channel (MEG + EEG) not marked bad; restricting the fit to one channel type keeps channels of the other types, which may contain unmarked bad channels, from taking components. Any other value is an error. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.675](https://doi.org/10.25663/brainlife.app.675).
2. Select the continuous raw MEG/EEG data (`neuro/meeg/mne/raw`) as the `mne` input.
3. Optionally set `l_freq`/`h_freq` to filter the data before fitting (high-pass filtering is recommended for a good decomposition), `picks` to fit on one channel type, and `eog_ch`/`ecg_ch` to preview EOG/ECG artifact components in the report.
4. Adjust `n_components`, `method`, `max_iter`, `decim` and the other advanced parameters as needed, then press **Execute**.
5. The App saves the fitted ICA (`ica.fif`, `neuro/meeg/mne/ica`) and the HTML QC report (`report/html`) to the project; the component figures are shown on the process page.

### Locally

Needs Singularity/Apptainer, which runs the `brainlifemeeg/mne:1.12.1` image named in `main`.

1. Clone the App with its `brainlife_utils` submodule:
   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/ICA-fit.git
   cd ICA-fit
   ```
2. Create `config.json` with the input key and the parameters (blank values mean "not set"; see Configuration Parameters):
   ```json
   {
     "mne": "/path/to/sub-01_task-example_raw.fif",
     "n_components": 15,
     "method": "fastica",
     "max_iter": "auto",
     "l_freq": 1.0,
     "h_freq": 80.0,
     "picks": "",
     "picks_to_plot": 5,
     "eog_ch": "",
     "ecg_ch": ""
   }
   ```
3. Run it:
   ```bash
   bash main
   ```
   The outputs are written to `out_dir/`, `out_figs/`, `out_report/` and `product.json` in the current directory.

With MNE-Python installed in your own environment, `python3 main.py` runs the same script directly.

## Configuration Parameters

The input `mne` is described under Inputs above. Blank values in `config.json` are read as `None`.

| key | type | default | description |
|---|---|---|---|
| `n_components` | number | `20` (blank: `None`) | Number of principal components (from the pre-whitening PCA step) passed to the ICA algorithm: a whole number of components, or a fraction of explained variance to keep (e.g. `0.999`). A blank value passes `None`, MNE's own default. The registered form is blank by default, so on brainlife.io this is `None` unless you enter a value; `20` applies only when the key is absent from `config.json` (e.g. local runs). |
| `l_freq` | number | `None` | Low cut-off (Hz) of the band-pass filter applied to the loaded data before fitting. Filtering happens only when both `l_freq` and `h_freq` are set; the filtered data is not saved. |
| `h_freq` | number | `None` | High cut-off (Hz) of the band-pass filter applied before fitting (see `l_freq`). |
| `method` | enum | `fastica` | ICA algorithm passed to `ICA(method=...)`: `fastica`, `infomax` or `picard`. Use `fit_params` for extended-Infomax/Picard options. |
| `noise_cov` | string | `None` | Noise covariance for pre-whitening, passed unchanged to `ICA(noise_cov=...)`, which expects an MNE `Covariance` object: a file path is not loaded by this App, so leave it blank (channels are then z-standardized by type). |
| `random_state` | number | `42` (blank: `None`) | Seed of the random number generator, for reproducible fits. A blank value passes `None` (unseeded: results can differ between runs). The registered form is blank by default, so on brainlife.io fits are unseeded unless you enter a seed; `42` applies only when the key is absent from `config.json` (e.g. local runs). |
| `max_iter` | string (`auto`) or number | `auto` | Maximum number of iterations during the fit. `auto` lets MNE use 1000 for `fastica` and 500 for `infomax`/`picard`. A blank value also gives `auto`. The registered type is string, so on brainlife.io a numeric entry arrives as a string and MNE rejects it (only `auto` is accepted); a whole number works only in a local `config.json`. |
| `allow_ref_meg` | boolean | `false` | Allow ICA on MEG reference channels. |
| `eog_ch` | string | `None` | EOG channel name used to preview EOG artifact components in this App's own report (`find_bads_eog`). Blank: no EOG preview. No component is excluded. |
| `ecg_ch` | string | `None` | ECG channel name used to preview ECG artifact components in this App's own report (`find_bads_ecg`). Blank: no ECG preview. No component is excluded. |
| `picks_to_plot` | number | `5` | Number of components (the first N, capped at the number fitted) for which detailed property plots are saved. A blank value gives 5. The registered type is string, so on brainlife.io a non-blank entry arrives as a string and fails (`TypeError`); leave it blank there. A number works only in a local `config.json`. |
| `fit_params` | object | `None` | Extra options for the ICA estimator (`FastICA`, `picard()`, `infomax()`), as a JSON object passed unchanged to `ICA(fit_params=...)`; MNE rejects a plain string. The registered type is string, so this is usable only in a local `config.json`; leave it blank on brainlife.io. |
| `decim` | number | `None` | Decimation factor applied only during fitting (`ica.fit(raw, decim=N)`): every Nth sample is used to fit, while the saved ICA and all other data are unaffected. Blank: no decimation. |
| `picks` | enum | `None` (all data channels) | Channels the ICA is fit on (`ica.fit(raw, picks=...)`): `meg`, `mag`, `grad` or `eeg`. Blank keeps MNE's default, every data channel (MEG + EEG) not marked bad; restricting the fit to one channel type keeps channels of the other types, which may contain unmarked bad channels, from taking components. Any other value is an error. |

## Technical Details

- Uses MNE-Python's `ICA` class for the decomposition.
- Previews EOG and ECG artifact components via correlation analysis (`find_bads_eog`/`find_bads_ecg`) in this App's own report; the ICA is saved before any of them is marked, so exclusion is performed downstream by `ICA-apply`.
- Generates an interactive QC report using `mne.Report`.
- Explained variance ratios are computed per channel type for diagnostic purposes and logged to `product.json`; for recordings longer than 5 minutes they are computed on a resampled copy.
- Results are compatible with `ICA-apply` for component exclusion.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Setup and Fit ICA on Raw MEG/EEG Data. brainlife.io App. [doi:10.25663/brainlife.app.675](https://doi.org/10.25663/brainlife.app.675)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Saeed Zahran (https://github.com/zahransa)
- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
