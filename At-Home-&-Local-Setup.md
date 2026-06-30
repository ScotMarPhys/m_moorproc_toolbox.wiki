# 🏠 At Home & Local Setup
This guide explains how to configure MATLAB to use the `m_moorproc_toolbox`. 

Please ensure you have downloaded `m_moorproc_toolbox` and all required dependencies by following the steps in [Getting Started & Cloning](Getting-Started-&-Cloning).

There is also an option to include `mexec` in the configuration. This is required for at-sea data processing using the `ocp_hydro_matlab` toolbox. However, that specific configuration is not covered here.

```diff
- Add link to were to find setting up m_moorproc_toolbox and ocp_hydro_matalb using mexec
```

To demonstrate the setup process, a data snippet from a real cruise is used here within a fictional scenario: Cruise DY174 acting as an OSNAP cruise in 2024. This context is used for demonstration purposes only.

## Copy and edit the startup file template outside of the Git repository
Assuming you are currently in the directory containing `m_moorproc_toolbox`, copy `exampleofstartupfile.m` from `m_moorproc_toolbox/Documents/` and rename it using the following command:
```bash
cp ./m_moorproc_toolbox/Documents/exampleofstartupfile.m ./m_moorproc_startupfile_dy174_at_home.m
```

In this example, the configuration is tailored to process data from cruise DY174 on a personal laptop. You can choose to save `exampleofstartupfile.m` as `startup.m` and add it to your MATLAB path. This will automatically initialise `m_moorproc_toolbox` every time you open MATLAB, as described [here](https://mathworks.com).

The startup file allows you to define local file paths and cruise-specific settings, which are then passed into `moor_setup.m`. Open this file in MATLAB or your preferred text editor to make changes.

For this specific setup, `m_moorproc_startupfile_dy174_at_home.m` was modified to match the local directory structure. Only the first 27 lines, which require editing, are shown below:

```matlab
%This is the Matlab startup file for processing hydro and/or RAPID and/or OSNAP (etc.) mooring data at sea

%%% change the next lines to reflect your directory structure %%%
project = 'OSNAP';
basedir = 'C:\Users\sa07kb\Projects\Moor_Data_Proc\projects\'; %contains osnap, or rpdmoc
progdir = 'C:\Users\sa07kb\Projects\Moor_Data_Proc\programs\repos_github\'; %contains m_moorproc_toolbox
use_mexec = 0; % 0: do not use mexec, 1: use mexec
cruise = 'dy174'; % optional, moor_setup.m will
location = 'atsea'; % OSNAP: for simplicity I use the same data structure at home as I would use at sea

if use_mexec
    MEXEC_G_user.other_programs_root = '/data/pstar/programs/others/'; %gsw, etc.
    MEXEC_G_user.mexec_data_root = '/data/pstar/cruise/data'; %mexec hydro data
end

%example other paths for NOCS Linux machines
%basedir = '/noc/mpoc/';
%progdir = '/noc/mpoc/drake/programs/';
%or for a PC
%basedir = 'D:\';
%progdir = 'D:\programs\';

% setup for hydro data processing including running m_setup
addpath(fullfile(progdir,'ocp_hydro_matlab'))
addpath(genpath(fullfile(progdir,'../others'))) % gsw library, m_map, etc

%%% end of editing %%%
```

Next, run the script manually in MATLAB. The script will prompt you for any missing information. If the default directories do not exist, it will ask you to specify the locations for `ctddatadir`, `reportdir`, and `moordatadir` (refer to the [Suggested Data Directory Tree - At Sea](Directory-Tree-Standards#-suggested-data-directory-tree--at-sea) guide for further details):

```matlab
>> m_moorproc_startupfile_dy174_at_home.m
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
