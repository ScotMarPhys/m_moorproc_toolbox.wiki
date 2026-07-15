# Moored ADCP (RDI)

```diff
- This page is work in progress - rewrite from moored NOrtek to moored RDI ADCP processing
- Add steps to processing logsheet
```

Processing of moored RDI ADCPs after recovery at sea allows you to have a first look at the performance of the instruments and data quality and prepare the data for delayed time processing.

>💡 **NOTE**: You need to have the external program WinADCP to convert ADCP raw instrument files (`***.000) to matlab format before you can process it in this toolbox.

This page describes the first three steps to process moored RDI ADCPS after recovery:
* Stage 0: Conversion of raw instrument `***.000` data to .mat file format using WinADCP
* Stage 1: Conversion from instrument format to standard rodb format
* Stage 2: Trimming of data record, basic statistics and summary plots



---

## Preparations

* **Software Environment:** Ensure Matlab is open and set up. All relevant toolboxes should be added to your paths, and you should have a global variable `MOORPROC_G` containing all relevant directory information. To set Matlab up, follow the instructions [here](At-Home-&-Local-Setup).
* **Metadata:** Ensure all metadata files are correctly created as described [here](Metadata-Files). The following file must be created:
  * `<moor>info.dat` in the directory `<MOORPROC_G.moordatadir>/proc/<moor>/`
* **Data Input Folders:** Ensure input files are stored in the correct data folders as set up in global Matlab variable `MOORPROC_G`. Details about the suggested directory tree can be found [here](Directory-Tree-Standards):
  * **Raw ADCP data:** 
      * Ensure the raw instrument `***.000` data is converted to .mat file format using WinADCP and stored in `MOORPROC_G.moordatadir/raw/<cruise>/<datatype>/`. Create this directory if needed. 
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
| `<datatype>` | Type of instrument - for ADCPS it is make dependent. Here we descripe RDI adcp  | `adcp` or `adp` |

---

## At-Sea - Overview Stage 1 and 3 processing
Moored RDI ADCP processing after the mooring recovery is performed by calling one script in the MATLAB prompt:
```matlab
>> process_adcps.m # calls read_flag_raw_adcp.m, stage 1:adcp2rodb_02 and stage 2:adcp_raw2use_01.m processing scripts
```

>💡 **Tip:** Input and output paths and filenames are set in `moor_inoutpaths.m` under {'adp','adcp'}.

####  process_adcps.m
The script `process_adcps.m`
* call the function `read_flag_raw_adcp` which is used to flag bad data bins
* calls the function `adcp2rodb_01` to perform stage 1 processing
* calls the function `adcp_raw2use_01` to perform stage 2 processing

### read_flag_raw_adcp.m
```diff
- revise text below
```
In order to have an overview of each ADCP dataset and manually flagging bad data, the function read_flag_raw_adcp.m can be run. The function displays the northward component of the velocity and the percent of good measurements with four-beam solution and three-beam solutions PG1+PG4 (Figure 26.3). Good ADCP measurements have generally a PG1+PG4>75%. The user can define the limits of the good data domain by clicking on the figure (see for example red shape on Figure 26.4). The index delimitating the time-bin domain for the good data is saved as at .mat file which can be loaded at the stage 3 of the processing when generating the final version of the ADCP time-series.

The script `adcp2rodb_01.m` loads:
* The .mat ADCP data located in `<MOORPROC_G.moordatadir>/raw/<cruise>/<datatype>/`

```diff
-Check the following:
-The script automatically creates and writes the output directory `<MOORPROC_G.moordatadir>/proc/<moor>/<datatype>/` and stores raw rodb files `moor_<serialnumber>.raw` and any output from the raw2rodb conversion in `<moor>_ADCP_stage1.log`.
```

####  adcp_raw2use_01.m
The script`adcp_raw2use_01.m` undertakes the following processing steps:
* **Trimming:** Removes launch and recovery periods.
* **Exporting:** Saves output to an rodb use file.
* **Removing bad data**:uses the raw data file `mooring_serialnum_binYY.raw` from `read_flag_raw_adcp.m`

```diff
- Check `mooring_serialnum_binYY.raw` is created by `read_flag_raw_adcp.m`
```
The script creates and writes the output directories and stores:
* Stage 2 field `moor_<serialnumber>.use` and a summary of processing steps `<moor>_Nortek_stage2.log` in `<MOORPROC_G.moordatadir>/proc/<moor>/<datatype>/`.
* Summary plots, including 2-day low-pass plots in `<MOORPROC_G.reportdir>/datareports/figs/<moor>/stage2/<datatype>`. 

> 💡 **Tip:** Before running, check that the deployment time and recovery time are accurate in the corresponding `<moor>info.dat` file.

---

## At-Sea - From DY120 cruise report
26.4 ADCP Data Processing 

26.4.1 Data Download and conversion to MATLAB file format 

Raw instrument data were downloaded from the instrument after the recovery of the mooring. After download the data were backed up and transferred to the network drive \\dyans1.dsicovery.local\sandm on the cruise. The raw data file ****.000 was converted to .mat file format, by using WinADCP (''Export'' option, select ''Series'', tick all the Series Data Types, all the Anclliary Data Types, the Bottom track and all the bins. Make sure and enter the number of the last ensemble). The MATLAB file was saved as ADCPSerialNumber_data.mat (e.g. 20467_data.mat) Then the data (.000 and .mat files) were copied on the processing computer directory pstar/osnap/data/moor/raw/adcp ready to be processed. 

26.4.2 Overview of the data and manually flag bad data 
In order to have an overview of each ADCP dataset and manually flagging bad data, the function read_flag_raw_adcp.m can be run from the osnap/exec/dy120/stage1/adcp/. An example on how to call this function can be found in the script osnap/exec/dy120/stage1/adcp/process_adcps_IB.m. The function displays the northward component of the velocity and the percent of good measurements with four-beam solution and three-beam solutions PG1+PG4 (Figure 26.3). Good ADCP measurements have generally a PG1+PG4>75%. The user can define the limits of the good data domain by clicking on the figure (see for example red shape on Figure 26.4). The index delimitating the time-bin domain for the good data is saved as at .mat file which can be loaded at the stage 3 of the processing when generating the final version of the ADCP time-series

<img width="776" alt="image" src="https://github.com/user-attachments/assets/f344cd19-820d-4432-9df6-585f1d414dcf" />
Figure 26.3: Example of figure generated by the function read_flag_raw_adcp.m

26.4.3 Stage 1: Conversion to standard RDB format 
The script process_adcps_IB.m performs stage 1 and stage 2 processing on ADCP data. It converts RDI ADCP data from raw ADCP data in .mat format to RODB format. The user needs to modify some information in the beginning of the script like the directory trees and the mooring name. process_adcps_IB.m calls adcp2rodb_02.m, which saves the files downloaded by the instrument software (stage 0) to the RDB formatted file .raw. in e.g. osnap/data/moor/proc/ib5_01_2018/adcp. This function can also remap bin depths for different speed of sound as input by user or from a CTD profile. The velocities were corrected for speed of sound during the stage 3. The script adcp2rodb_02 also creates data overview sheet including basic statistics (file moor_ADCP_stage1.log ). 

26.4.4 Stage 2: Trimming of data, basic statistics and summary plots 
The script process_adcps_IB.m also performs stage 2 processing on RDI ADCP data by calling the script adcp_raw2use_01.m. This script uses the raw data file mooring_serialnum_binYY.raw generated by stage 1 and the mooringinfo.dat file and produces a .use file for each bin. As for the Nortek, it removes the launching and recovery period, and produce summary plots, including filtered data. 

26.4.5 Stage 3: Data editing, speed of sound correction, magnetic declination correction, data filtering 
Script /local/users/pstar/osnap/exec/dy120/delayed_processing_script/adcp/cm_edit_NOCS_v4.m is used to perform stage 3 processing on stage2 ADCP data (.use files). Once the data trimming procedure and an initial data control were completed, the data can be corrected for speed of sound and magnetic declination. Magnetic deviation value has to be defined in the $mooring_info.dat file (in osnap/data/moor/proc/$moor/) by adding a line like “MagDeviation = -19.66”. Finally, corrected data files that have been de-spiked and interpolated onto 12 hour time steps were saved in .edt files. The script asks the user for the acceptable lower limit of percent good for the data. In our case we choose a value of 75% (PG1+PG4). The ADCP deployed on the IB moorings were using a measured speed of sound to calculate the current speeds. The measured sound speed is obtained by using measured values of pressure and temperature data from the ADCP at the transducers’ depth and a predefined value for salinity of 35. For the 2018-2020 period, a mean salinity of 35.2 was chosen for the upward and downward looking ADCPs on IB5 and IB4 and 35.1 for the ADCPs deployed on IB3. Using this fixed salinity and the measured temperature and pressure from the ADCP sensors, the sound of speed is calculated at the transducers depth to get the corrected velocities for all the bins. Corrected velocities were obtained by multiplying the uncorrected velocities with the ratio of the salinity-corrected sound speed with the original measured sound speed. Then, as from the Nortek current meter, the recorded velocity components were transformed into true east and north components using the local magnetic declination estimated on the median of the deployment and recovery times of each mooring from the NOAA's National Geophysical Data Center (http://www.ngdc.noaa.gov/geomag-web/). Spikes on U and V for each bin, were removed using a spike/mean ratio criterion of 10. If data gaps were less than 24 hours, they were interpolated linearly in time, otherwise flag values were inserted. Despiked data were low-pass-filtered using a 40-hour Butterworth filter to remove tidal and inertial oscillations and were then interpolated onto 12-hour time steps. If a MATLAB file delimitating the time-bin domain of the good data exists, the function cm_edit_NOCS_v4.m will ask the user if they want to use it. This MATLAB file is generated by the function read_flag_raw_adcp.m (cf previous subsection “Overview of the data and manually flag bad data”). 

26.4.6 Contour plots of the final version of the ADCP data 
The function /local/users/pstar/osnap/exec/dy120/delayed_processing_script/adcp/plot_ADCP_data_IB.m can be run to generate contour plot of the final ADCP data (upward and downward). See Figure 26.4.

<img width="982" alt="image" src="https://github.com/user-attachments/assets/c495b884-49bc-4ff3-824f-b58f92c88046" />
