# SWATiverse

**R tools for SWAT+ modelling – from input maps to calibrated models and scenarios.**

SWATiverse is the shared home of open-source R packages for the
[SWAT+](https://swat.tamu.edu/software/plus/) model. The packages cover the whole
modelling chain: building the model, preparing inputs, checking it, calibrating it
and simulating management scenarios. You can use them on their own or together.

> **Note:** The packages are being moved here from their original repositories.
> Until the move is complete, some links below may not work yet.

## Packages

| Package | What it does |
|---|---|
| [SWATbuildR](https://github.com/swativerse/SWATbuildR) | Builds a SWAT+ model from GIS layers: land and water objects, connectivity, terrain, HRUs and the SWAT+ database |
| [SWATprepR](https://github.com/swativerse/SWATprepR) | Prepares weather data, weather generator statistics, atmospheric deposition and point sources |
| [SWATfarmR](https://github.com/swativerse/SWATfarmR) | Writes management schedules (tillage, fertilisation, planting, harvest) for every field |
| [SWATreadR](https://github.com/swativerse/SWATreadR) | Reads and writes SWAT+ input files |
| [SWATdoctR](https://github.com/swativerse/SWATdoctR) | Checks the model setup with diagnostic runs and plots |
| [SWATrunR](https://github.com/swativerse/SWATrunR) | Runs SWAT+ in parallel with different parameter sets and collects the results |
| [SWATtunR](https://github.com/swativerse/SWATtunR) | Calibration: parameter sampling, goodness-of-fit and ranking |
| [SWATmeasR](https://github.com/swativerse/SWATmeasR) | Simulates natural water retention measures and management scenarios |

**Typical order in a SWAT+ study:**

1. Build the model – SWATbuildR
2. Add weather and other inputs – SWATprepR
3. Add field management – SWATfarmR
4. Check the setup – SWATdoctR
5. Run and calibrate – SWATrunR + SWATtunR
6. Simulate measures and scenarios – SWATmeasR

A portable Windows workflow that connects all packages (with R, RStudio and SWAT+
included) is being prepared and will be published here.

## Installation

```r
# install.packages("remotes")
remotes::install_github("swativerse/SWATfarmR", ref = remotes::github_release())
```

Replace `SWATfarmR` with the package you need.

## SWAT+ versions

The packages are being updated for SWAT+ revision 62. Our aim is to support the
current and the previous SWAT+ version. A compatibility table will follow.

## Getting help

Found a bug or have a question? Open an issue in that package's repository.
Please include your R version, package version, SWAT+ version and the error message.

## Contributing and joining

We welcome new contributors and new packages for SWAT+. If you'd like to add your
package, [open an issue here](https://github.com/swativerse/.github/issues) and tell
us what it does and who maintains it. All changes to packages go in through pull
requests.

## Team

- [Svajūnas Plungė](https://github.com/biopsichas) – SGGW, Poland
- [Mohammadreza Einikarimkandi](https://github.com/MR-Eini) – SGGW, Poland
- Mikołaj Piniewski – SGGW, Poland
- [Moritz Shore](https://github.com/moritzshore) – NIBIO, Norway
- [Michael Strauch](https://github.com/michstrauch) – UFZ, Germany
- [Christoph Schürz](https://github.com/chrisschuerz) – original author

## History and credits

Many of these packages were originally created by **Christoph Schürz** within the
EU project OPTAIN. SWATiverse continues his work as a joint effort of several
institutions. Development currently continues within the CREATE project (Water4All).

## Key publications

- Schürz et al. (2022). OPTAIN modelling protocols, Part 1. [doi:10.5281/zenodo.7462415](https://doi.org/10.5281/zenodo.7462415)
- Plunge et al. (2024). SWATdoctR. *Environmental Modelling & Software*. [doi:10.1016/j.envsoft.2023.105878](https://doi.org/10.1016/j.envsoft.2023.105878)
- Plunge et al. (2024). SWATprepR. *Environmental Sciences Europe*. [doi:10.1186/s12302-024-00873-1](https://doi.org/10.1186/s12302-024-00873-1)
- Piniewski et al. (2026). Enhanced crop calibration. *Environmental Modelling & Software*. [doi:10.1016/j.envsoft.2025.106794](https://doi.org/10.1016/j.envsoft.2025.106794)
- Plunge et al. (2026). SWATtunR. *Environmental Modelling & Software*. [doi:10.1016/j.envsoft.2026.107014](https://doi.org/10.1016/j.envsoft.2026.107014)

All packages are open source. See each repository for its licence.
