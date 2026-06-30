# 📋 At-Sea Metadata Files

Before running the processing scripts at sea, specific metadata files must be manually populated in their respective directory paths.

---

## 🔬 1. Caldip Metadata Files
Each caldip requires its own metadata file. 

* **Directory Path:** `<moordatadir>/proc_calib/$cruise/cal_dip/`
* **Filename Pattern:** `cast<cast_number>info.dat` (e.g., `cast2info.dat`), <cast_number> here refers to the total number of CTD cast (in example CTD 2 of the cruise was a caldip).
* **Purpose:** This file sets metadata of the caldip cast like the location, depth, date and time and the allocated depth, what kind of instrument (this is a number), serial number, and the deployment period number.
```diff
- Add explanation of deployment period number
- Does not apear logical to me, we do not know, which mooring the instruments will be on - does is maybe refer to osnap/rapid seasons?
```
* Number to identify instruments:
  * 337 = microCAT
  * 335 = ODO
  * 368/370 = NOR
  * 375 = seaFET 

<details>
<summary><b>Click here to see example, i.e. cast2info.dat file</b></summary>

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

---

## ⚓ 2. Mooring Metadata Control Files
Every individual mooring deployment requires a unique deployment anchor file to initiate the processing pipeline.

* **Directory Path:** `<moordatadir>/proc/<moorname>/`
* **Filename Pattern:** `<moorname>info.dat` (e.g., `rteb1_07_2022info.dat`)
* **Purpose:** Contains metadata for mooring position (lon, lat, waterdepth and mean magnetic deviation during the deployment), deployment period, nominal depths and serial numbers of each instrument.
* **Mooring naming convention**: <mooring_id>\_<deployment_id>\_<year_of_deployment>, e.g. `rteb1_07_2022` refers to mooring RTEB1, which was deployed for the 7th time in the year 2022.

<details>
<summary><b>Click here to see example of rteb1_07_2022info.dat </b></summary>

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

---

## 📐 3. Acoustic Triangulation Files
When resolving exact mooring positions on the seafloor, two text-based input files must be added to your reporting folder.

* **Directory Path:** `<reportdir>/moor_positions/`

### File A: Targets List (Optional Input)
* **Filename Pattern:** `targets_<cruise>.txt`
* **Format Requirements:** Decimal degrees format (North/East).
* **Syntax:** `{moor} {lat} {lon}`

### File B: Triangulation Timing Log (Mandatory Input)
* **Filename Pattern:** `<moor>_times.txt`
* **Format Requirements:** Space-separated integers and floats.
* **Syntax:** `YYYY MM DD HH MM SS range depth`
