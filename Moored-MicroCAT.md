# Moored MicroCAT

```diff
TODO
- This page is in progress - revise from "Lowered MicroCAT..." to "Moored MicroCAT"
```

Processing of moored MicroCATs after recovery at sea allows you to have a first look at the performance of the instruments and data quality and prepare the data for delayed time processing.

This page describes the first two steps to process moored MicroCATs after recovery:
* Stage 1: Conversion from instrument format to standard rodb format
* Stage 2: Trimming of data record, basic statistics and summary plots

> 💡 **Tip:** To track your progress, all at-sea moored sensor processing steps are listed in the `<cruise>_m_moorproc.docx` logsheet. You can download a blank template in [/Documents/logsheets_blank/](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/feature/pre_dy214_yk_improvements/Documents/logsheets_blank/). **Do not edit the file directly in the repository;** create a copy on your local machine or cruise folder before editing.


---

## Preparations

* **Software Environment:** Ensure Matlab is open and set up. All relevant toolboxes should be added to your paths, and you should have a global variable `MOORPROC_G` containing all relevant directory information. To set Matlab up, follow the instructions [here](At-Home-&-Local-Setup).
* **Metadata:** Ensure all metadata `info.dat` files are correctly created as described [here](Metadata-Files). The following file must be created:
  * `<moor_id>info.dat` in the directory `MOORPROC_G.moordatadir/proc/<moor>/`
* **Data Input Folders:** Ensure input files are stored in the correct data folders as set up in global Matlab variable `MOORPROC_G`. Details about the suggested directory tree can be found [here](Directory-Tree-Standards):
  * **Raw MicroCAT:** Ensure the raw moored MicroCAT files (`.hex`, `.cnv`, `.xml`, `.xmlcon`, etc.) are stored in the correct input directory:
      * You have two options `MOORPROC_G.moordatadir/raw/<cruise>/microcat/` or `MOORPROC_G.moordatadir/raw/<cruise>/microcat/<moor>`. Create this directory if needed. 
      * Rename the raw files to `<serialnumber>_data` (e.g., `10519_data.cnv`).

---
### Placeholder & Variable Definitions

| Variable | Description | Example / Usage |
| :--- | :--- | :--- |
|`<moor_name>` | Name of mooring site | e.g., `rteb1` |
| `<deployment_period>` | Specific iteration number for an individual mooring site. | Format: `07` (7th deployment) |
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
The scrip mc_call_2.m converts the raw data to RDB formatted file for an entire mooring (stage 1 processing) by calling the function `microcat2rodb`. 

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

* **Scenario:** An imaginary OSNAP cruise (`DY174`) taking place in 2024. The mooring is the imaginary `ebh3_15_2022`.
* **Environment:** This example is run on a local Windows PC—paths may differ slightly between machines, but the operational steps remain identical.

---

#### 1. Start MATLAB and set up the toolbox
You should see the following prompt text (directory path may differs) if Matlab is correctly set up:
```matlab
>> osnap_atsea_startupfile
start year of this cruise?   2024
DY174, 2024
-----------------------------------------------------------------------------------------------
ran the dy174 setup file to open the paths to
C:\Users\sa07kb\Projects\Moor_Data_Proc\programs\repos_github\m_moorproc_toolbox
C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings
C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\cruises\dy174\data\ctd
MOORPROC_G contains:
         cruise: 'dy174'
     cruise_ctd: 'dy174'
        project: 'OSNAP'
       location: 'atsea'
        basedir: 'C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap'
           YEAR: 2024
       operator: 'sams\sa07kb'
      cruisedir: 'C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\cruises\dy174'
     ctddatadir: 'C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\cruises\dy174\data\ctd'
      reportdir: 'C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\cruises\dy174\report_tables'
    moordatadir: 'C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings'
```
MATLAB is successfully set up and all paths are loaded into the global variable `MOORPROC_G`.

> 💡 **Tip:** Now I follow the steps as set out in `<cruise>_m_moorproc.docx` in [/Documents/logsheets_blank/](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/feature/pre_dy214_yk_improvements/Documents/logsheets_blank/).

---

#### 2. Confirm file renaming and directory paths
Verify that the raw MicroCAT files are named correctly using instrument serial numbers and placed in the appropriate raw subdirectory (bash or PowerShell):

```bash
> ls C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\raw\dy174\microcat\
    Directory: C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\raw\dy174\microcat
-a----        14/06/2024     11:05         374555 10517_data.cnv
-a----        14/06/2024     11:05         211239 10517_data.xml
-a----        14/06/2024     11:05           3941 10517_data.xmlcon
```
<details>
<summary><b>Click to show more/less lines...</b></summary>

```bash
-a----        14/06/2024     11:05         374468 10519_data.cnv
-a----        14/06/2024     11:05         211188 10519_data.xml
-a----        14/06/2024     11:05           3940 10519_data.xmlcon
-a----        14/06/2024     11:05         372653 10520_data.cnv
-a----        14/06/2024     11:05         210165 10520_data.xml
-a----        14/06/2024     11:05           3939 10520_data.xmlcon
-a----        14/06/2024     11:05         372626 10545_data.cnv
-a----        14/06/2024     11:05         210165 10545_data.xml
-a----        14/06/2024     11:05           3939 10545_data.xmlcon
-a----        14/06/2024     11:05         372580 10546_data.cnv
-a----        14/06/2024     11:05         210123 10546_data.xml
-a----        14/06/2024     11:05           3941 10546_data.xmlcon
-a----        14/06/2024     11:05         372643 10547_data.cnv
-a----        14/06/2024     11:05         210154 10547_data.xml
-a----        14/06/2024     11:05           3939 10547_data.xmlcon
-a----        14/06/2024     11:05        1053247 10716_data.cnv
-a----        14/06/2024     11:05         372706 12911_data.cnv
-a----        14/06/2024     11:05         207948 12911_data.hex
-a----        14/06/2024     11:05         210214 12911_data.xml
-a----        14/06/2024     11:05           3939 12911_data.xmlcon
-a----        14/06/2024     11:05         371947 12999_data.cnv
-a----        14/06/2024     11:05         960403 3209_data.asc
-a----        14/06/2024     11:05         960247 3229_data.asc
-a----        14/06/2024     11:05         955298 3252_data.asc
-a----        14/06/2024     11:05         955447 3255_data.asc
-a----        14/06/2024     11:05         955419 3271_data.asc
-a----        14/06/2024     11:05         955416 3277_data.asc
-a----        14/06/2024     11:05         955347 3900_data.asc
-a----        14/06/2024     11:05         956549 3933_data.asc
-a----        14/06/2024     11:05         956506 4306_data.asc
-a----        14/06/2024     11:05         955042 4466_data.asc
-a----        14/06/2024     11:05         955342 5765_data.asc
-a----        14/06/2024     11:05         955340 5772_data.asc
-a----        14/06/2024     11:05         955297 5785_data.asc
-a----        14/06/2024     11:05        1053311 6128_data.cnv
-a----        14/06/2024     11:05         589171 6128_data.xml
-a----        14/06/2024     11:05           3178 6128_data.xmlcon
-a----        14/06/2024     11:05        1052980 6820_data.cnv
-a----        14/06/2024     11:05         588989 6820_data.xml
-a----        14/06/2024     11:05           3179 6820_data.xmlcon
-a----        14/06/2024     11:05        1053320 6821_data.cnv
-a----        14/06/2024     11:05         589180 6821_data.xml
-a----        14/06/2024     11:05           3178 6821_data.xmlcon
-a----        14/06/2024     11:05        1052980 6825_data.cnv
-a----        14/06/2024     11:05         588989 6825_data.xml
-a----        14/06/2024     11:05           3179 6825_data.xmlcon
-a----        14/06/2024     11:05         591432 SBE37SM-RS232_03710716_2024_03_30.hex
-a----        14/06/2024     11:05         589165 SBE37SM-RS232_03710716_2024_03_30.XML
-a----        14/06/2024     11:05           3179 SBE37SM-RS232_03710716_2024_03_30.xmlcon
-a----        14/06/2024     11:05         372419 SBE37SMP-ODO-RS232_03712907_2024_03_31.cnv
-a----        14/06/2024     11:05         207744 SBE37SMP-ODO-RS232_03712907_2024_03_31.hex
-a----        14/06/2024     11:05         209983 SBE37SMP-ODO-RS232_03712907_2024_03_31.XML
-a----        14/06/2024     11:05           3939 SBE37SMP-ODO-RS232_03712907_2024_03_31.xmlcon
-a----        14/06/2024     11:05         207482 SBE37SMP-ODO-RS232_03712999_2024_03_30.hex
-a----        14/06/2024     11:05         209720 SBE37SMP-ODO-RS232_03712999_2024_03_30.XML
-a----        14/06/2024     11:05           3939 SBE37SMP-ODO-RS232_03712999_2024_03_30.xmlcon
```
</details>

---

#### 3. Create the `abh3_15_2022info.dat` metadata file
Verify the contents of the newly created file via a terminal (bash or PowerShell):

```bash
cat C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\proc\ebh3_15_2022\ebh3_15_2022info.dat
Mooring              = ebh3_15_2022
WaterDepth           = 1421
Start_Date           = 2022/02/27
Start_Time           = 18:30
End_Date             = 2024/03/30
End_Time             = 08:00
Latitude             = 27 48.45 N
Longitude            = 13 44.86 W
MagDeviation         = -3.2
Columns              = z:instrument:serialnumber
     50      337   6821
     50      375   2034
```
<details>
<summary><b>Click to show more/less lines...</b></summary>

```bash
     50      348   1114002
    100      337   6825
    100      375   2035
    175      337   6820
    200      335   12999
    250      337   10716
    325      337   4466
    400      337   6128
    400      335   12911
    400      348   1114001
    500      370   9427
    500      337   5785
    600      337   5772
    700      337   5765
    800      337   4306
    800      335   10547
    800      370   9435
   1000      337   3933
   1000      370   11024
   1200      337   3900
   1300      370   13482
   1400      337   3252
   1400      335   10546
```
</details>

---

#### 4. Stage 1 processing: Convert instrument raw data to raw rodb format
To run stage 1 processing for the moored MicroCAT data after recovery run `mc_call_2`. 

```matlab
>> mc_call_2
mooring deployment (e.g. ebh2_15_2022) to process:   ebh3_15_2022
C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\proc\ebh3_15_2022\ebh3_15_2022info.dat
C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\proc\ebh3_15_2022\ebh3_15_2022info.dat
processing microcat serial number 6821
Overwriting previous file.
loading C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\raw\dy174\microcat\6821_data.cnv
C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\proc\ebh3_15_2022\ebh3_15_2022info.dat
C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\proc\ebh3_15_2022\ebh3_15_2022info.dat

z =

    50

data begin detected
Convert datastr into numbers

cnv =

     1

toffset : 0
writing data to C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\proc\ebh3_15_2022\microcat\ebh3_15_2022_6821.raw
Press any key to continue: 
```

The prompt will show the full input and output data paths to ensure you are processing the correct data.

For each instrument, the script generates a raw data plot for visual inspection:
* Use this to get a first idea of the data quality and note down any comments on your logsheet. 
* Check that the deployment and recovery periods set in `ebh3_15_2022info.dat` are consistent with the pressure data (adjust if needed).
* Warnings might occur, such as: `W A R N I N G: Record already ends before end of mooring deployment period: Recorded time could be wrong!!`. If you have already checked your deployment/recovery times, this might indicate that the instrument record time was set incorrectly, it ran out of battery before recovery or that another issue occurred which requires further investigation.

Afterward, click inside the MATLAB command window to make it active and press any key to continue with the next MicroCAT RODB conversion.

Once all MicroCATs on the mooring have been processed, use the notes you took to add any additional comments to the stage 1 log directly into the MATLAB prompt:

```matlab
Enter additional comment to be save in Log file:
```

Example figure for MicroCAT:
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0cafbeb7-95ed-4470-8b97-43e1fcbcd1fa" />

Example figure for ODO:
<img width="1000"  alt="image" src="https://github.com/user-attachments/assets/34f80041-a1b3-40f9-aea9-ee32d3e4ae6a" />

---

#### 5. Stage 2 Processing
Before running `microcat_raw2use_003_with_ODO`, ensure that the deployment and recovery times in `ebh3_15_2022info.dat` are accurate, based on the information gained from Stage 1 processing. Call `microcat_raw2use_003_with_ODO` in MATLAB and follow the instructions in the prompt.

```matlab
>> microcat_raw2use_003_with_ODO
mooring deployment (e.g. ebh2_15_2022) to process:   ebh3_15_2022
C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\proc\ebh3_15_2022\ebh3_15_2022info.dat
plotting
C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\proc\ebh3_15_2022\microcat\ebh3_15_2022_6821.raw
cut off launching and recovery period
ddspike
standard deviation =0.22555
loop: 1;  spikes: 0
standard deviation =0.22555
loop: 2;  spikes: 0
standard deviation =0.22555
loop: 3;  spikes: 0
standard deviation =0.23724
loop: 1;  spikes: 0
standard deviation =0.23724
loop: 2;  spikes: 0
standard deviation =0.23724
loop: 3;  spikes: 0
standard deviation =1.12
loop: 1;  spikes: 4
standard deviation =1.1514
loop: 2;  spikes: 4
standard deviation =1.1514
loop: 3;  spikes: 4
```

Input and output files are displayed with full paths, detailing the individual processing steps executed for each instrument.

This routine runs an automatic despiking algorithm. If any spikes are identified for a variable, the script will generate a plot highlighting the marked spikes:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/ab12964d-e00c-44d6-8244-93d09497eb76" />

The routine will also create a summary plot showing all data variables for visual verification.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/439dbc1d-9574-4881-b822-095235b53de9" />

Spikes are easily identified and usually consist of a single data point. Always zoom in to verify before editing. For instance, what looks like a spike in \(t\) and \(c\) around day 680 in the full view is shown to be valid data once zoomed in:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/8383c3a4-84eb-4fb2-9c80-896c9a2573f4" />


---
#### Option 0: No Manual Despiking
If no manual despiking is required, select option `0` and continue to the next instrument.

```matlab
Manual editing for plotting required? 0=no, 1=yes: 0
 fill time gaps  with dummy
 write output to logfile
writing data to C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\proc\ebh3_15_2022\microcat\ebh3_15_2022_6821.use
pause (press any key to continue)
```

---
#### Option 1: Manual Despiking
To apply manual despiking, select option `1` and follow the prompt instructions.

**Example**: In this instrument, we want to manually remove a conductivity spike located between 100 and 200 days:

<img width="800" alt="image" src="https://github.com/user-attachments/assets/880df8cd-bac8-40ff-a9e6-77e05cbbfd94" />

Select option `1` and zoom in on the target spike:
```matlab
Manual editing for plotting required? 0=no, 1=yes: 1
use figure buttons to zoom then type z to zoom all to current xlims, or enter to skip  z
which variable do you want to edit (1 = p,2 = t,3 = c or enter to stop editing)?
```
<img width="800" alt="image" src="https://github.com/user-attachments/assets/d4f5f2bf-bb3e-4648-9dbf-6ba806b15869" />

The zoom clearly shows a spike in conductivity \(c\) to be removed. Select option `3`:
```matlab
which variable do you want to edit (1 = p,2 = t,3 = c or enter to stop editing)? 3
 Manually select data on subplot 3 (from top) using data brushing tool 
...and create variable "brushedData" from bad data. 
 ...Need to right-click after data selection and *export brushed* as "brushedData".
 ...To select more than one period, hold shift and select the other periods.
```

Follow the prompt instructions to mark the spike using MATLAB's data brushing tool.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/87525bcf-e0f7-4edc-a367-5f1b1d1dcd2d" />

Once the variable `brushedData` has been exported to the workspace, press enter. The figure will update to show the cleaned data selection:

<img width="800" alt="image" src="https://github.com/user-attachments/assets/011892f3-0f52-46e8-b3b7-d459bd972ff5" />

```matlab
Variables have been created in the base workspace.
Make more edits?  0=no, 1=yes:  
```
If no further edits are required, select `0` and follow the remaining prompts to proceed to the next instrument.

```matlab
Make more edits?  0=no, 1=yes:  0
 fill time gaps  with dummy
 write output to logfile
writing data to C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\proc\ebh3_15_2022\microcat\ebh3_15_2022_6825.use
pause (press any key to continue)
```

---
A summary Stage 2 log file, listing the processing steps and whether manual despiking was applied, is saved directly to the processed data directory:
`<MOORPROC_G.moordatadir>/proc/<moor>/microcat/`

Final figures showcasing the despiked raw data alongside 2-day low-pass filtered data will be saved as `.png` and `.fig` files for future reference in:
`<MOORPROC_G.reportdir>/datareports/figs/stage2/`

<img width="800" alt="image" src="https://github.com/user-attachments/assets/feb42ab9-3382-45d7-a50f-e9ee6cd7755a" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/c68c68e4-0961-4fde-bce8-4f917c01c9c9" />
