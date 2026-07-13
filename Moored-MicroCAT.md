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
  * **Raw MicroCAT:** Ensure the raw MicroCAT files (`.hex`, `.cnv`, `.xml`, `.xmlcon`, etc.) from the calibration dip are stored in the directory `MOORPROC_G.moordatadir/raw/<cruise>/microcat_cal_dip/cast<cast_number>` (e.g., `.../cast2`). Create this directory if needed. Rename the raw `.cnv` files to `<serialnumber>_cal_dip_data.cnv` (e.g., `371234_cal_dip_data.cnv`).
  * **Current Cruise CTD:** Store the CTD files (`<cast_number>_raw.nc` and `<cast_number>_psal.nc`) from the current cruise in `MOORPROC_G.ctddatadir`. These files might be uncalibrated or in an intermediate calibration state. If files are not yet created by the ocp_hydro_matlab toolbox, process CTD files or ask CTD operator to do so.
  * **Previous Cruise CTD (optional):** Store pre-deployment CTD files from the previous cruise (`*_1hz.nc`, `*.ros`, and `*_align_ctm.cnv`) in `MOORPROC_G.basedir/cruises/<cruise>/data/ctd`. 
    > 💡 **Note:** Here `<cruise>` refers to the cruise on which the CTD files were collected, not the current cruise. It should be consistent with [cruise_id.txt](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/main/metadata/cal_coef/osnap/cruise_id.csv).

    > 💡 **Note:** These files are required for delayed-mode processing only and can be skipped during the cruise. Staging them now ensures you have them readily available when you begin delayed-mode calibration later.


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