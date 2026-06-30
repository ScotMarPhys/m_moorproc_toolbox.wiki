# 🌊 At-Sea Setup

At Sea, when using a NOC-OCP server, m_moorproc_toolbox will be set up using MEXEC. 

If you do not want to use MEXEC at sea, follow [At Home & Local Setup](At-Home-&-Local-Setup)

```diff
- Add details how to setup m_moorproc_toolbox using MEXEC
```

Login to ship-server as instructed at the befinning of the cruise.
```bash
Ubuntu/home/$User_name:>>
# Change to work directory: "/data/pstar/"
>> cdwd
# Start matlab, setup will run automatically
>> matlab&
```
In the Matlab prombt you will have to choose between LADCP, moored or CTD/underway processing. Choose moored:

```matlab
tunning sea startup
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
       operator: 'sams\sa07kb'
      cruisedir: '/data/link_to_pstar_primary/projects/osnap/cruises/dy174'
     ctddatadir: '/data/link_to_pstar_primary/projects/osnap/cruises/dy174/data/ctd'
      reportdir: '/data/link_to_pstar_primary/projects/osnap/cruises/dy174/dy174/report_tables'
    moordatadir: '/data/link_to_pstar_primary/projects/osnap/moorings'
```
