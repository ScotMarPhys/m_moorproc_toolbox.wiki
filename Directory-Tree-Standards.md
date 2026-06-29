# Directory Tree Standards

This page describes the standard, high-level structural design for organizing software tools, Git repositories, and data projects. Because the toolbox relies on cross-repository function calls, sticking to this file map prevents broken dependency paths.

---

## 📁 Suggested Directory Tree

The entire layout relies on a single `<workdir>` base. This base will vary depending on your Operating System and user profile setup.

```text
<workdir>/                                   # e.g., C:\Users\<user>\, /Users/<user>/, or /data/pstar/
│
├── projects/                               # Mission & cruise data project folders
│
└── programs/                               # Software, utilities, and execution code tools
    │
    ├── repos_github/                       # Active Git version-controlled codebases
    │   ├── m_moorproc_toolbox/             # Your local clone of this repository
    │   └── ocp_hydro_matlab/               # Dependency repo (https://github.com/NOC-OCP/ocp_hydro_matlab)
    │
    └── others/                             # External runtime plugins and calculations libraries
        ├── gsw_library_v3_06_16/           # TEOS-10 Gibbs SeaWater Oceanographic Toolbox
        └── m_map/                          # Mapping package library for MATLAB plots
```

---

## 🛠️ Repository-Specific Layout Breakdown

When exploring inside `programs/repos_github/m_moorproc_toolbox/`, you will find the following core asset tracks:

```text
m_moorproc_toolbox/
├── code/                                   # All operational .m conversion routines
├── Documents/
│   └── Processing_documents/               # Contains processing guides
└── metadata/
    └── cal_coef/
        └── osnap/                          # Cruise specific sensor calibration coefficient files
```

---

## ⚠️ Manual Adjustments for Custom Folder Paths are possible which will be explained in the matlab setup pages.