# Customising Paths and Functions

If you need to modify default directories, register a new cruise path, or tweak how an instrument reads input and output files, you will need to edit the core configuration scripts. 

### Common Configuration Files

| Script / Function | Purpose | Typical Modification |
| :--- | :--- | :--- |
| `m_setup.m` | Core environment setup | Editing or adding default paths for specific institutions (e.g., project `osnap', location `atsams`). |
| `moor_inoutpaths.m` | Data path routing | Adding or changing input/output directory structures for specific instruments, operations. |

To modify these files directly from the MATLAB command window, use the `edit` command:
```matlab
>> edit moor_inoutpaths
>> edit m_setup
```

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

> ⚠️ **Best Practice:** Always create a backup or work on a separate Git branch before making structural changes to `m_setup.m` or `moor_inoutpaths.m` to avoid disrupting active cruise processing loops.
