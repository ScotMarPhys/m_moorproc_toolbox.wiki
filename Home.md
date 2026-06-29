# Welcome to the m_moorproc_toolbox Wiki

This toolbox provides MATLAB-based tools for processing real-time and delayed-mode oceanographic instrument data from **OSNAP** and **RAPID** deep-water moorings. It handles data workflows all the way from raw instrument logs to final gridded and merged time-series.

---

## 🗺️ Wiki Navigation

### 1. Getting Started & Directory Layout
* **[Repository Setup & Cloning](Getting-Started-&-Cloning)** – How to clone the code and standard branch policies.
* **[Directory Tree Standards](Directory-Tree-Standards)** – Where to place raw data, metadata, and calibration coefficients.

### 2. Environment & Configuration
* **[At-Home & Local Setup](At-Home-&-Local-Setup)** – Setting up MATLAB and finding documentation path baselines.
* **[Metadata & Calibration Coefficients](Metadata-&-Calibration-Coefficients)** – Configuring files inside `metadata/cal_coef/`.

### 3. Processing Pipelines
* **[Moored MicroCAT Pipeline](Moored-MicroCAT-Pipeline)** – Processing autonomous, long-term moored instrument strings.
* **[Lowered MicroCAT & Calibration Dips](Lowered-MicroCAT-&-Calibration-Dips)** – Post-cruise calibration checks and profile alignment routines.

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

