# Support repository for Founder Diet Study

This repo describes data, raw and harmonized,
for the FounderDietStudy app.
Data are in the `adattie`​ partition of the
[UW-Madison ResearchDrive (RD)](https://it.wisc.edu/services/researchdrive/).
This information can be find in
<https://github.com/AttieLab-Systems-Genetics/founder_diet_study>
and cloned in the ResearchDrive folder.

The code evolved over time from a simple script to a suite of packages hosted on GitHub.
[foundrShiny](https://byandell-sysgen.github.io/foundrShiny/DEVELOPER.html)
builds the app, which is deployed via
[AttieLab-Systems-Genetics/FounderDietStudy](https://github.com/AttieLab-Systems-Genetics/FounderDietStudy)
to the connect server.
The data are harmonized via this repo using
[foundrHarmony](https://byandell-sysgen.github.io/foundrHarmony/articles/devel_guide/).
I have not tried to rebuild the data from scratch for quite some time.

## How FounderDietStudy repo works

The repo
[AttieLab-Systems-Genetics/FounderDietStudy](https://github.com/AttieLab-Systems-Genetics/FounderDietStudy)
has a couple steps.

* harmonize data with
[FounderDietStudy/DataHarmony.Rmd](https://github.com/AttieLab-Systems-Genetics/FounderDietStudy/blob/main/DataHarmony.Rmd)
using tools in repo
[foundrHarmony](https://github.com/AttieLab-Systems-Genetics/foundrHarmony)
  * Read raw data from `RD/adattie/General/founder_diet_study/RawData`
  * (See [RawData/source.csv](RawData/source.csv) for location of raw data.)
  * Save raw data to `RD/adattie/General/founder_diet_study/HarmonizedData`
* deploy [FounderDietStudy/deployNew/app.R](https://github.com/AttieLab-Systems-Genetics/FounderDietStudy/blob/main/deployNew/app.R)
  * Make sure most recent versions of these data are in the parent directory: `RD/adattie/General/founder_diet_study`
  and use them to create local copies of RDS files in `FounderDietStudy/deployNew`.
    * `traitData.rds`
    * `traitSignal.rds`
    * `traitStats.rds`
    * `traitModule.rds`
  * Use [FounderDietStudy/deployNew/appSetup.R](https://github.com/AttieLab-Systems-Genetics/FounderDietStudy/blob/main/deployNew/appSetup.R) to get local copies.
  * Publish using `Posit Connect`.
  
## Data and Code Summary

The repo is connected to raw and harmonized data archived in
[ResearchDrive](https://it.wisc.edu/services/researchdrive/)
at
`adattie/General/founder_diet_study`.
The interactive app
<https://connect.doit.wisc.edu/FounderDietStudy/> (limited access) is housed on the
[UW-Madison Data Science Platform (Posit Connect)](https://it.wisc.edu/services/data-science-platform-posit-connect/).
The code to harmonize data and deploy the app is found in
[AttieLab-Systems-Genetics/FounderDietStudy](https://github.com/AttieLab-Systems-Genetics/FounderDietStudy).
This relies on Brian Yandell's suite of R `foundr` packages
(see <https://github.com/byandell-sysgen/> under "Founder repos").

* [AttieLab-Systems-Genetics/FounderDietStudy](https://github.com/AttieLab-Systems-Genetics/FounderDietStudy): harmonize Founder Diet Study data
* [byandell-sysgen/foundrShiny](https://byandell-sysgen.github.io/foundrShiny/DEVELOPER.html): build Shiny app for `FounderDietStudy` and `FounderCalciumStudy`
* [byandell-sysgen/foundrHarmony](https://byandell-sysgen.github.io/foundrHarmony/articles/devel_guide/): harmonize data scripts for `FounderDietStudy` and `FounderCalciumStudy`
* [byandell-sysgen/foundr](https://byandell-sysgen.github.io/foundr/): support routines for `foundr` suite

## Interactive App

* <https://connect.doit.wisc.edu/FounderDietStudy/>: interactive app on RStudio Connect
* [app.R](https://github.com/AttieLab-Systems-Genetics/FounderDietStudy/blob/main/deployNew/app.R): code for app
* [foundrDietStudy.R](https://github.com/AttieLab-Systems-Genetics/FounderDietStudy/blob/main/foundrDietStudy.R): support code for app
* <https://github.com/AttieLab-Systems-Genetics/foundr>: support package for app

## Support Rmarkdown Document

These may need some updating in future.

* [FounderDietStudy_Data.Rmd](https://github.com/AttieLab-Systems-Genetics/FounderDietStudy/blob/main/FounderDietStudy_Data.Rmd): Harmonize raw data for further analysis.
* [FounderDietStudy.Rmd](https://github.com/AttieLab-Systems-Genetics/FounderDietStudy/blob/main/FounderDietStudy.Rmd): initial study of founder diet study
* [FounderDietStudy_cor.Rmd](https://github.com/AttieLab-Systems-Genetics/FounderDietStudy/blob/main/FounderDietStudy_cor.Rmd): correlation study across founders
* [FounderDietExplore.Rmd](https://github.com/AttieLab-Systems-Genetics/FounderDietStudy/blob/main/FounderDietExplore.Rmd)

## Archived Data

Data are archived in [ResearchDrive](hhttps://it.wisc.edu/services/researchdrive/) with access via Attie Lab. They include the following:

* RawData
  * Data collated by Mark Keller. Much copied from [Founder diet data Google Drive](https://drive.google.com/drive/u/1/folders/1v2xyz0s0ELYkEwMdEOMjAvLVWJA1OkGG).
* HarmonizedData
  * Beginnings of harmonized data developed by Brian Yandell. See [DEVELOPER.md](DEVELOPER.md) for data lakehouse schemas and Parquet conversion documentation.

## RawData Folder

* **`Annotation/`**
  * Mouse metadata and sample annotation tables (`mouse annotations for founder diet study.xlsx`).
* **`Enrich/`**
  * Dynamic plasma tracer enrichment timecourse data (13C and Deuterium labels).
* **`LivMet/`**
  * Liver metabolomics profiles (raw and normalized) with resolved isobaric peaks.
* **`LivRna/`**
  * Liver transcriptomics count matrices, variance-stabilizing transformations (VST/VSD), and sequencing QC reports.
* **`Physio/`**
  * In vivo physiological traits, body weight, ketone levels, and correlation datasets.
* **`PlaMet/`**
  * Plasma metabolomics at baseline (T0) and 120-minute post-challenge timepoints.
* **`WGCNA_modules/`**
  * Co-expression network modules and eigengenes for liver RNA and metabolomics.
* **`source.csv`**
  * Source tracking table mapping data types to collaborator files and Google Drive paths.

## HarmonizedData Folder

* **`Physio/` & `Vivo/`**
  * Standardized in vivo physiological traits, body composition, and metabolic parameters formatted as `Data`, `Signal`, and `Stats` RDS objects.
* **`LivRna/` & `LivIso/`**
  * Harmonized liver gene and isoform expression matrices alongside WGCNA module assignments (`*Module.rds`).
* **`LivMet/` & `Lipid/`**
  * Harmonized liver metabolomics (resolved isobars) and liver lipidomic profiles.
* **`PlaMet/`, `PlaMet0/`, `PlaMet120/`, & `PlaMetAll/`**
  * Standardized plasma metabolomics at baseline (0 min), post-challenge (120 min), and across all timepoints.
* **`Enrich/`, `LivEnrich/`, & `PlaEnrich/`**
  * Harmonized stable isotope (13C, Deuterium) tracer enrichment time series in liver and plasma.
* **`Module/`, `MixMod/`, & `Metab/`**
  * Network module eigengenes, multi-omics mixed modules, and cross-dataset correlation metrics.
* **`Normalized/` & `Unnormalized/`**
  * Normal-scores transformed matrices (RDS, CSV, SQLite) used by the Shiny application and raw comparison sets.
* **`AppSetup/` & `deploy/`**
  * Deployment scripts, configuration (`appSetup.R`), and documentation for the interactive RStudio Connect app.
  * Refer to more recent [deployNew](https://github.com/byandell-sysgen/FounderDietStudy/tree/main/deployNew) for current deployment.
* **`R/`**
  * Modular R scripts used to harmonize and transform raw datasets into standardized structures.
  * See [foundrHarmony](https://github.com/byandell-sysgen/foundrHarmony) for current schema.
* **Root RDS Files (`traitObject.rds`, `liverObject.rds`, `PhysMixObject.rds`)**
  * High-level composite multi-omics objects combining data, statistics, and signals for interactive visualization.

## Symbolic Links

The full copies of these documentation and metadata files are stored in the `GitHub` folder (there are no symbolic links inside `GitHub/`).
Each file has a
[symbolic link](https://www.computerhope.com/jargon/s/symblink.htm)
outside `GitHub/` in the `founder_diet_study` folder (or subfolder),
keeping the canonical copies version-controlled in `GitHub/` while making them easily accessible as mirrors in `founder_diet_study`, `RawData`, and `HarmonizedData`.
The symbolic links were created in Linux/MacOS from `founder_diet_study` using the following commands:

```bash
ln -s GitHub/README.md README.md
ln -s GitHub/DEVELOPER.md DEVELOPER.md

cd RawData
ln -s ../GitHub/RawData/README.md README.md
ln -s ../GitHub/RawData/source.csv source.csv

cd ../HarmonizedData
ln -s ../GitHub/HarmonizedData/README.md README.md
```

* [README.md](README.md)
* [DEVELOPER.md](DEVELOPER.md)
* [RawData/README.md](RawData/README.md)
* [RawData/source.csv](RawData/source.csv)
* [HarmonizedData/README.md](HarmonizedData/README.md)

Brian S. Yandell <brian.yandell@wisc.edu> 30 January 2023; revised 9 December 2026.
