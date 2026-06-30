# 🏠 At Home & Local Setup
This guide explains how to configure MATLAB to use the `m_moorproc_toolbox`. 

> 📌 **Prerequisites**<br>
>Please ensure you have downloaded `m_moorproc_toolbox` and all required dependencies by following the steps in [Getting Started & Cloning](Getting-Started-&-Cloning).

> 💡 **Note on MEXEC & Dependencies**<br>
> This local guide requires you to manually configure your MATLAB paths and dependencies. If you are working at sea on a NOC-OCP server, these paths, the `ocp_hydro_matlab` toolbox, and `MEXEC` are all initialised automatically when you launch MATLAB. To see how to access this automated system, refer to the [At-Sea Setup](At-Sea-Setup) guide.

---

### 🚢 The Demonstration Scenario
To demonstrate the setup process, a data snippet from a real cruise is used here within a fictional scenario: **Cruise DY174 acting as an OSNAP cruise in 2024**. This context is used for demonstration purposes only.

---

## 🛠️ Step-by-Step Configuration

### Step 1: Copy the startup file template
Always keep your custom startup file outside of the Git repository so updates do not overwrite your work. 

Assuming you are currently in the directory containing `m_moorproc_toolbox`, run the following command to copy and rename the template:

```bash
cp ./m_moorproc_toolbox/Documents/exampleofstartupfile.m ./m_moorproc_startupfile_dy174_at_home.m
```

### Step 2: Customise your paths
Open the newly created file (`m_moorproc_startupfile_dy174_at_home.m`) in MATLAB or your preferred text editor. 

Modify the configuration lines to match your local setup. 

<details>
<summary><b>Click here to view `m_moorproc_startupfile_dy174_at_home.m`, only the first 27 lines require editing:</b></summary>

#### First 27 lines of `m_moorproc_startupfile_dy174_at_home.m`:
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
</details>


> 🌟 **Pro-Tip for Automation**
> You can choose to save `exampleofstartupfile.m` as `startup.m` and add it to your core MATLAB path. This will automatically initialise `m_moorproc_toolbox` every time you open MATLAB, as described [here](https://mathworks.com).

### Step 3: Run the initialisation script
Run the script manually in the MATLAB Command Window. 

The script will prompt you for any missing information. If the default directories do not exist, it will ask you to specify locations for the following paths (refer to the [Suggested Data Directory Tree - At Sea](Directory-Tree-Standards#-suggested-data-directory-tree--at-sea) guide for further details):
* `ctddatadir`
* `reportdir`
* `moordatadir`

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
