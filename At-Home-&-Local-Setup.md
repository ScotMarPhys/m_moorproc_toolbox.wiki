# 🏠 At Home & Local Setup
Here we go trough how to set up Matlab to use `m_moorproc_toolbox`. 

Please ensure you download `m_moorproc_toolbox` and all dependencies as described in [Getting Started & Cloning](Getting-Started-&-Cloning).

There is an option to set it up including mexec, which is done for atsea data processing using the ocp_hydro_matlab toolbox. However, this is not cover here.

```diff
- Add link to were to find setting up m_moorproc_toolbox and ocp_hydro_matalb using mexec
```

To demonstrate the set up I am using data snippet from a real cruise, however, it is framed in a imaginary setting: Cruise DY174 as OSNAP cruise taking place in 2024. This is chosen as demostration purposes only.

## Copy and edit startup-file template outsite of git repostory
Assuming you are in the directory containing `m_moorproc_toolbox`, copy `exampleofstartupfile.m` from `m_moorproc_toolbox/Documents/` and rename it:
```bash
cp ./m_moorproc_toolbox/Documents/exampleofstartupfile.m ./m_moorproc_startupfile_dy174_at_home.m
```

In this example, I want to set it up to process data from the cruise DY174 at my personal labtop. You can save the `exampleofstartupfile.m` as `startup.m` and add in to your Matlab path to automatically set up m_moorproc_toolbox.m each time you start Matlab as descriped [here](https://au.mathworks.com/help/matlab/ref/startup.html).

In the startup file, you set local file-paths and cruise specific settings, which are then used in calling `moor_setup.m`. Open the file in Matlab to edit or use an editor of you choice.

In my case I edited `m_moorproc_startupfile_dy174_at_home.m` to fit my local directory structure, I only copied the first 27 lines below, which have to be edit:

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
I then run the script in Matlab manually, it will ask for any missing information. If default folders do not exists, it will ask you for the location for `ctddatadir`, `reportdir`, `moordatadir` (see [Suggested Data Directory Tree - At Sea](Directory-Tree-Standards#-suggested-data-directory-tree--at-sea) for more detail):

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
