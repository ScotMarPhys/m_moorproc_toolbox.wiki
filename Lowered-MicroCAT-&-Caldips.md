# Lowered MicroCAT & Calibration Dips

```diff
TODO
- Add info which script to edit to allow a different type of CTD format
- Revise sensor accuracy range for good, medium, and bad
```

Lowered MicroCAT and CTD data from calibration dips (caldips) serve two purposes:
1. **Verification:** Assure the instrument maintains the required accuracy at the target depth before deployment.
2. **Calibration:** Obtain a calibration coefficient for the deployed instrument using caldips before deployment and after recovery (which are usually performed on two separate cruises).

This page describes the steps to process lowered MicroCATs at sea prior to deployment.

> 💡 **Note:** This toolbox uses the output CTD files from the `ocp_hydro_toolbox` by default but can be adjusted to read other formats. To allow a different type of CTD format, edit the `[insert_script_name_here].m` script.

> 💡 **Tip:** To track your progress, all at-sea caldip processing steps are listed in the `<cruise>_m_moorproc_processing_caldip.docx` logsheet. You can download a blank template in [/Documents/logsheets_blank/](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/feature/pre_dy214_yk_improvements/Documents/logsheets_blank/). **Do not edit the file directly in the repository;** create a copy on your local machine or cruise folder before editing.


---

## Preparations

* **Software Environment:** Ensure Matlab is open and set up. All relevant toolboxes should be added to your paths, and you should have a global variable `MOORPROC_G` containing all relevant directory information. To set Matlab up, follow the instructions [here](At-Home-&-Local-Setup).
* **Metadata:** Ensure all metadata `info.dat` files are correctly created as described [here](Metadata-Files). The following file must be created:
  * `cast<cast_number>info.dat` in the directory `MOORPROC_G.moordatadir/proc_calib/<cruise>/cal_dip/`
* **Data Input Folders:** Ensure input files are stored in the correct data folders as set up in global Matlab variable `MOORPROC_G`. Details about the suggested directory tree can be found [here](Directory-Tree-Standards):
  * **Raw MicroCAT:** Ensure the raw MicroCAT files (`.hex`, `.cnv`, `.xml`, `.xmlcon`, etc.) from the calibration dip are stored in the directory `MOORPROC_G.moordatadir/raw/<cruise>/microcat_cal_dip/cast<cast_number>` (e.g., `.../cast2`). Create this directory if needed. Rename the raw `.cnv` files to `<serialnumber>_cal_dip_data.cnv` (e.g., `371234_cal_dip_data.cnv`).
  * **Current Cruise CTD:** Store the CTD files (`<cast_number>_raw.nc` and `<cast_number>_psal.nc`) from the current cruise in `MOORPROC_G.ctddatadir`. These files might be uncalibrated or in an intermediate calibration state. If files are not yet created by the ocp_hydro_matlab toolbox, process CTD files or ask CTD operator to do so.
  * **Previous Cruise CTD (optional):** Store pre-deployment CTD files from the previous cruise (`*_1hz.nc`, `*.ros`, and `*_align_ctm.cnv`) in `MOORPROC_G.basedir/cruises/<cruise>/data/ctd`. 
    > 💡 **Note:** Here `<cruise>` refers to the cruise on which the CTD files were collected, not the current cruise. It should be consistent with [cruise_id.txt](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/main/metadata/cal_coef/osnap/cruise_id.csv).

    > 💡 **Note:** These files are required for delayed-mode processing only and can be skipped during the cruise. Staging them now ensures you have them readily available when you begin delayed-mode calibration later.


### Placeholder & Variable Definitions

| Variable | Description | Example / Usage |
| :--- | :--- | :--- |
| `<cast_number>` | The numerical identifier of the specific CTD calibration dip cast. | If CTD cast 2 was the calibration dip, this is `2`. |
| `<cruise>` | The identifier code for the specific research cruise. | `jr238` or `dy181` |
| `<serialnumber>` | The unique factory serial number of the instrument. | e.g., `371234` |

---

## At-Sea - Overview

Lowered MicroCAT processing after the shipboard calibration casts is performed by calling two scripts in the MATLAB prompt:
```matlab
>> mc_call_caldip
>> mc_caldip_check
```


>💡 **Tip:** Input and output paths and filenames are set in `moor_inoutpaths.m` under `microcat_cal_dip`.

#### mc_call_caldip
The script `<progdir>/stage1/microcat/mc_call_caldip.m` loads:
1. The raw MicroCAT data located in `<moordatadir>/raw/<cruise>/microcat_cal_dip/cast<cast_number>/` 
2. The shipboard CTD data files for `<cast_number>` (in `<ctddatadir>`)
3. The caldip metadata file `cast<cast_number>info.dat` located in `<moordatadir>/proc_calib/<cruise>/cal_dip/`. 

The script automatically creates and writes into the directory `<moordatadir>/proc_calib/<cruise>/microcat/cast<cast_number>/`. It also stores any output from the `raw2rodb` conversion in this same directory. Plots comparing all MicroCAT data against the shipboard CTD data for the cast are generated and saved to `<reportdir>\datareports\figs\caldip\cast<cast_number>\`.

#### mc_caldip_check
The script `<progdir>/stage1/microcat/mc_caldip_check.m` provides a quick quantitative comparison of MicroCAT caldip data with shipboard CTD data using measurements obtained at the deepest bottle stops. 

For each instrument, differences in conductivity, temperature, and pressure between the MicroCAT and the CTD are calculated. The mean and standard deviation of these differences are compiled into a table saved at `<reportdir>/datareports/microcat_check<cast_number>.log`, and the corresponding figures are stored in `<reportdir>/datareports/figs/caldip/`.
##### Troubleshooting

If the CTD file contains sensor variable names that are not yet recognized by `mc_caldip_check.m`, you can add them to `possible_var_names` and `var_mapping`. Ensure you map them correctly based on whether they belong to sensor 1, sensor 2, or the unnumbered primary sensors. 

Modifications should be made from line 20 onwards:

```matlab
% possible variable names for ctd
possible_var_names = {'time', 'press', 'temp1', 'cond1', 'oxygen1', 'oxy1', ...
                     'temp2', 'cond2', 'oxygen2', 'oxy2', 'temp', 'cond', 'oxygen'};
var_mapping = { ...
    'press',   'meanctdpr';  ... % Special case layout
    'cond1',   'ctd1_cond';  ...
    'temp1',   'ctd1_temp';  ...
    'oxygen1', 'ctd1_oxy';   ...
    'oxy1',    'ctd1_oxy';   ... % Fallback alias mappings
    'cond2',   'ctd2_cond';  ...
    'temp2',   'ctd2_temp';  ...
    'oxygen2', 'ctd2_oxy';   ...
    'oxy2',    'ctd2_oxy';   ...
    'cond',    'ctd_cond';   ...
    'temp',    'ctd_temp';   ...
    'oxygen',  'ctd_oxy';    ...
    'oxy',     'ctd_oxy'     ...
};
```

---

## At-Sea - Practical Example in MATLAB

* **Scenario:** An imaginary OSNAP cruise (`DY174`) taking place in 2024. The caldip is CTD cast `2`.
* **Environment:** This example is run on a local Windows PC—paths may differ slightly between machines, but the operational steps remain identical.

#### 1. Start MATLAB and set up the toolbox
You should see the following prombt text (directory path may differs) if Matlab is correctly set up:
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

> 💡 **Tip:** Now I follow the steps as set out in `<cruise>_m_moorproc_processing_caldip.docx` in [/Documents/logsheets_blank/](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/feature/pre_dy214_yk_improvements/Documents/logsheets_blank/).

#### 2. Log Verification
Cross-reference the printed and manually logged `microcat.log` sheet against the official shipboard CTD log to verify cast times and serial numbers.

#### 3. Create the `cast2info.dat` metadata file
Verify the contents of the newly created file via a terminal (Bash or PowerShell):

```bash
> cat C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\proc_calib\dy174\cal_dip\cast2info.dat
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

#### 4. Confirm file renaming and directory paths
Verify that the raw MicroCAT files are named correctly using instrument serial numbers and placed in the appropriate raw subdirectory:

```bash
> ls  C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\raw\dy174\microcat_cal_dip\cast2\
    Directory: C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\raw\dy174\microcat_cal_dip\cast2
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        14/06/2024     22:05          71560 3484_cal_dip_data.asc
-a----        14/06/2024     22:05          72647 3931_cal_dip_data.asc
-a----        14/06/2024     22:05          71114 4713_cal_dip_data.asc
```
<details>
<summary><b>Click to show more/less lines...</b></summary>

```bash
-a----        14/06/2024     22:05          33995 4713_cal_dip_data.cap
-a----        14/06/2024     22:05          71110 4797_cal_dip_data.asc
-a----        14/06/2024     22:05          33991 4797_cal_dip_data.cap
-a----        14/06/2024     22:05          71108 4799_cal_dip_data.asc
-a----        14/06/2024     22:05          33989 4799_cal_dip_data.cap
-a----        14/06/2024     22:05          74176 4800_cal_dip_data.asc
-a----        14/06/2024     22:05          35407 4800_cal_dip_data.cap
-a----        14/06/2024     22:05          71404 5780_cal_dip_data.asc
-a----        14/06/2024     22:05          72875 5978_cal_dip_data.asc
-a----        14/06/2024     22:05          34806 5978_cal_dip_data.cap
-a----        14/06/2024     22:05          73761 5983_cal_dip_data.asc
-a----        14/06/2024     22:05          35216 5983_cal_dip_data.cap
-a----        14/06/2024     22:05          71111 5984_cal_dip_data.asc
-a----        14/06/2024     22:05          33992 5984_cal_dip_data.cap
-a----        14/06/2024     22:05          85145 6122_cal_dip_data.cnv
-a----        14/06/2024     22:05          47849 6122_cal_dip_data.hex
-a----        14/06/2024     22:05          47276 6122_cal_dip_data.xml
-a----        14/06/2024     22:05           3178 6122_cal_dip_data.xmlcon
-a----        14/06/2024     22:05          85315 6322_cal_dip_data.cnv
-a----        14/06/2024     22:05          47945 6322_cal_dip_data.hex
-a----        14/06/2024     22:05          47370 6322_cal_dip_data.xml
-a----        14/06/2024     22:05           3177 6322_cal_dip_data.xmlcon
-a----        14/06/2024     22:05          84803 6325_cal_dip_data.cnv
-a----        14/06/2024     22:05          47658 6325_cal_dip_data.hex
-a----        14/06/2024     22:05          47085 6325_cal_dip_data.xml
-a----        14/06/2024     22:05           3178 6325_cal_dip_data.xmlcon
-a----        14/06/2024     22:05          84691 6829_cal_dip_data.cnv
-a----        14/06/2024     22:05          47595 6829_cal_dip_data.hex
-a----        14/06/2024     22:05          47022 6829_cal_dip_data.xml
-a----        14/06/2024     22:05           3179 6829_cal_dip_data.xmlcon
-a----        14/06/2024     22:05          83999 6835_cal_dip_data.cnv
-a----        14/06/2024     22:05          47206 6835_cal_dip_data.hex
-a----        14/06/2024     22:05          46635 6835_cal_dip_data.xml
-a----        14/06/2024     22:05           3176 6835_cal_dip_data.xmlcon
```
</details>

#### 5. Verify CTD Data Files
In a terminal environment (Bash or PowerShell), confirm that the expected CTD data files are present in the target directory - if not process CTD files or ask CTD operator to do so:

```bash
> ls C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\cruises\dy174\data\ctd\*002*
    Directory: C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\cruises\dy174\data\ctd
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        14/06/2024     22:04       82044556 ctd_dy174_002_24hz.nc
-a----        14/06/2024     22:04         412084 ctd_dy174_002_2db.nc
-a----        14/06/2024     22:04         412300 ctd_dy174_002_2up.nc
-a----        14/06/2024     22:04        2795772 ctd_dy174_002_psal.nc
-a----        14/06/2024     22:05          19308 dcs_dy174_002.nc
-a----        14/06/2024     22:05          24576 fir_dy174_002.nc
```

#### 6. Process Caldip Data and Generate Initial Plots
In MATLAB, execute `mc_call_caldip`. Follow the prompt instructions to select the cast number, convert the raw MicroCAT data to RODB format, or map existing records to figure visualizations.

```matlab
>> mc_call_caldip
Which cast number? 2
write rodb files (1) or only make plots (0)?  1
```

The function outputs execution milestones directly into the command prompt:
* **mload Metadata:** Displays data from the `ocp_hydro_matlab` function (loaded file name, script version, etc.).
* **Target Configurations:** Identifies the active `cast<cast_number>info.dat` configuration profile.
* **Conversion Status:** Confirms which raw instrument records were processed, alongside their export/overwrite status.
* **Target Deployments:** References planned instrument depths captured in the configuration file.
* **Log Warnings:** Surfaced runtime warnings. For example:  
  `W A R N I N G: Record only starts after beginning of mooring deployment period: Recorded time could be wrong!!`  
  *Note: This is normal behavior since MicroCAT units are typically configured to begin logging during the initial CTD downcast; it can be safely ignored.*
* **File Destinations:** Confirms final paths and file structures for exported RODB files.

This execution loop automatically exports 4 separate plots for standard MicroCAT records. **Figure 1** overlays records from every instrument found on the cast. **Figures 34, 35, and 36** contain the key diagnostic metrics required to assess tool performance prior to deployment.

<img width="1000" alt="Figures created by m_call_caldip" src="https://github.com/user-attachments/assets/a8aabd1e-949e-4f3a-ad4f-4f4311ec5051" />

Isolate specific diagnostic windows 
* for pressure to evaluate instrument stability at its targeted installation depth 
* for conductivity, and temperature at the deepest stop (or were a no temperature and salinity gradient exist)
* use the end of a caldip stop to assess instrument performance after the MicroCATS have had a chance to equilibrate (>5 min).

<!-- The visualization below focuses on a calibration hold at 1500m, which maps to the proposed 1600m installation position for instrument `6829` (represented by the dashed pink line). 

Solid black lines represent the primary and secondary shipboard CTD sensors. The dashed grey boundaries construct the operational envelope required to satisfy core data accuracy metrics.

<img width="1000" alt="Caldip results zoomed in to 1500m" src="https://github.com/user-attachments/assets/f2977151-124d-498b-a425-cee4e98ff9cd" />

In this baseline example for conductivity, instrument `6829` (dashed pink line) deviates significantly from the reference data. The baseline performance metrics for this specific physical package must be cross-checked. If field constraints permit, evaluate alternative sensor holds across different depths to identify a high-performance configuration window (provided structural pressure ratings for cross-swapped modules match up). -->

#### 7. Run Comprehensive Metric Checks
To check the overall performance statistics across every paired package, execute `mc_caldip_check` in MATLAB:

```matlab
>> mc_caldip_check
Which cast number? 2
Which CTD sensors (1 or 2 [or blank to use already-selected primary])?) 
Which CTD oxygen (1 or 2 [or blank to use already-selected primary])?
```

The command window will print the absolute paths for all data sources tracked by the evaluation script. If your project's primary CTD instrumentation pair isn't automatically selected, confirm the active channel assignment with your shipboard CTD systems lead.

The checking script summarises variations as clean command text output accompanied by two graphical profiles. These profiles map the mean variations and standard deviations across standard CTD data streams to quantify hardware accuracy.

##### Figures
<img width="800" alt="Caldip metric variance summary figures" src="https://github.com/user-attachments/assets/a352a8be-4507-4f2a-af0e-df74a19b544b" />

##### Statistics
```text
Conductivity 
Mean of all differences  0.00769 std  0.00993 Std err  0.00006 No of outliers 0 
 
Temperature 
Mean of all differences  0.00027 std  0.00101 Std err  0.00006 No of outliers 1 
 5978   

Pressure 
Mean of all differences  1.59076 std  5.05697 Std err  0.03938 No of outliers 0 

CTD stats for deepest 10 dbar: 
CTD mean temp (1,2)   2.5304   2.5302 
CTD sdev temp (1,2)  0.00033  0.00021 
CTD sensor mean and sdev diff temperature  -0.00023  0.00017  
CTD mean cond (1,2)  32.6616  32.6614 
CTD sdev cond (1,2)  0.00030  0.00020 
CTD sensor mean and sdev diff conductivity -0.00020  0.00015  
CTD mean oxy (1,2) 238.3948 237.5959 
CTD sdev oxy (1,2)  0.17466  0.19156 
CTD sensor mean and sdev diff oxygen -0.78920  0.19871  
 
Cast 2 start 28-Mar-2024 15:41:26 SBE-CTD sensor set 

 Number of MicroCATs = 15 
 Stats for cast 2 dday  87.709 to  87.714 with CTD sensor set  
 ------------------------------------ 
At maximum depth of CTD cast press = 3637.5 db std =  0.1 
Serial  No.       Conductivity     Temperature     Pressure       Oxygen    Outliers 
Number Samples  Mean Dif  St.D.  Mean Dif  St.D.  MeanDif  St.D. MeanDif  St.D. 
  4800    44   0.0144  0.00034   0.0015  0.00040  -5.9  0.2    NaN  NaN   
  4797    44   0.0177  0.00026  -0.0020  0.00020  -6.8  0.1    NaN  NaN   
  5984    44   0.0065  0.00024  -0.0012  0.00020  -0.3  0.1    NaN  NaN   
  4713    44   0.0283  0.00026   0.0012  0.00023  11.1  0.1    NaN  NaN   
  5978    44   0.0222  0.00029   0.0037  0.00034   8.9  0.2    NaN  NaN  T 
  4799    44   0.0016  0.00031   0.0001  0.00024   0.4  0.2    NaN  NaN   
  3931    44  -0.0034  0.00040   0.0008  0.00049   9.0  0.1    NaN  NaN   
  5780    44  -0.0039  0.00022   0.0009  0.00029   2.2  0.1    NaN  NaN   
  6122    44   0.0095  0.00019   0.0003  0.00021   0.2  0.2    NaN  NaN   
  5983    44  -0.0013  0.00046   0.0013  0.00045   0.3  0.1    NaN  NaN  c 
  6322    44  -0.0038  0.00023   0.0003  0.00030   1.6  0.1    NaN  NaN   
  6325    44   0.0054  0.00019   0.0010  0.00023   2.1  0.1    NaN  NaN   
  6829    44   0.0148  0.00019  -0.0007  0.00022   3.5  0.1    NaN  NaN   
  3484    44   0.0034  0.00020  -0.0000  0.00030  -2.8  0.2    NaN  NaN   
  6835    44   0.0040  0.00017   0.0004  0.00024   0.5  0.2    NaN  NaN   
Outliers only calculated for temp, cond and press 
------------------------------------ 
At nominal depth of instrument 
Serial  No.   Nom.  Depth of   Conductivity     Temperature     Pressure      Oxygen
Number Samples Depth  Test    Dif  St.D.       Dif  St.D.    Dif  St.D.    Dif  St.D.
  4800   30    50    51   0.0267   0.00104  -0.0007   0.00084   0.9   0.6   NaN   NaN
  4797   33   100   154   0.0859   0.03466   0.0367   0.02467   2.0   0.2   NaN   NaN
  5984   34   175   152   0.0767   0.03606   0.0448   0.02536   2.1   0.5   NaN   NaN
  4713   34   250   152   0.1052   0.03744   0.0473   0.02614   0.8   0.3   NaN   NaN
  5978   29   325   405   0.0251   0.00376  -0.0010   0.00286   5.7   0.8   NaN   NaN
  4799   29   400   405  -0.0019   0.00257  -0.0039   0.00150   0.7   0.1   NaN   NaN
  3931   29   500   404  -0.0050   0.00406  -0.0018   0.00306   2.1   0.2   NaN   NaN
  5780   29   600   404  -0.0044   0.00342  -0.0039   0.00163   1.0   0.2   NaN   NaN
  6122   30   700   827   0.0305   0.02174   0.0137   0.01896  -0.3   0.1   NaN   NaN
  5983   29   800   827   0.0080   0.01447   0.0059   0.01348  -0.4   0.1   NaN   NaN
  6322   29  1000  1114  -0.0004   0.00196   0.0008   0.00169   1.2   0.1   NaN   NaN
  6325   29  1200  1114   0.0004   0.00563  -0.0058   0.00525  -0.2   0.1   NaN   NaN
  6829   31  1600  1525   0.0247   0.00765   0.0067   0.00680   0.9   0.1   NaN   NaN
  3484   31  1800  2032   0.0069   0.00441   0.0035   0.00601  -3.5   0.2   NaN   NaN
  6835   31  2000  2032   0.0081   0.00558   0.0042   0.00604   2.1   0.2   NaN   NaN
```

The standard validation criteria for high-quality instrument performance are defined as:
* **Temperature Offset:** < 0.01°C 
* **Conductivity Offset:** < 0.015 mS/cm
* **Pressure Offset:** Variable 


> ⚠️ **Priority Note:** If servicing resources or spare instruments are limited at sea, worse-performing units must be prioritized for swap-out or maintenance.

