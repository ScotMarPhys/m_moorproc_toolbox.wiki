# 🌊 Toolbox Overview & Calibration Principles
Calibration of mooring instruments is essential to obtain accurate physical and biogeochemical measurements, ultimately minimising errors in transport calculations. 

---

## 🔬 Caldips
For moored CTD instruments (such as MicroCATs), calibration coefficients are obtained via calibration CTD casts (caldips) performed before deployment and after recovery.

### The Caldip Process
1. **Mounting:** Moored instruments are physically attached to the shipboard CTD rosette frame.
2. **Caldip:** A deep cast is executed, covering the full pressure ranges the instruments will encounter while deployed.
3. **Bottle Stops:** During the upcast, the rosette performs 12 distinct bottle stops of 5 minutes each.
4. **Analysis:** Comparing the moored data against the 1Hz-bin averaged shipboard CTD data generates specific calibration coefficients for:
   * **T** (Temperature)
   * **C** (Conductivity)
   * **P** (Pressure)
5. **Purposes:** The caldips are performed for two main reasons:
   * **Pre-Deployment Checks:** To verify that MicroCATs meet the required accuracy before deployment and to select the correct deployment depths based on their performance.
   * **Delayed-Time Processing:** To calibrate mooring instruments to obtain the accurate physical measurements needed to detect climate trends.

> ⚠️ **Toolbox Scope Note**
> Mechanical current meters and Acoustic Doppler Current Profilers (ADCPs) are **not** calibrated using these lowered rosette casts. However, in later stages, calibrated data from nearby MicroCATs may be used to correct current meter/ADCP pressure. Additionally, a combination of calibrated MicroCAT data and vertical T/S-profiles from climatology may be used for speed-of-sound corrections.

---

## 🧪 Biogeochemical & Delayed-Time Calibration
as biogeochemical sensors measuring variables such as **pH** and **dissolved oxygen** have a pressure drift which is lost as soon as the instrument is brought up, calibration is handled different. Here, a CTD cast in close proximitry of the mooring is performed after the mooring is deployed and before the mooring is recovered. Water samples are drawn if possible at the deployment depth of the sensor.

* **Methodology:** Data is calibrated post-cruise by comparing sensor logs directly to discrete water samples collected from the rosette during pre-recovery and post-deployment CTD casts close to the mooring location.
* **Future Standards:** While our long-term data management aims to fully align with **GOSNAP and GO-SHIP guidelines** for these sensors, these specific biogeochemical calibration workflows are **not yet integrated** into this MATLAB processing toolbox.

---

## 📋 General Processing Stages
Regardless of the instrument, data moving through this toolbox generally follows six distinct processing phases:

### Real-time processing – at-sea
1. **Initial Processing Setup:** Creating the data processing metadata (.dat) files.
2. **Raw Data Ingestion:** Downloading, renaming and archiving raw files from the instruments into a standard directory structure (see [[Directory-Tree-Standards]]).
3. **Format Conversion:** Converting raw instrument formats to standard rodb or NetCDF formats (stage 1 processing).
4. **Data Trimming:** Trimming deployment/recovery transients, generating basic statistics, and creating summary quality assurence plots (stage 2 processing).

### Delayed-time processing – at-home
5. **Calibration & Quality Control:** Applying caldip coefficients (where applicable) and flagging routines to the moored MicroCAT data after final calibration of CTD data.
6. **Data Gridding:** Interpolating data into a regularly gridded dataset in space and time for each mooring and combine different mooring deployment periods.
