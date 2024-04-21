***

**V NANDITHA**

**CB.SC.P2CYS23018**

***

# VOLATILITY

- Open-Source Memory Forensics Framework

### Download 

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/8fb960c4-4981-4955-af63-19f9a2215feb)

### Extract

> Extract the file 

![Screenshot 2024-04-19 120746](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/d687d8a1-1f75-49c5-8e61-8bdaeab8a89b)

### Checking

- Enter the Directory and Check the Available files

![Screenshot 2024-04-19 115627](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/cc344fb1-c608-49de-ad84-d02aff11120f)

### Execute

- COMMAND :

  - `python3 vol.py -f sample.vmem windows.pstree`
>  - Volatility Commands 
>    - `python3` - Executes the Python 3 interpreter
>    - `vol.py` - Invokes the Volatility framework
>    - `-f sample.vmem` - Specifies the **memory dump file** (sample.vmem) to be analyzed. This is the file from which Volatility will extract information.
>    - `windows.pstree` - Specifies the plugin to be executed. `windows.pstree` is a Volatility plugin used to display process tree information on Windows systems. 

### `SAMPLE.VMEM` FILE

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/60eb7fd4-f250-408e-899a-d0e4a3da1bde)

> - Analyzes the memory dump file sample.vmem and use the windows.pstree plugin to generate and display a process tree of the Windows system that was captured in the memory dump.
>
> - Helpful to understand what's happening between processes running on a Windows system at the time the memory dump was taken.

### `BOB.VMEM` FILE

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/5266a190-5bed-41fe-a001-a113263d0b76)


***


