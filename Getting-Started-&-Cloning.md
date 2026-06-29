# Repository Setup, Cloning & Branching

This page covers how to download the toolbox locally, configure your working environment, and follow our standardized branch workflows for cruise deployment.

---

## 📥 Cloning the Repository

You can clone the repository to your local computer using one of the two methods below. 

### Method A: HTTPS (Recommended for daily laptop work)
This method handles authentication automatically via your web browser.
```bash
git clone git@github.com:ScotMarPhys/m_moorproc_toolbox.git
```

### Method B: SSH (Requires a configured public SSH key)
```bash
git clone git@github.com:ScotMarPhys/m_moorproc_toolbox.git
```

### Method C: Zip Download (Without Git)
If you do not have Git installed, click the green **Code** button on GitHub and select **Download ZIP**.
*⚠️ Note: Ensure you select the correct branch on the GitHub web interface *before* downloading the zip file.*

---

## 🔀 Branch Management

We follow strict naming conventions to prevent conflicts. The `main` branch is protected and contains the final, stable code. All active processing must happen on dedicated cruise or training branches.

### 1. Switching to an Existing Cruise Branch
Before processing data from a specific cruise (e.g., `JC238` or `dy174`), switch to its remote branch tracking target:
```bash
git switch <branch_name>
```

### 2. Creating a New Local Branch
If you are starting a new cruise processing path or running a practice run, create a local working branch:
```bash
git switch -c training
```

### 3. Pushing Your Branch to GitHub
To back up your local branch or share your code edits with the remote server:
```bash
git push -u origin training
```

---

## 🚢 Onboard Processing Workflow (Crucial)

* **Offline Copy**: You must take a full physical copy of your specific cruise branch onto the ship's local directory layout (e.g., `osnap/exec/$cruise/`). Do not rely on an active internet connection at sea.
* **Syncing Back**: Once you return to shore or gain a stable internet connection, push your changes back to the remote repository. 
* **Pull Requests**: Raise a Pull Request to merge your cruise branch into `main` directly after the cruise for vital on-ship hotfixes, and a final one after land-based sensor calibrations are frozen.
