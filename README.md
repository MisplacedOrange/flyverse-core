# Flyverse brain model

Flyverse simulates the adult fly connectome. The `flyverse` package contains the connectome readers and the whole-CNS model, including a graded optic lobe and leaky integrate-and-fire central brain and ventral nerve cord.

## Install

```powershell
python -m pip install -e .
```

## Model inputs

Small, versioned reference tables and the download manifest live in `flyverse/data/`. Large connectome releases are not bundled. List the available downloads with:

```powershell
python scripts/fetch_data.py --list
```

Fetch the MaleCNS runtime files with `python scripts/fetch_data.py --malecns`; use `--fafb` or `--banc` for those backends. Set `FLYVERSE_DATA` to the directory where the selected connectome files were saved before loading that dataset. The raw data and compiled caches are kept outside this repository.

## Sources and terms

The code is MIT licensed. Connectome releases and reference tables have separate terms and citations recorded in `flyverse/data/manifest.json` and `CITATION.cff`.