# 🗃️ Delayed-Time Metadata Files
For delayed-time processing, you must update the global metadata files stored directly within the repository structure. This can be already done at sea.

* **Repository Directory Root:** `m_moorproc_toolbox/metadata/cal_coef/osnap/`
```diff
-need finishing to edit this section - KB 30/06/26
```
---

## 🪢 1. Deployment Depths
For each new project deployment cruise period, create a new file containing the deployment depths of each instrument used. 

* **Filename Pattern**: `osnapX_deploymentdepths.dat`, where `X` refers to project deployment period.
* **Purpose:** Lists all the instruments on every mooring deployed within the deployment period XX. Can be created by using the info.dat file for the respected moorings in <moordatadir>/proc/<mooring_id>/.
* **Example:** [osnap7_deploymentdepths.dat](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/main/metadata/cal_coef/osnap/osnap7_deploymentdepths.dat)

---

## Cruise id and project deployment cruise period
You must manually add the new cruise information to the following tracking spreadsheets within the same directory:

* **File: ** `cruise_id.cvs`
* **Action Required:** Open [cruise_id.csv](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/main/metadata/cal_coef/osnap/cruise_id.csv) and append a new entry line.
* **Data Fields:** 
  1. The official cruise alphanumeric string (e.g., `dy174`).
  2. A unique sequential integer identifier mapped to the cruise.

## Mooring name and the associated deployment and recovery cruise number
⚓`microcat_calib_cruise.csv`
* **Action Required:** Open this file and append the unique mooring configuration details.
* **Data Fields:** Registered list mapping the unique `$moorname` tracking strings to their assigned calibration databases.
