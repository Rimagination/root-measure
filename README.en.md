<p align="center">
  <img src="assets/root-measure-product-infographic.png" alt="Root measurement" width="720">
</p>

<div align="center">

# root-measure

[简体中文](./README.md) · **English**

**Root image analysis with RhizoVision Explorer.** Run a folder of scans through the Codex plugin or CLI. Check the intermediate images in `viewer.html` alongside the measurements in `features.csv`. Physical units depend on accurate image calibration.

Version `0.2.0-beta`

[Quick start](#quick-start) · [Outputs](#outputs) · [Public reproduction](#public-reproduction)

</div>

Compare the segmentation overlay with the original scan, then locate the same file in `features.csv`.

## Quick Start

On Windows, ask Codex to install the plugin. Substitute the actual plugin path for `<plugin-root>` in the commands below.

### For Agent Users

If you normally install and use projects by telling Codex what to do, use this
repository that way.

#### Quick Install From GitHub

Ask Codex:

```text
Install this Codex plugin and verify it with release-check:
https://github.com/Rimagination/root-measure
```

After installation, run:

```powershell
<plugin-root>\bin\root-measure.cmd release-check
```

A good install reports `status: pass`.

Installation is the most technical part of this plugin. If Codex Desktop only
shows a generic "plugin install failed" toast, see
[docs/installation.md](docs/installation.md). It covers the local marketplace
layout, the real Codex plugin cache path, strict UTF-8 manifest files, and the
BOM issue that can make a valid-looking `plugin.json` fail inside Codex.

## Choose a Mode for Your Images

### Common Analysis Modes

- `broken roots`
  - for washed, separated broken roots or root fragments on scans
  - best for high-contrast white-background scanner images
  - focuses on length, diameter, area, volume, and topology traits
- `whole root / crown`
  - for intact root systems, crowns, or seedling crown images
  - best when the whole architecture should stay visible
  - keeps architecture-oriented outputs and visual evidence

If the high-level `measure` command does not expose a specific RVE argument, use:

```powershell
<plugin-root>\bin\root-measure.cmd raw -- <rv.exe arguments>
```

Check scale and segmentation on a single scan before processing a batch. Replace paths, DPI and pixels per millimeter with values for your images.

#### First Run On Your Own Data

You can ask Codex:

```text
Use Root Measure to analyze D:\data\scans. The scan scale is 600 DPI.
```

If you are unsure which settings to use:

```text
Start the Root Measure guided workflow.
```

Equivalent commands:

```powershell
<plugin-root>\bin\root-measure.cmd wizard
<plugin-root>\bin\root-measure.cmd measure --input D:\data\scans --dpi 600 --preset broken-roots
<plugin-root>\bin\root-measure.cmd measure --input D:\data\roots --pixels-per-mm 13.27 --preset whole-root
```

For new user data, you usually do not have an expected CSV. Root Measure focuses
on measurement and quality control: image count, scale, exact command arguments,
output rows, generated viewer, intermediate images, and logs.

## Outputs

Each high-level run writes a run folder. By default, Codex places it next to
the input path under `root-measure-results\root-measure-<timestamp>`. Important
files include:

- `features.csv`: measurement table
- `viewer.html`: local review page
- `viewer-data.json`: data used by the viewer
- `run_manifest.json`: inputs, parameters, tool hashes, and artifacts
- `rv.stdout.txt`, `rv.stderr.txt`, `rv.log`: execution logs
- segmentation and feature overlay images

Useful commands:

```powershell
<plugin-root>\bin\root-measure.cmd runs --path D:\data\scans --limit 10
<plugin-root>\bin\root-measure.cmd inspect --run <run-folder>
<plugin-root>\bin\root-measure.cmd doctor
```

### Traits

Root Measure writes `features.csv` from the RVE output. The exact columns depend
on image type, scale, and CLI parameters. Common outputs include:

- root length, surface area, projected area, and volume
- root tips, branch points, and branching frequency
- average, median, and maximum diameter
- diameter-binned length, area, surface area, and volume
- run diagnostics such as file name, ROI, and computation time

Note: `Computation.Time.s` is runtime, not a biological trait. Provide correct
`DPI` or `pixels/mm` before interpreting `mm`, `mm2`, or `mm3` as physical units.

## Measurement Limits

Use a scale that matches the scans you actually analyze. Without a reference table, inspect image counts, overlays, output rows and run parameters. A numerical reproduction claim requires a comparable baseline.

## Reproduction and Advanced Usage

### Public Reproduction

Use reproduction mode only when you have an expected CSV or a previous baseline.
Root Measure can compare generated `features.csv` to expected results and report
exact matches or differences.

```powershell
<plugin-root>\bin\root-measure.cmd compare --actual <features.csv> --expected <expected.csv> --key File.Name
```

If expected rows contain duplicate `File.Name` values:

```powershell
<plugin-root>\bin\root-measure.cmd compare --actual <features.csv> --expected <expected.csv> --key File.Name --duplicate-key-mode BestMatch
```

The GitHub `imageexamples` are smoke tests, not numeric oracles. Do not claim
official agreement unless `compare` has checked the generated table against the
expected CSV.

More details: [docs/reproducibility.md](docs/reproducibility.md).

### Documentation

- [docs/installation.md](docs/installation.md): Codex installation and known
  install pitfalls
- [docs/usage.md](docs/usage.md): everyday measurement workflow
- [docs/reproducibility.md](docs/reproducibility.md): expected CSV comparison and
  public-data reproduction
- [docs/reproducibility-gotchas.md](docs/reproducibility-gotchas.md): detailed
  validation pitfalls

### Full Tutorial

For the longer GitHub Pages tutorial with step-by-step usage notes, parameter
guidance, and reproducibility records, visit:

- [https://rimagination.github.io/root-measure/](https://rimagination.github.io/root-measure/)

### Overview

`root-measure` is built for requests like:

```text
Use Root Measure to analyze this folder of root images. The scan scale is 600 DPI.
```

It keeps the scientific core fixed:

- RhizoVision Explorer CLI remains the measurement engine
- the Codex plugin handles install discovery, parameter guidance, run evidence,
  and troubleshooting
- a unified CLI gives agents and advanced users a stable interface
- `raw --` preserves full passthrough access to `rv.exe` arguments

## References

- RhizoVision Explorer: [https://www.rhizovision.com/](https://www.rhizovision.com/)
- RhizoVision Explorer GitHub:
  [https://github.com/predictivephenomics/RhizoVisionExplorer](https://github.com/predictivephenomics/RhizoVisionExplorer)
- Seethepalli, A. et al. (2021). RhizoVision Explorer: open-source software for
  root image analysis and measurement standardization. AoB PLANTS, 13(6), plab056.
  [https://doi.org/10.1093/aobpla/plab056](https://doi.org/10.1093/aobpla/plab056)
- RhizoVision Explorer Zenodo release:
  [https://doi.org/10.5281/zenodo.3747697](https://doi.org/10.5281/zenodo.3747697)

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Froot-measure&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Froot-measure&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Froot-measure&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/root-measure">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Froot-measure&type=date&legend=top-left)
