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
  * `<moor>_filenames.txt` in directory `<MOORPROC_G.moordatadir>/raw/<cruise>/<datatype>/` where `<datatype>` can be `nor` or `nortek`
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
| `<datatype>` | Brand of current meter. For Nortek Auqadopp you have two options | `nor` or `nortek` |

---

## At-Sea - Overview

Moored current meter processing after the mooring recovery is performed by calling one script in the MATLAB prompt:
```matlab
>> process_nors # calls stage 1:nortek2rodb_01 and stage 2:nortek_raw2use_02 processing scripts
```

>💡 **Tip:** Input and output paths and filenames are set in `moor_inoutpaths.m` under {'nor','nortek'}.

####  process_nors.m
The script process_nors.m 
* calls the function `nortek2rodb_01` to perform stage 1 processing
* calls the function `nortek_raw2use_02` to perform stage 2 processing

The script `<MOORPROC_G.progdir>/stage1/nor/nortek2rodb_01.m` loads:
* The raw Nortek data located in `<MOORPROC_G.moordatadir>/raw/<cruise>/<datatype>/`
* The mooring specific metadata file `<moor>_filenames.txt` containing the serial numbers and Nortek raw file names located in the same directory as the raw data.

The script automatically creates and writes the output directory `<MOORPROC_G.moordatadir>/proc/<moor>/<datatype>/` and stores raw rodb files `moor_<serialnumber>.raw` and any output from the raw2rodb conversion in `<moor>_Nortek_stage1.log`.

####  nortek_raw2use_02.m
The script `<MOORPROC_G.progdir>/stage2/nortek`nortek_raw2use_02.m` undertakes the following processing steps:
* **Trimming:** Removes launch and recovery periods.
* **Exporting:** Saves output to an rodb use file.

The script creates and writes the output directories and stores:
* Stage 2 field `moor_<serialnumber>.use` and a summary of processing steps `<moor>_Nortek_stage2.log` in `<MOORPROC_G.moordatadir>/proc/<moor>/<datatype>/`.
* Summary plots, including 2-day low-pass plots in `<MOORPROC_G.reportdir>/datareports/figs/<moor>/stage2/<datatype>`. 

> 💡 **Tip:** Before running, check that the deployment time and recovery time are accurate in the corresponding `<moor>info.dat` file.

---

## At-Sea - Practical Example in MATLAB