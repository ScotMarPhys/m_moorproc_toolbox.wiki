# Directory Tree Standards

This page describes the suggested structural design for organizing Git repositories, software tools, and data. The toolbox allows for custom directory paths, which can be configured manually if your system does not use the default layout.

---

## 📁 Suggested Directory Tree

We suggest organizing your workspace into two main directories under your local work directory: `projects` (containing mooring and cruise data) and `programs` (containing `m_moorproc_toolbox` and its dependencies). 

```text
projects/                               # Contains 'osnap' and/or 'rapid' with mooring & cruise data folders
programs/                               # Software, utilities, and execution code tools
    │
    ├── repos_github/                   # Active Git version-controlled codebases
    │   ├── m_moorproc_toolbox/         # Your local clone of this repository
    │   └── ocp_hydro_matlab/           # Dependency repo (https://github.com/NOC-OCP/ocp_hydro_matlab)
    │
    └── others/                         # External runtime plugins and calculation libraries
        ├── gsw_library_v3_06_16/       # TEOS-10 Gibbs SeaWater Oceanographic Toolbox
        └── m_map/                      # Mapping package library for MATLAB plots
```

---

## 🛠️ Repository-Specific Layout Breakdown

Inside `programs/repos_github/m_moorproc_toolbox/`, you will find the following core directories:

```text
m_moorproc_toolbox/
├── code/                               # All operational .m conversion routines
├── Documents/
│   ├── Processing_documents/           # Contains processing guides
│   ├── rapid_widget_lite/              # Contains user guides for rapid_widget_lite
│   ├── logsheets_blank                 # Blank logsheets for instrument prep, mooring operations and processing
│   └── exampleofstartupfile.m          # Example MATLAB startup file to auto-setup m_moorproc_toolbox (copy and edit outside git repository)
├── metadata/
│   └── cal_coef/
│       └── osnap/                      # Cruise-specific sensor calibration coefficient files
├── .gitignore                          # Files and folders to be ignored by git
├── contributors.txt
├── moor_setup.m                        # Sets up high-level software and data structures (uses defaults or requests manual input)
└── README.md
```

---

## 🌊 Suggested Data Directory Tree – At Sea

This is the recommended data structure and the default setting for at-sea processing on NOC-OCP servers. You can manually adjust these paths if you prefer a different layout.

```text
projects/
└── {'osnap','rapid'}
    ├── cruises/
    │   └── <cruise>/                   # Cruise name folder (e.g., jc238)
    │       └── data/
    │           └── ctd/                # Contains 1 Hz CTD data (MOORPROC_G.ctddatadir)
    │       └── report_tables/          # Stores statistics and figures (MOORPROC_G.reportdir)
    └── moorings/                       # Main moored data folder (MOORPROC_G.moordatadir)
        ├── proc/                       # Processed mooring data
        ├── proc_calib/                 # Calibrated mooring data
        └── raw/                        # Raw, unedited mooring data
```
<details>
<summary><b>Click here for a more detailed directory tree</b></summary>

### More detailed directory tree:

```text
<basedir>/                                  # Top-level prefix data directory to 'osnap' or 'rapid' folder (MOORPROC_G.basedir)
├── cruises/
│   └── <cruise>/                           # Cruise folder (e.g., dy174)
│       ├── backup_logs/                    # suggested folder to store backup logs
│       ├── hydro_logsheets/                # suggested folder to store templates/scans of hydro logsheets
│       ├── mooring_logsheets/              # suggested folder to store templates/scans of mooring logsheets
│       ├── data/                           # ship-mounted data
│       │   └── ctd/                        # Contains 1 Hz/processed CTD data (MOORPROC_G.ctddatadir)
│       │       ├── ctd_<cruise_ctd>_<cast>_psal.nc
│       │       ├── ctd_<cruise>_<cast>_1hz.nc
│       │       └── ASCII_FILES/            # Text exports for calibrations
│       │           ├── <CRUISE>_CTD_<cast>.cnv  /  <CRUISE>_CTD<cast>.cnv
│       │           └── <CRUISE>_CTD_<cast>.ros  /  <CRUISE>_CTD<cast>.ros
│       └── report_tables/                  # Mooring processing reports and visuals (MOORPROC_G.reportdir)
│           └── datareports/
│               ├── figs/
│               │   ├── caldip/
│               │   │   ├── <cast>/         # Stage 1 caldip plots
│               │   │   └── microcat_check_cast_<cast>_plot  # Stage 2 plots
│               │   └── <moor>/             # Instrument plots mapped by mooring deployment name
│               ├── stats/
│               │   └── caldip/
│               │       └── microcat_check<cast>.log
│               └── moor_positions/           # Needed for trilateration (/code/ops/triangulation/Anchor_seabed_triang.m)
│                   ├── targets_<cruise>.txt  # [OPTIONAL INPUT] Target lat/lon as decimal degree N/E, format: {moor} {lat} {lon}
│                   ├── <moor>_times.txt      # [MANDATORY INPUT] Format: YYYY MM DD HH MM SS range depth
│                   └── <moor>_triangle.txt   # [OUTPUT SUMMARY] Generated triangulation coordinates
│
├── moorings/                               # Main mooring dataset root (MOORPROC_G.moordatadir)
│   ├── raw/                                # Raw instrument downloads segregated by cruise
│   │   └── <cruise>/
│   │       ├── clock_offset.dat            # Shared offset records
│   │       ├── microcat/                   # Unprocessed moored MicroCAT instrument files
|   |      (|   └── <moor>/                 # optional - you can store raw instrument files in a mooring-id-subdirectory)  
│   │       ├── microcat_cal_dip/
│   │       │   └── cast<cast>/             # Raw data from specific CTD alignment dips
│   │       ├── nor/    [or nortek/]        # Unprocessed Nortek files
│   │      (|   └── <moor>/                 # optional - you can store raw instrument files in a mooring-id-subdirectory)
│   │       ├── seagauge/                   # Raw bottom pressure recorder files
│   │       ├── adcp/   [or adp/]           # Raw Acoustic Doppler Current Profiler files (RDI)
│   │       └── adcp_S55/                   # Raw specialized ADCP files (Signature S55 ADCP)
│   │
│   ├── proc/                               # Primary mooring processing pipeline by deployment
│   │   └── <moor>/                         # Mooring deployment ID (e.g., ebh3_15_2022)
│   │       ├── <moor>info.dat              # [INPUT] Metadata anchor file for the deployment
│   │       ├── microcat/                   # Stage 1-3 Microcat outputs
│   │       │   ├── stage1_log
│   │       │   ├── stage2_log_<moor>.log
│   │       │   ├── <moor>_<file>.raw
│   │       │   ├── <moor>_<file>.use
│   │       │   └── <moor>_<file>.microcat
│   │       ├── nor/                        # Stage 1-3 Nortek velocity outputs
│   │       │   ├── <moor>_Nortek_stage1.log
│   │       │   ├── stage2_log_Nortek_<moor>
│   │       │   ├── <moor>_<file>.raw / .use / .edt / .edt.log
│   │       │   ├── <moor>_<file>.highedt / .highedt.log
│   │       │   └── <moor>_<file>.lowedt / .lowedt.log
│   │       ├── seagauge/                   # Stage 1 BPR outputs
│   │       │   ├── <moor>_seaguard_stage1.log
│   │       │   └── <moor>_<file>.raw
│   │       ├── adcp/                       # Stage 1-3 ADCP gridded bin files
│   │       │   ├── <moor>_ADCP_stage1.log / stage2.log
│   │       │   ├── <moor>_<file>_bin<no>.raw
│   │       │   ├── <moor>_<file>_bin<no>.use
│   │       │   └── <moor>_<file>_bin<no>.edt / .highedt / .lowedt (with logs)
│   │       └── adcp_S55/                   # NetCDF pipeline files for S55 systems
│   │           ├── <moor>_ADCP_stage1.log / stage2.log
│   │           ├── <moor>_<file>_stage1.nc
│   │           └── <moor>_<file>_stage2.nc
│   │
│   └── proc_calib/                         # Inter-calibration data paths with CTD
│       └── <cruise>/
│           └── cal_dip/
│               ├── cast<cast>info.dat      # [INPUT] Calibration information criteria
│               └── microcat/
│                   └── cast<cast>/         # Outputs for calibration matching
│                       ├── microcat2rodb.log
│                       ├── cast<cast>_<file>.raw
│                       └── cast<cast>_      # Prefix target for mapping coefficient files
│
└── external                                    # data products used for ADCP calibration
    ├── scotia/                                 # Sister project directory referenced by ADCP S55 processing
        └── SCOTIA_monthly_clim_V8.nc           # Background climatology matrix
```

</details>

---

## 🏠 Suggested Data Directory Tree – At Home

We recommend using the same data directory tree after leaving the ship for final land-based data calibrations.

### OSNAP Users
For OSNAP users, currently only one default "atsea" setting exists. At home (SAMS or NOC) you should use the same structure to maintain consistency. An "atnoc" or "atsams" option can be added at the end of `moor_setup.m` if required. 

This option is controlled by setting the `location` variable in your MATLAB startup file, or by defining it globally before calling moor_setup.m:
```matlab
% Valid options: 'atsea' - options that could be added: 'atsams', 'atnoc'
global MOORPROC_G
MOORPROC_G.location = 'atsea'; 
```

### RAPID Users
RAPID includes a default "atnoc" setting that aligns with historical data structures. 

*`<TODO - add more detail>`*