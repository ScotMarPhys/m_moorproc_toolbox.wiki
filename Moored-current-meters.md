# Moored current meters

```diff
- This page is work in progress - rewrite from moored microcats to moored current meter processing
```

Processing of moored Nortek Aquadopps (current meters) after recovery at sea allows you to have a first look at the performance of the instruments and data quality and prepare the data for delayed time processing.

This page describes the first two steps to process moored current meter after recovery:
* Stage 1: Conversion from instrument format to standard rodb format
* Stage 2: Trimming of data record, basic statistics and summary plots

Both steps are called within one wrapper function.

> 💡 **Tip:** To track your progress, all at-sea moored sensor processing steps are listed in the `<cruise>_m_moorproc.docx` logsheet. You can download a blank template in [/Documents/logsheets_blank/](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/feature/pre_dy214_yk_improvements/Documents/logsheets_blank/). **Do not edit the file directly in the repository;** create a copy on your local machine or cruise folder before editing.

> 💡 **Note:** Other current meter types (e.g., `rcm11`) can be processed with this toolbox. Review `m_moorproc_toolbox/code/stage1/` for all supported instruments. 
> * **For the `rcm11`:** Processing files already exist, but you must ensure it is added as a case in `moor_inoutpaths.m` and that the code was revised to integrate with `moor_inoutpaths.m` using the Nortek template format.
> * **For new instruments:** Add a new case in `moor_inoutpaths.m` and update the stage 1–3 code to utilize the `MOORPROC_G` global variable, using the Nortek scripts as a template.

---

## Preparations

* **Software Environment:** Ensure Matlab is open and set up. All relevant toolboxes should be added to your paths, and you should have a global variable `MOORPROC_G` containing all relevant directory information. To set Matlab up, follow the instructions [here](At-Home-&-Local-Setup).
* **Metadata:** Ensure all metadata files are correctly created as described [here](Metadata-Files). The following file must be created:
  * `<moor>info.dat` in the directory `<MOORPROC_G.moordatadir>/proc/<moor>/`
  * `<moor>_filenames.txt in directory `<MOORPROC_G.moordatadir>/raw/<cruise>/{nortek,nor}/`

Example of rteb1_07_2022_filenames.txt (at cruise DY181)
11034 11034_data.dat
6242 6242_data.dat
6273 6273_data.dat
8364 8364_data.dat
9822 9822_data.dat
9853 9853_data.dat

* **Data Input Folders:** Ensure input files are stored in the correct data folders as set up in global Matlab variable `MOORPROC_G`. Details about the suggested directory tree can be found [here](Directory-Tree-Standards):
  * **Raw Nortek Aquadopp data:** Ensure the raw moored current meter files (`.dat`, `.aqd` and `.hdr` ) are stored in the correct input directory:
      * You have two options `MOORPROC_G.moordatadir/raw/<cruise>/nor/` or `MOORPROC_G.moordatadir/raw/<cruise>/nortek/`. Create this directory if needed. 
      * Rename the raw files to `<serialnumber>_data` (e.g., `11024_data.aqd`).

---
### Placeholder & Variable Definitions

| Variable | Description | Example / Usage |
| :--- | :--- | :--- |
|`<moor_name>` | Name of mooring site | e.g., `rteb1` |
| `<deployment_period>` | Specific iteration number for an individual mooring site. | Format: `07` (7th deployment) |
| `<moor>` | Unique identifier string combining mooring name, period, and year. | `<moor_name>_<deployment_period>_<year_of_deployment>` (e.g., `rteb1_07_2022`). |
| `<cruise>` | The identifier code for the specific research cruise. | `jr238` or `dy181` |
| `<serialnumber>` | The unique factory serial number of the instrument. | e.g., `11024` |

---

## At-Sea - Overview

Moored current meter processing after the mooring recovery is performed by calling one script in the MATLAB prompt:
```matlab
>> process_nors # calls stage 1:nortek2rodb_01 and stage 2:nortek_raw2use_02 processing scripts
```

>💡 **Tip:** Input and output paths and filenames are set in `moor_inoutpaths.m` under {'nor','nortek'}.

####  process_nors.m
The script process_nors.m 
* converts the raw data to RDB formatted file for an entire mooring (stage 1 processing) by calling the function `nortek2rodb_01`
* 

The script `<MOORPROC_G.progdir>/stage1/microcat/mc_call_2.m` loads:
* The raw MicroCAT data located in `<MOORPROC_G.moordatadir>/raw/<cruise>/microcat/` (or `<MOORPROC_G.moordatadir>/raw/<cruise>/microcat/<moor>/`, either option works)
* The mooring specific metadata file `<moor>info.dat` located in `<MOORPROC_G.moordatadir>/proc/<moor>/`.

The script automatically creates and writes the output directory `<MOORPROC_G.moordatadir>/proc/<moor>/microcat/` and stores raw rodb files `moor_<serialnumber>.raw` and any output from the raw2rodb conversion in `stage1_log_<moor>.log`.

The script displays a temporary figure of all instrument variables for a quick review. The figure is not saved.

####  microcat_raw2use_003_with_ODO.m
The script `microcat_raw2use_003_with_ODO.m` undertakes the following processing steps:
* **Trimming:** Removes launch and recovery periods.
* **Cleaning:** Despikes data and populates time gaps with dummy values.
* **Exporting:** Saves output to an RODB file.

>*Note: Manual despiking can optionally be applied.*


The script creates and writes the output directories and stores:
* Stage 2 field `moor_<serialnumber>.use` and a summery of processing steps `stage2_log_<moor>.log` in `<MOORPROC_G.moordatadir>/proc/<moor>/microcat/`.
* Summary plots, including 2-day low-pass plots in `<MOORPROC_G.reportdir>/datareports/figs/stage2/`. 

> 💡 **Tip:** Before running, check that the deployment time and recovery time are accurate in the corresponding `<moor>info.dat` file.

---

## At-Sea - Practical Example in MATLAB