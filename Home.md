# Welcome to the m_moorproc_toolbox Wiki

This toolbox provides MATLAB-based tools for processing real-time and delayed-mode oceanographic instrument data from **OSNAP** and **RAPID** deep-water moorings. It handles data workflows all the way from raw instrument logs to final gridded and merged time-series.

### 📥 Download this Wiki Locally

To download, edit, or preview this entire wiki offline:

```bash
git clone https://github.com/ScotMarPhys/m_moorproc_toolbox.wiki.git
```

---

## 🗺️ Wiki Navigation

### 1. Getting Started
* **[Toolbox Overview & Calibration Principles](Toolbox-Overview-&-Calibration-Principles)** – Scientific context and processing steps.
* **[Directory Tree Standards](Directory-Tree-Standards)** – Where to place git repository, other software dependencies and data.
* **[Git Repository Setup & Cloning](Git-Repository-Setup-&-Cloning)** – How to clone the code and standard branch policies.
* **[At‐Sea Git Workflow](At‐Sea-Git-Workflow)** – Suggested git workflow routine for at-sea.

### 2. Matlab Setup
* **[At-Home & Local Setup](At-Home-&-Local-Setup)** – Setting up MATLAB without using MEXEC.
* **[At-Sea Setup](At-Sea-Setup)** - Setting up MATLAB using MEXEC.
* *** [Customising Paths and Functions](Customising-Paths-and-Functions)** - How to customise matlab path and function within the toolbox.

### 3. Metadata Configuration & Inputs
* **[Metadata Files](Metadata-Files)** 
  * Naming conventions: project and mooring deployment period, mooring ID, standard instrument codes
  * Real-time: Caldip/mooring `info.dat` and anchor triangulation files. 
  * Delayed-time: Instrument deployment depths and cruise IDs

### 4. At Sea Processing 
* **[Lowered MicroCAT & Caldips](Lowered-MicroCAT-&-Caldips)** – Instrument calibration checks before deployment.
* **[Moored MicroCAT](Moored-MicroCAT)** – Processing stage 1 and 2.
* **[Moored current meters](Moored-current-meters)** – Processing stage 1 and 2.
* **[Moored ADCP (RDI)](Moored-ADCP-(RDI))** – Processing stage 1 and 2. 
* **[Moored ADCP (Signature 55)](Moored-ADCP-(Signature-55))** – Processing stage 1 and 2. 

### 5. Delayed time Processing 
---

## ⚓ Cruise & Version Control Workflow

To keep the `main` branch protected, we follow a strict cruise-branching workflow:

1. **Before the Cruise**: Request a new branch from `main` and name it after your cruise (e.g., `JC238`).
2. **Working Onboard**: Take a physical copy of the cruise branch folder onto the ship as internet might be unreliable. 
3. **Post-Cruise**: Open a Pull Request (PR) to merge back into `main` immediately after the cruise for vital on-ship edits, and again after final land-based calibrations are locked.

---

## 📄 Essential Documentation

For the complete breakdown of processing steps, refer to the guides included in the repository:
* 📂 `Documents/Processing_documents/

