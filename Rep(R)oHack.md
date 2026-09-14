These checklists help us ensure our work is reproducible. We have separate checklists for [code products](https://github.com/IGE-OPERA/ige-opera-wiki/wiki/Rep(R)oHack#code-product) and [scientific papers](https://github.com/IGE-OPERA/ige-opera-wiki/wiki/Rep(R)oHack#scientific-paper).

## Code product


## Scientific paper

This checklist helps ensure your paper includes all code, data, and other information a reader would need to check your work and reproduce your results.

### Paper text

- [ ] Includes a data availbility statement with DOI(s)
- [ ] Includes a code availbility statement with DOI(s)
  - [ ] [level 2] Includes link to specific version of code repo (commit hash / release / tag) (for ease of use)
- [ ] Paper is archived in HAL / other
  - [ ] [level 2] Paper is published open-access in non-open-access journal
  - [ ] [level 2] Paper is published in an open-access journal (all papers free for readers)
  - [ ] [level 3] Paper is published in an an open-access diamond journal (all papers free for authors + readers)

### Paper data

#### Data for figures / tables

- [ ] DOI for zenodo record with data needed for all figures / tables
- [ ] README / description
  - [ ] Listing authors / paper reference
  - [ ] Describing variables + their units
  - [ ] Describing how data were produced
  - [ ] [level 2] Changelog (if relevant)
- [ ] [level 2] Follow CF conventions

#### Simulation output data

- [ ] DOI for zenodo record or public data warehouse (e.g. Copernicus)
- [ ] Citation for data paper (if applicable)
- [ ] [level 2] Scripts used to download / access data from data warehouse
- Data:
  - [ ] Are stored in standard standard file format (e.g. netCDF)
  - [ ] Are documented (e.g. README file)
    - [ ] Date, time, location
    - [ ] Description of variables + their units
    - [ ] Description of simulation configuration, parameters, etc.
    - [ ] Description of thermodynamical/dynamical constants (g, cp, reference pressure/enthalpy etc)
    - [ ] Description of thermodynamical formulations (anelastic, Boussinesq, EOS etc)
    - [ ] Simulation grid (if needed)
  - [ ] [level 2] Follow CF conventions

#### Simulation input data

- Forcings / initial conditions / boundary conditions
  - [ ] DOI or version of warehoused data
  - [ ] README / description
  - [ ] [level 2] Scripts used to download / access data from data warehouse
- Other input data
  - [ ] DOI or version of warehoused data
  - [ ] README / description
  - [ ] [level 2] Scripts used to download / access data from data warehouse

#### Observations / other data

- [ ] DOI for zenodo record or public data warehouse (e.g. Copernicus)
- [ ] Citation for data paper (if applicable)
- Data:
  - [ ] Are stored in standard standard file format (netCDF, csv, etc.)
  - [ ] Are documented (e.g. README file)
    - [ ] Date, time, location
    - [ ] Description of variables + their units
    - [ ] Description of sampling methods / instruments / etc.
  - [ ] [level 2] Follow CF conventions

### Paper code

All:
- [ ] [level 2] Languages are free and open (e.g. not MATLAB)
- [ ] [level 2] Code has a LICENSE accepted by journal
- [ ] [level 2] Code is archived in Software Heritage

#### Code for figures / tables

- DOI of record with:
  - README explaining how to produce results / figures
  - Analysis scripts
  - Single automated script that produces all results / figures (workflow)
  - [level 2?] Description of analysis environment
    - [level 3] Environment / container / etc. for running analysis scripts
- [level 2] Link to specific version of code repro (commit hash / release / tag) with analysis scripts (for ease of use)

#### Model code

- [ ] DOI of zenodo record / official repository of model source code
- [ ] DOI for patch(es) specific to this paper
- [ ] [level 2] Link to specific version of code repro (commit hash / release / tag) for model source / patches (for ease of use)
- [ ] [level 2] Compilation instructions for building model from source
- [ ] [level 3] Environment / container / etc. for compiling

#### Simulation configurations

- DOI of record with:
  - README explaining how to run
  - NAMELIST files etc.
  - Scripts to launch all simulations
    - [level 3] Single automated script that runs all simulations (workflow)
  - Description of simulation environment
    - [level 3] Environment / container / etc. with compiled model for running simulations
- [level 2] Link to specific version of code repro (commit hash / release / tag) with simulation scripts / configurations (for ease of use)

#### Preprocessing code

- DOI of record with:
  - README explaining preprocessing steps
  - Preprocessing scripts
    - [level 2] Single automated script that runs all preprocessing (workflow)
  - [level 2?] Description of preprocessing environment
    - [level 3] Environment / container / etc. for running preprocessing scripts
- [level 2] Link to specific version of code repro (commit hash / release / tag) with preprocessing scripts (for ease of use)
