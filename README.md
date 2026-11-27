[![DOI](https://zenodo.org/badge/669738841.svg)](https://zenodo.org/doi/10.5281/zenodo.12593823)

# Atmospheric Science Toolbox

A collection of tools, auxiliary data, and helper scripts for atmospheric modeling and data processing, with a focus on preparing input data for the **WRF** and **WRF/Chem** models.

Each tool lives in its own folder and is self-contained. Most of them have their own `README.md` with detailed instructions.

## Contents

| Tool | Folder | Language | What it does |
|------|--------|----------|--------------|
| [ERA5 download manager](era5/) | `era5/` | Python | Downloads ERA5 surface and pressure-level reanalysis data with the variables WRF needs |
| [GFS download manager](gfs_download_manager/) | `gfs_download_manager/` | Bash | Downloads today's GFS 0.5° forecast GRIB2 files from NCEP, retrying until each file is available |
| [Satellite overpass calculator](satellite_overpassing_calculator/) | `satellite_overpassing_calculator/` | Python | Finds the times a satellite passes over a geographical area (about 60 satellites listed) |
| [Evapotranspiration (ETo)](evapotranspiration/) | `evapotranspiration/` | NCL | Calculates reference evapotranspiration with the FAO-56 Penman–Monteith equation |
| [WRF/Chem tools](wrfchem_tools/) | `wrfchem_tools/` | Bash, NCL, Make | Helpers and namelists for `prep_chem_sources`, `mozbc`, `anthro_emiss`, and dust simulations |
| [WRF vegetation plot](wrf_ncl/) | `wrf_ncl/` | NCL | Plots the green vegetation fraction (`GREENFRAC`) from a WPS `geo_em` file |
| [NetCDF-Java array analysis](java/array_analysis/) | `java/array_analysis/` | Java | Notes and example on reading and subsetting NetCDF arrays with NetCDF-Java |

## Tools in detail

### ERA5 download manager — `era5/`
- `era5_surface.py` — single-level (surface) ERA5 fields
- `era5_level.py` — pressure-level ERA5 fields

Edit the dates, times, and geographical domain in the scripts, then run them with Python. The variable lists are already set to what WRF requires.

**Needs:** the `cdsapi` Python package and a [CDS API key](https://cds.climate.copernicus.eu/how-to-api) in `~/.cdsapirc`.
See [`era5/README.md`](era5/README.md).

### GFS download manager — `gfs_download_manager/`
`gfs_download_manager.sh` downloads GFS forecast files for the current day. Set the forecast cycle (`gfs_start_hour`: 0, 6, 12, or 18), the interval (`gfs_hour_interval`: 3 or 6), and the run length (`total_run_hours`) at the top of the script, then run:

```bash
./gfs_download_manager.sh
```

If a file is not on the server yet, the script keeps retrying until it appears. Progress is written to a `log` file.

**Needs:** `bash` and `wget`.
See [`gfs_download_manager/README.md`](gfs_download_manager/README.md).

### Satellite overpass calculator — `satellite_overpassing_calculator/`
Calculates when a satellite passes over a chosen area. Set the time range, domain, and satellite index in `input.yaml` (the available satellites are listed in `satellite_names.yaml`), then run:

```bash
python calculator.py
```

The results are written to `overpassing_times_<satellite>.txt` as `YYYYDDD_HHMM` (year + day of year + time).

**Needs:** `pyorbital` and `pyyaml`.

### Evapotranspiration — `evapotranspiration/`
`eto.ncl` computes daily reference evapotranspiration (ETo) from the FAO-56 Penman–Monteith equation, using NCL's built-in `*_fao56` functions. Set the station's day of year, latitude, elevation, pressure, wind, temperature, and humidity at the top of the script.

```bash
ncl eto.ncl
```

**Needs:** [NCL](https://www.ncl.ucar.edu/).

### WRF/Chem tools — `wrfchem_tools/`
| Subfolder | Contents |
|-----------|----------|
| [`prep_chem_sources/`](wrfchem_tools/prep_chem_sources/) | `set_prepchem_input.sh` builds `prep_chem_sources.inp` from your `namelist.wps`; also includes an example `include.mk` for gfortran and sample WRF/WPS namelists |
| [`mozbc/`](wrfchem_tools/mozbc/) | `set_mozbc_input.sh` builds `mozbc.inp` from your `namelist.input` and a WACCM file, for chemical initial and boundary conditions |
| [`anthro_emiss/`](wrfchem_tools/anthro_emiss/) | A working `Makefile` for the `anthro_emiss` utility |
| [`dust/`](wrfchem_tools/dust/) | A sample `namelist.input` for dust runs, and a new **West Asia dust source** dataset (`DS.nc`) with an NCL script that adds it to a WPS `geo_em` file |

> **Warning:** `westasia_dustsource_implementation.ncl` overwrites your `geo_em` file. Make a backup first.

See [`wrfchem_tools/README.md`](wrfchem_tools/README.md) and the READMEs in each subfolder.

### WRF vegetation plot — `wrf_ncl/`
`wrf_vegetation.ncl` plots the green vegetation fraction from `geo_em.d01.nc` using the WRF NCL libraries.

### NetCDF-Java array analysis — `java/array_analysis/`
`ERA.java` and its README show how to read an ERA5 variable with [NetCDF-Java](https://docs.unidata.ucar.edu/netcdf-java/current/userguide/) and how `origin` and `size` select a subset of a multidimensional array.

## Requirements at a glance

| Tool | Requirements |
|------|--------------|
| ERA5 | Python 3, `cdsapi`, CDS account |
| GFS | Bash, `wget`, internet access to `ftp.ncep.noaa.gov` |
| Satellite overpass | Python 3, `pyorbital`, `pyyaml` |
| NCL scripts | NCL (`$NCARG_ROOT` set) |
| WRF/Chem tools | Bash, a WRF/Chem installation and its pre-processors |
| Java | Java JDK, NetCDF-Java library |

## Related publications

- Nikfal, A. and Karimi, M.A., 2024. *Operational workflow to simulate biophysical variables, based on the coupled WRF/SEBAL models.* Computers and Electronics in Agriculture, 222, 109003. (Please cite this paper when using the GFS download manager.)
- West Asia dust source: [Iranian Journal of Geophysics](https://www.ijgeophysics.ir/article_138601.html?lang=en)

## Citation

If this repository helps your work, please cite it using its Zenodo DOI:
[10.5281/zenodo.12593823](https://zenodo.org/doi/10.5281/zenodo.12593823)

## Contributing

Issues and pull requests are welcome. If you add a new tool, put it in its own folder with a short `README.md` that explains what it does, what it needs, and how to run it.

## Contact

Amirhossein Nikfal — [github.com/anikfal](https://github.com/anikfal)
