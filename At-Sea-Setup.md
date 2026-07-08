# 🌊 At-Sea Setup

At sea, when using a NOC-OCP server, `m_moorproc_toolbox` will be configured using MEXEC. 

If you do not wish to use MEXEC while at sea, please follow the [At Home & Local Setup](At-Home-&-Local-Setup) guide.

## Setup MATLAB using MEXEC

```diff
- Add details how to setup m_moorproc_toolbox using MEXEC
```

## Using the NOC-OCP server for data processing
Log in to the ship server as instructed at the beginning of the cruise.

### 💻 In the Bash Terminal

```bash
# Log in to the ship server via SSH and change to the processing work directory
# Example below for server 'kolea' and user 'kristin'
kristin@kolea:~$ cdwd

# The prompt updates to show your new location '/data/pstar' or '/data/link_to_pstar_primary'
kristin@kolea:/data/pstar$ 

# Start MATLAB in the background
kristin@kolea:/data/pstar$ matlab &
```

### 🎛️ In the MATLAB Prompt

When MATLAB launches, you will be asked to choose between LADCP, moored, or CTD/underway processing. Enter `2` to select moored processing:

```matlab
running sea startup
processing LADCP (1), moored (2), or CTD/underway only (0)?   2
start year of this cruise?   2024
DY174, 2024
-----------------------------------------------------------------------------------------------
ran the dy174 setup file to open the paths to
/data/link_to_pstar_primary/programs/repos_github/m_moorproc_toolbox
/data/link_to_pstar_primary/projects/osnap/moorings
/data/link_to_pstar_primary/osnap/cruises/dy174/data/ctd
MOORPROC_G contains:
         cruise: 'dy174'
     cruise_ctd: 'dy174'
        project: 'OSNAP'
       location: 'atsea'
        basedir: '/data/link_to_pstar_primary/projects/osnap'
           YEAR: 2024
       operator: 'kristin'
      cruisedir: '/data/link_to_pstar_primary/projects/osnap/cruises/dy174'
     ctddatadir: '/data/link_to_pstar_primary/projects/osnap/cruises/dy174/data/ctd'
      reportdir: '/data/link_to_pstar_primary/projects/osnap/cruises/dy174/dy174/report_tables'
    moordatadir: '/data/link_to_pstar_primary/projects/osnap/moorings'
```
