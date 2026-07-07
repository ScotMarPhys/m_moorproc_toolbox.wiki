# Lowered MicroCAT & Caldips  
```diff
TODO
- Add info which script to edit to allow a different type of ctd format
```
Lowered MicroCAT and CTD data from Caldips have two purposes:
- Assure instrument has accuracy needed at wanted depth before deployment
- Get an calibration ceofficient from deployed instrument using caldip before deployment and after recovery, which are usually perform on two seperate cruise.

Here, we describe the steps to process lowered MicroCATs at sea before the deployment.

> 💡 **Note:** This toolbox uses the output CTD files from the ocp_hydro_toolbox but can be adjusted to read other formats. To allow a different type of CTD format, edit the `[insert_script_name_here].m` script.

> 💡 **Tip:** To keep track, all steps below for the at-sea caldip processing are listed in `<cruise>_m_moorproc_processing_caldip.docx` logsheet, which you can edit for your cruise and find [here](https://github.com/ScotMarPhys/m_moorproc_toolbox/blob/feature/pre_dy214_yk_improvements/Documents/logsheets_blank/YYXXX_m_moorproc_processing_caldip.docx)

## Preperations
* Ensure all metadata `info.dat` files are correctly created as described [here](Metadata-Files). The following file must be created:
  * `cast<cast_number>info.dat` in the directory `MOORPROC_G.moordatadir/proc_calib/<cruise>/cal_dip/`
* Ensure input files are stored in the correct data folders. Details about the suggested directory tree can be found [here](Directory-Tree-Standards):
  * CTD files (`<cast_number>_raw.nc` and `<cast_number>_psal.nc`) from current cruise are stored in `MOORPROC_G.ctddatadir`. Those might be uncalibrated or in an intermediate calibration state. 
  * (Optional at-sea) Pre-deployment CTD file from previous cruise (`*_1hz.nc`, `*.ros`, and `*_align_ctm.cnv`) are stored in the directory  `MOORPROC_G.basedir/cruises/<cruise>/data/ctd`. 
  * Ensure the raw MicroCAT files (`.hex`, `.cnv`, `.xml`, `.xmlcon`, etc.) from the calibration dip are stored in the directory  `MOORPROC_G.moordatadir/raw/<cruise>/microcat_cal_dip/cast<cast_number>` (e.g., `.../cast2`). Create this directory if needed. Rename the raw `.cnv` files to `<serialnumber>_dal_dip_data.cnv` (e.g. `371234_dal_dip_data.cnv`).
  * (Optional at-sea) Pre-deployment CTD file from previous cruise (`*_1hz.nc`, `*.ros`, and `*_align_ctm.cnv`) are stored in the directory  `MOORPROC_G.basedir/cruises/<cruise>/data/ctd`. 
* Ensure MATLAB is open and set up. All relevant toolboxes should be added to your paths, and you should have a global variable `MOORPROC_G` containing all relevant directory information. If you have not done so, follow the instructions [here](At-Home-&-Local-Setup).


### Placeholder & Variable Definitions

| Variable | Description | Example / Usage |
| :--- | :--- | :--- |
| `<cast_number>` | The numerical identifier of the specific CTD calibration dip cast. | If CTD cast 2 was the calibration dip, this is `2`. |
| `<cruise>` | The identifier code for the specific research cruise. | `JR238` or `DY181` |
| `<serialnumber>` | The unique factory serial number of the instrument. | e.g. `371234` |

## At-Sea - Overview
Lowered microcat processing after the shipboard calibration casts is performed calling two scripts in the Matlab prombt:
```matlab
>> mc_call_caldip
>> mc_caldip_check
```

#### mc_call_caldip
The script <progdir>/stage1/microcat/mc_call_caldip.m loads:
1. The raw microcat data located in `<moordatadir>/raw/$cruise/microcat_cal_dip/$castnber/` 
2. The shipboard CTD data files for the `<cast_number>` (in `<ctddatadir>`)
3. The caldip metadata file `cast<cast_number>info.dat` file located in `<moordatadir>/proc_calib/$cruise/cal_dip/`. 

The script writes into a directory `<moordatadir>/proc_calib/$cruise/microcat/$castnber/` which is created automatically. It also stores any output from the raw2rodb conversion in the same directory. Plots are generated for all microcat data for one CTD cast with the shipboard CTD data located in `<reportdir>\datareports\figs\caldip\$castnber`. 

#### mc_caldip_check
The script `<progdir>/stage1/microcat/mc_caldip_check.m` provides a quick quantitative comparison of microcat caldip data with the shipboard CTD data. Data obtained at the deepest bottle stops are used in this comparison. For each instrument, differences in conductivity, temperature and pressure between each microcat and the CTD are calculated. The mean and standard deviation of the differences for each microcat are then presented in a table in `<reportdir>/datareports/microcat_check<cast_number>.log` and figures are stored in `<reportdir>/datareports/figs/caldip`.

## At-Sea - Practical example in Matlab
Imaginary OSNAP cruise, DY174 which took place in 2024, and caldip is CTD cast 2
This is run on a personal windows PC - so the path might differ, but the steps are the same

#### 1. Start matlab and setup toolbox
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
Matlab is succesfully set up, listing all data in global variable MOORPROC_G.

2. Check printed and manually logged microcat.log of lowered microcat againt CTD log 
3. Create `cast2info.dat` file and check:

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
4. Check that microcat data are in the right directory and renamed accordingly:

```bash
> ls  C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\raw\dy174\microcat_cal_dip\cast2\
    Directory: C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\moorings\raw\dy174\microcat_cal_dip\cast2
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        14/06/2024     22:05          71560 3484_cal_dip_data.asc
-a----        14/06/2024     22:05          72647 3931_cal_dip_data.asc
-a----        14/06/2024     22:05          71114 4713_cal_dip_data.asc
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
5. Check that ctd data are in the right directory:

```bash
>ls C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\osnap\cruises\dy174\data\ctd\*002*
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
6. In Matlab run `mc_call_caldip` and follow instruction in prombt to select cast, convert microcats to rodb format and/or (if rodb files are already created) make plots to compare to ctd data.

```matlab
>> mc_call_caldip
Which cast number? 2
write rodb files (1) or only make plots (0)?  1

```

This functions outputs then relevent information into the prombt
* Output from mload (ocp_hydro_matlab function) - which ctd file was loaded, version, etc
* Which *info.cat was used
* Which microcat raw data was processed and whether output rodbfile was created/overwritten
* Planned deployment depth from *info.dat file
* Any other warnings: e.g. `W A R N I N G: Record only starts after beginning of mooring deployment period: 
 Recorded time could be wrong!! ` - This is typicall as microcats are programmed to start logging during the CTD downcast and can be ignored.
* The output directory and name of the output rodb file

This script will also produce 4 plots for standard microcats. Figure 1 is created for each microcat on the cast and overplotted. Figures 34, 35 and 36 are the interesting once to assess for deployment:
<img width="2553" height="1198" alt="image" src="https://github.com/user-attachments/assets/a8aabd1e-949e-4f3a-ad4f-4f4311ec5051" />

You can now zoom in for depth, conductivity and temperature to access if the MC performs well at the depth you want to install it. The example below focuses on the stop at 1500m which is relevant for the MC at 1600m (6829, dashed pink line). The black solid lines show the two CTD sensors and the gray dashed lines frame the envelope which the MC measurements should be within to fulfil the accuracy criteria.

<img width="2555" height="1198" alt="image" src="https://github.com/user-attachments/assets/f2977151-124d-498b-a425-cee4e98ff9cd" />

In this example for conductivity, instrument 6829 for 1600m (dashed pink line) performs poorly. The overall accuracy of the instrument should be check. If possible, all stops could be check to deploy the instrument in a depth with better performance (if pressure testing of the two instruments to be swapped allows).

To check the overall performance of the instruments you can run mc_caldip_check

The criteria for a good performance of an instrument is: 
good = temperature offset <0.01°C (0.005 in temp?), conductivity offset < 0.015 mS/cm, pressure offset variable
