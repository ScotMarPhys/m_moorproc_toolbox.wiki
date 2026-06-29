# Onboard Git Shift Workflow

```diff
-TODO: Revise instructions below
-TODO: Update all red code with true paths
```

This page describes the standard protocol for handling data processing across separate user profiles on a shared shipboard workstation. To keep data safe, the primary workstation's main repository acts as our local central remote (our onboard "GitHub"). 

Log into the server using your personal user profile as instructed at the start of the cruise. You will have your own local copy of the repository located at:
```diff
-path_to_user_gitrepos\m_moorproc_toolbox_<user>
```

By default, you can only make changes within your user-specific repository. Follow this protocol at the start and end of every watch shift to ensure processing scripts remain synchronized without overwriting work.

---

## 📁 Data Manager Only: Configuring a Local Folder as Git 'origin'

Run this command from inside a local working repository to point the users `origin` to the central folder:

```diff
# Point to a folder on the same computer or local network server
-git remote set-url origin "path_to_primary_workstation_gitrepo/m_moorproc_toolbox.git"
# Check your current origin path
git remote -v
```

---

## ⏱️ 1. At the Beginning of a Shift 

Pull the latest verified cruise changes from the primary server repository into your personal local repository before running or editing any scripts.

```diff
# Ensure you are inside your personal git repository
-cd path_to_user_gitrepos\m_moorproc_toolbox_<user>

# Pull the latest verified updates from the server's cruise branch (e.g., dy214)
git pull origin dy214
```

---

## 🛠️ 2. During the Shift (Active Processing)

* Work **exclusively** inside your personal user-named git repository.
* Do not attempt to modify files directly in other users' directories or the primary central repository folder.

---

## ⌛ 3. At the End of a Shift (The Clean Up)

Save your progress locally, then push your working branch up to the primary workstation under a unique remote tracking branch name matching your repository configuration.

```diff
# Stage all changes made during your shift
git add .

# Commit changes with a descriptive message detailing the casts/instruments processed
git commit -m "Processed casts 012 to 015, updated SBE37 SN1234 calibration offsets"

# Push your current branch to the primary server as a unique user tracking branch
# Syntax: git push origin <local_branch>:<remote_branch_name>
-git push origin dy214:m_moorproc_toolbox_<user>
```

---

## 🎛️ Data Manager Routine

To maintain a clean dataset, processing users do not merge code directly into the main repository branch. The Data Manager acts as the gatekeeper, fetches user updates, reviews changes once per day, and merges them if they are deemed worthwhile:

```diff
# 1. Switch to the primary central cruise repository
-cd path_to_primary_gitrepo\m_moorproc_toolbox
git switch dy214

# 2. Fetch all user branches from the local server remote tracker
git fetch origin

# 3. Inspect the modifications made by a specific user during their shift
-git diff dy214..origin/m_moorproc_toolbox_<user>

# 4. If the calibrations and processing metrics look correct, merge them into the master cruise timeline
-git merge origin/m_moorproc_toolbox_<user>

# 5. Push the updated master cruise timeline to the server baseline
git push origin dy214
```

---

## 💡 Why we follow this standard at sea:

* **Prevents Overwriting**: Because everyone pushes their local repository changes to a specific remote branch matching their repository identifier name (`m_moorproc_toolbox_kristin`, `m_moorproc_toolbox_lewis`), users cannot accidentally erase or overwrite each other's configurations mid-cruise.
* **Central Quality Control**: Ensures all calibration coefficients and script updates pass a manual verification check before becoming part of the official cruise archive.
