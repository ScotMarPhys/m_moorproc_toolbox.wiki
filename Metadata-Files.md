# 📋 Metadata Files
---
## Naming Conventions and Instrument Codes

* **Project Deployment Period:** Is given as the iteration number of the project deployment period. For example, the osnap deployment period 1 started in 2014 (deployment) and ended in 2015 (recovery). For OSNAP, see [/metadata/cal_coef/osnap](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/main/metadata/cal_coef/osnap) for details.
* **Mooring Deployment Period:** The specific iteration number for an individual mooring site. For example, if a particular mooring is being deployed for the 7th time, its period is `07`. 
  > 💡 **Note:** The mooring deployment period and project deployment period are not always the same. Some mooring sites were established later in the project history and will therefore have lower mooring deployment numbers.
* **Mooring ID:** `<moor>_<deployment_period>_<year_of_deployment>` (e.g., `rteb1_07_2022` refers to mooring RTEB1, deployed for the 7th time in the year 2022).


* **Standard Instrument Codes:**
```text
324: Teledyne RDI ADCP
329: Nortek Signature 55 ADCP
335: Seabird SBE37-ODO MicroCAT
337: Seabird SBE37 MicroCAT
368/370: Nortek Aquadopp
465: Seabird SBE53 Bottom Pressure Recorder
```

---

## Real-time processing
Before running the processing scripts at sea, specific metadata files must be manually populated in their respective directory paths.

### 🔬 1. Caldip Metadata Files

Each calibration dip requires its own unique metadata configuration file.

* **Directory Path:** `<moordatadir>/proc_calib/$cruise/cal_dip/`
* **Filename Pattern:** `cast<cast_number>info.dat` (e.g., `cast2info.dat`). The `<cast_number>` matching string refers to the total consecutive CTD cast number of the cruise (e.g., if CTD cast 2 was the caldip, the file is named `cast2info.dat`).
* **Action required:** Create a new file for each caldip.
* **Purpose:** This file defines the metadata of the caldip cast (location, depth, date, and time window) and maps out the target instrument types, serial numbers, and the target project deployment period.

<details>
<summary><b>Click here to see an example cast2info.dat file</b></summary>

```txt
Mooring            = cast2
Latitude           = 28 44.22 N
Longitude          = 15 47.47 W
WaterDepth         = 3600
StartDate          = 2024/03/28
StartTime          = 15:47 
EndDate            = 2024/03/28 
EndTime            = 19:23
Columns            = z:instrument:serialnumber:deployment
   50   337 4800   1
  100   337 4797   1
  175   337 5984   1
  250   337 4713   1
  325   337 5978   1
  400   337 4799   1
  500   337 3931   1
  600   337 5780   1
  700   337 6122   1
  800   337 5983   1
 1000   337 6322   1
 1200   337 6325   1
 1600   337 6829   1
 1800   337 3484   1
 2000   337 6835   1
```

</details>


### ⚓ 2. Mooring Metadata Control Files

Every individual mooring deployment requires a unique deployment anchor file to initiate the processing pipeline.

* **Directory Path:** `<moordatadir>/proc/<moorname>/`
* **Filename Pattern:** `<mooring_id>info.dat` (e.g., `rteb1_07_2022info.dat`)
* **Action required:** Created a new file for each recovered mooring.
* **Purpose:** Contains localized metadata for the fixed mooring position (longitude, latitude, water depth, and the calculated mean magnetic deviation during the deployment window), the unique mooring deployment period, nominal sensor depths, and tracking serial numbers for each instrument on the line.

> You can create this file already after a deployment, which then only needs to be updated with missing information during the future recovery cruise.

<details>
<summary><b>Click here to see an example rteb1_07_2022info.dat file</b></summary>

```txt
Mooring 	= rteb1_07_2022
WaterDepth 	= 1800
MagDeviation 	= -3.802
Start_Date 	= 2022/07/16
Start_Time 	= 12:00
End_Date 	= 2024/07/10
End_Time 	= 06:50
Latitude 	= 57 06.008 N
Longitude 	= 009 33.849 W
Columns 	= z:instrument:serialnumber
51	337	4608
52	375	2002
53	335	14149
102	370	11034
103	337	4609
244	370	8364
250	337	4610
494	370	6242
500	335	21317
500	337	9140
749	337	13019
750	335	15254
950	335	42104
997	370	9822
1003	337	10578
1248	337	10579
1350	370	9853
1498	337	13021
1648	337	14368
1763	337	13022
1768	370	6273
```

</details>


### 📐 3. Acoustic Triangulation Files

When resolving the exact landing positions of a mooring on the seafloor, two text-based input files must be added to your dedicated reporting folder. See help of [`/code/ops/triangulation/Anchor_seabed_triang.m`](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/feature/pre_dy214_yk_improvements/code/ops/triangulation/Anchor_seabed_triang.m) for more information.

* **Directory Path:** `<reportdir>/moor_positions/`

### File A: Triangulation Timing Log (Mandatory Input)
* **Filename Pattern:** `<moor>_times.txt`
* **Action required:** Create a new file for each mooring deployment.
* **Format Requirements:** Standard space-separated integers and floats.
* **Syntax structure:** `YYYY MM DD HH MM SS range depth`

### File B: Targets List (Optional Input)
* **Filename Pattern:** `targets_<cruise>.txt`
* **Action required:** Create one file per cruise listing all deployed moorings and their target location.
* **Format Requirements:** Decimal degrees format (North/East entries).
* **Syntax structure:** `<moor> lat lon`

> ⚠️ **Important:** Ensure that the `<moor>` prefix string used in the filename of your timing log matches the exact string entry inside the target list file. E.g. `rteb1`.

---

## 🗃️ Delayed-Time Metadata Files
For delayed-time processing, you must update the global metadata files stored directly within the repository structure. 
> TIP: This can be already done at sea.

* **Repository Directory Root:** `/metadata/cal_coef/osnap/`


### 1. Deployment Depths Metadata
For each new project deployment period, create a new file containing the deployment depths of each instrument used. 

* **Filename Pattern**: `osnapX_deploymentdepths.dat`, where `X` refers to project deployment period.
* **Purpose:** Lists all the instruments on every mooring deployed within the deployment period X. Can be created by using the `<mooring_id>info.dat` file for the respected moorings in `<moordatadir>/proc/<mooring_id>/`.
* **Example:** [osnap7_deploymentdepths.dat](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/main/metadata/cal_coef/osnap/osnap7_deploymentdepths.dat)



###  2. Cruise id
You must manually add the new cruise information to the following tracking spreadsheets within the same directory:

* **File: ** `cruise_id.cvs`
* **Action Required:** Open [cruise_id.csv](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/main/metadata/cal_coef/osnap/cruise_id.csv) and append a new entry line.
* **Data Fields:** 
  1. The official cruise alphanumeric string (e.g., `dy174`).
  2. A unique sequential integer identifier mapped to the cruise.

### 3. Mooring name and the associated deployment and recovery cruise identifier
* **File: ** `microcat_calib_cruise.csv`
* **Action Required:** Open this [microcat_calib_cruise.csv](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/main/metadata/cal_coef/osnap/microcat_calib_cruise.csv) and append the unique mooring configuration details.
* **Data Fields:**  listing the Mooring ID `<moor>_<deployment_id>_<year_of_deployment>` with the unique integer identifyer of the deployment and recovery cruise given in [cruise_id.csv](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/main/metadata/cal_coef/osnap/cruise_id.csv).
