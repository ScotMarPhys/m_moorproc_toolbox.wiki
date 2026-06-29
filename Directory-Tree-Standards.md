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