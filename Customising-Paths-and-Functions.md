# Customising Paths and Functions

If you need to modify default directories, add cruise-specific exceptions that do not follow standard conventions, or integrate new input/output files for a new instrument, you will need to edit the core configuration scripts. 

### Core Configuration Files

| Script / Function | Purpose | Typical Modification |
| :--- | :--- | :--- |
| `m_setup.m` | Core environment setup | Editing or adding default paths for specific institutions (e.g., project `'osnap'`, location `'atsams'`). |
| `moor_inoutpaths.m` | Data path routing | Adding or changing input/output directory structures for specific instruments or operations. |

To modify these files directly from the MATLAB command window, use the `edit` command:
```matlab
>> edit moor_inoutpaths
>> edit m_setup
```
> ⚠️ **Best Practice:** Usually cruise-specific exceptions that do not follow standard conventions should be added an the end of a file or where suggested in the help menu of the script/function.

> ⚠️ **Best Practice:** Always create a backup or work on a separate Git branch before making structural changes to `m_setup.m` or `moor_inoutpaths.m` to avoid disrupting active cruise processing loops.

---

### Exploring and Understanding Functions

If you want to understand how a specific processing script works, modify its internal logic, or check its required arguments, you can inspect or query it directly within MATLAB. 

Using `mc_call_caldip` as an example, you can use the following commands:

* **View Documented Help:** To see the function's description, inputs, outputs, and syntax without opening the file, use the `help` command:
  ```matlab
  >> help mc_call_caldip
  ```
* **Open the Source Code:** To view the actual script logic, add comments, or alter how data formats are parsed, use the `edit` command:
  ```matlab
  >> edit mc_call_caldip
  ```

---

### Adding a New Instrument to the Toolbox
> 💡 **The Advantage of Centralized Paths:** Defining filenames and paths in a single, dedicated script means that if you ever need to change your data directory structure, you only have to edit `moor_inoutpaths.m`. The updates automatically propagate across all processing stages, removing the need to manually hunt down and edit every single loading script. This architectural design also makes the toolbox easily adjustable when working with legacy datasets or external cruise structures that do not follow our suggested directory tree.

> 💡 **How Auto-Propagation Works:** The `moor_inoutpaths` function automatically builds consistent file paths and names by combining global variables (like cruise ID) with your input `datatype` and `loc` (cast number or mooring ID) using MATLAB's `fullfile` and string formatting.

If you need to add a completely new instrument type to the toolbox, you must register it within this central configuration file and call it in your processing scripts.

#### Step 1: Define the New Instrument Paths
Open `moor_inoutpaths.m` and add a new case identifier inside the `switch datatype` block. Define your custom storage directories and filename naming patterns within this block:

```matlab
switch datatype

    case 'my_new_instrument'
        moor = loc;
        pd.rawpath    = fullfile(mg.moordatadir, 'raw', mg.cruise, 'my_new_instrument', moor);
        pd.infofile   = fullfile(mg.moordatadir, 'proc', moor, [moor 'info.dat']);
        
        % Define your custom processing paths and file patterns
        pd.stage1path = fullfile(mg.moordatadir, 'proc', moor, 'my_new_instrument');
        pd.stage1form = [moor '_%4.4d.raw']; % The %4.4d matches the instrument serial number (e.g., rteb1_07_2024_6829.raw)
```

> 💡 **Formatting Note on `%4.4d`:** The `4` specifies the *minimum* number of digits to display (padding shorter numbers with leading zeros); if a serial number has 5 or more digits, MATLAB dynamically expands the string so your data is never truncated.


#### Step 2: Call the Paths in Your Default Processing Script
In your main instrument execution script (e.g., a new stage-1 processor script), call `moor_inoutpaths` using your new instrument keyword to automatically load the structured file locations:

```matlab
% Query the central routing function to retrieve the configured paths
pd = moor_inoutpaths('my_new_instrument', moor);

% Access the propagated naming structure and file paths directly to format your filename
outfile = fullfile(pd.stage1path, sprintf(pd.stage1form, sn)); % Where 'sn' is the serial number integer
```
