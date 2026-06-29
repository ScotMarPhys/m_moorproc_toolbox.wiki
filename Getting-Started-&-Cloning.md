# Repository Setup, Cloning & Branching

This page covers how to download the toolbox locally, configure your working environment, and follow our standardized branch workflows for cruise deployment.

Open your Git Bash terminal and navigate to the directory where you want to install `m_moorproc_toolbox`. See the [Directory Tree Standards](Directory-Tree-Standards) page for our suggested workspace structure.

---

## 📥 Cloning the Repository

You can clone the repository to your local computer using one of the two methods below. 

### Method A: HTTPS (Recommended for daily laptop work)
This method handles authentication automatically via your web browser.
```bash
git clone https://github.com/ScotMarPhys/m_moorproc_toolbox.git
```

### Method B: SSH (Requires a configured public SSH key)
```bash
git clone git@github.com:ScotMarPhys/m_moorproc_toolbox.git
```

*If you need to set up or add an SSH key to your account, follow the official [GitHub SSH Setup Guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).*

### Method C: Zip Download (Without Git)
If you do not have Git installed, click the green **Code** button on GitHub and select **Download ZIP**. Unzip file into the directory you would like to contain m_moorproc_toolbox.

*⚠️ Note: Ensure you select the correct branch on the GitHub web interface *before* downloading the zip file.*

---

## 🔀 Branch Management

We follow strict naming conventions to prevent conflicts. The `main` branch is protected and contains the final, stable code. All active processing must happen on dedicated cruise or training branches.

### 1. Switching to an Existing Cruise Branch
Before processing data from a specific cruise (e.g., `JC238` or `dy174`), switch to its remote branch tracking target:
```bash
git switch <branch_name>
```

*⚠️ Note: Ensure you change directories (`cd`) into `m_moorproc_toolbox` after cloning before trying to switch branches.*

#### Copy-and-Paste Example (Using HTTPS)
You can run all commands at once using the HTTPS option to clone the repository and check out your cruise branch:
```bash
git clone https://github.com/ScotMarPhys/m_moorproc_toolbox.git
cd m_moorproc_toolbox
git switch <branch_name>
```


### 2. Creating a New Local Branch
If you are starting a new cruise processing path (e.g. for cruise DY214) or running a practice run, create a local working branch:
```bash
git switch -c dy214
```

### 3. Pushing Your Branch to GitHub
To back up your new local branch or share your code edits with the remote server:
```bash
git push -u origin dy214
```

---
## 📥 Downloading and Cloning Repository Dependencies

Make sure you also clone and download the external dependencies required by `m_moorproc_toolbox`.  See the [Directory Tree Standards](Directory-Tree-Standards) page for our suggested workspace structure.

* **ocp_hydro_matlab** (Git Repository): Clone the [NOC-OCP/ocp_hydro_matlab repository](https://github.com/NOC-OCP/ocp_hydro_matlab) directly into your `programs/repos_github` folder.
* **GSW Oceanographic Toolbox**: Download the latest TEOS-10 library from the [official Gibbs SeaWater Software page](https://www.teos-10.org/software.htm) into your `programs/others` folder.
* **m_map Layout Library**: Download the mapping tools from the [NOAA AOML m_map distribution site](https://www.aoml.noaa.gov/ftp/phod/hooper/CTDCAL/Jay_toolbox/m_map/map.html) into your `programs/others` folder.

*`TODO: create full list of dependencies`*

---
## 🚢 Onboard Processing Workflow 

* **Offline Copy**: We highly recommend taking a full physical copy of your specific cruise branch onto the ship, including a copy of all dependencies. Do not rely on an active internet connection at sea.

Please see the [Onboard Git Shift Workflow](Onboard-Git-Shift-Workflow) page for our suggested standard git routine when working with local user repositories on a shared workstation at sea.

---
## 🏠 Back On Shore Processing Workflow 
* **Syncing Back**: Once you return to shore or gain a stable internet connection, push your changes back to the remote repository. 
* **Pull Requests**: Raise a Pull Request to merge your cruise branch into `main` directly after the cruise for vital on-ship hotfixes, and a final one after land-based sensor calibrations are completed. 
  * *⚠️ Note for OSNAP users: In practice, separate `<cruise>-noc-proc` and `<cruise>-sams-proc` branches may exist if moorings are being calibrated simultaneously by different institutions. In this case ensure, all relevant changes are fed back into the main branch via pull requests.*
* **Create Release/DOI**: For the final calibrated data, create a repository release. Ensure the repository is linked to Zenodo before you create the release to trigger automatic DOI generation, and provide this code DOI to BODC when submitting the data.

