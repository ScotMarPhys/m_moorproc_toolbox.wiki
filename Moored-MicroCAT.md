# Moored MicroCAT

```diff
TODO
- This page is in progress - revise from "Lowered MicroCAT..." to "Moored MicroCAT"
```

Processing of moored MicroCATs after recovery at sea allows you to have a first look at the performance of the instruments and data quality and prepare the data for delayed time processing.

This page describes the first two steps to process moored MicroCATs after recovery:
* Stage 1: Conversion from instrument format to standard Rapid Data Base (RDB) format
* Stage 2: Trimming of data record, basic statistics and summary plots

> 💡 **Tip:** To track your progress, all at-sea moored sensor processing steps are listed in the `<cruise>_m_moorproc.docx` logsheet. You can download a blank template in [/Documents/logsheets_blank/](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/feature/pre_dy214_yk_improvements/Documents/logsheets_blank/). **Do not edit the file directly in the repository;** create a copy on your local machine or cruise folder before editing.


---

## Preparations

* **Software Environment:** Ensure Matlab is open and set up. All relevant toolboxes should be added to your paths, and you should have a global variable `MOORPROC_G` containing all relevant directory information. To set Matlab up, follow the instructions [here](At-Home-&-Local-Setup).
* **Metadata:** Ensure all metadata `info.dat` files are correctly created as described [here](Metadata-Files). The following file must be created:
  * `<moor_id>info.dat` in the directory `MOORPROC_G.moordatadir/proc/<moor>/`
* **Data Input Folders:** Ensure input files are stored in the correct data folders as set up in global Matlab variable `MOORPROC_G`. Details about the suggested directory tree can be found [here](Directory-Tree-Standards):
  * **Raw MicroCAT:** Ensure the raw moored MicroCAT files (`.hex`, `.cnv`, `.xml`, `.xmlcon`, etc.) are stored in the directory `MOORPROC_G.moordatadir/raw/<cruise>/microcat/`. Create this directory if needed. Rename the raw files to `<serialnumber>_data` (e.g., `10519_data.cnv`).
* **Data Output Folders:** Ensure output folder is created. You have two options:
  * `<MOORPROC_G.moordatadir>/raw/<cruise>/microcat/` or
  * `<MOORPROC_G.moordatadir>/raw/<cruise>/microcat/<moor>`


### Placeholder & Variable Definitions

| Variable | Description | Example / Usage |
| :--- | :--- | :--- |
|`<moor_name>` | Name of mooring site | e.g., `rteb1` |
| **Mooring Deployment Period** | Specific iteration number for an individual mooring site. | Format: `07` (7th deployment) |
| `<moor>` | Unique identifier string combining mooring name, period, and year. | `<moor_name>_<deployment_period>_<year_of_deployment>` (e.g., `rteb1_07_2022`). |
| `<cruise>` | The identifier code for the specific research cruise. | `JR238` or `DY181` |
| `<serialnumber>` | The unique factory serial number of the instrument. | e.g., `371234` |

---

## At-Sea - Overview

Moored MicroCAT processing after the mooring recovery is performed by calling two scripts in the MATLAB prompt:
```matlab
>> mc_call_2 # stage 1 processing
>> microcat_raw2use_003_with_ODO # stage 2 processing
```

>💡 **Tip:** Input and output paths and filenames are set in `moor_inoutpaths.m` under `microcat`.

####  mc_call_2.m
The scrip mc_call_2.m converts the raw data to RDB formatted file for an entire mooring (stage 1 processing). 

The script `<MOORPROC_G.progdir>/stage1/microcat/mc_call_2.m` loads:
* The raw MicroCAT data located in `<MOORPROC_G.moordatadir>/raw/<cruise>/microcat/` (or `<MOORPROC_G.moordatadir>/raw/<cruise>/microcat/<moor>/`, either option works)
* The mooring specific metadata file `<moor>info.dat` located in `<MOORPROC_G.moordatadir>/proc/<moor>/`.

The script writes the output directory and stores raw rodb files `moor_<serialnumber>.raw` and any output from the raw2rodb conversion (`stage1_log_<moor>.log`) in `<MOORPROC_G.moordatadir>/proc/$moor/microcat/`.

####  microcat_raw2use_003_with_ODO.m
The scrip `microcat_raw2use_003_with_ODO.m` is loading the stage 1 files and generates stage 2 files, with launching and recovery periods removed.

The script writes the output directories and stores:
* stage 2 field `moor_<serialnumber>.use` in `<MOORPROC_G.moordatadir>/proc/$moor/microcat/` (or `<MOORPROC_G.moordatadir>/raw/<cruise>/microcat/<moor>/`, either option works). 
* data overview sheet including basic statistics `stage2_log_<moor>.log` in `<MOORPROC_G.moordatadir>/proc/$moor/microcat/`.
* summary plots, including 2-day low-pass plots in `<MOORPROC_G.reportdir>/datareports/figs/stage2/`. 

> 💡 **Tip:** Before running, check that the deployment time and recovery time are accurate in the corresponding $<MOORPROC_G.moordatadir>/proc/<moor>/<moor>info.dat file.
