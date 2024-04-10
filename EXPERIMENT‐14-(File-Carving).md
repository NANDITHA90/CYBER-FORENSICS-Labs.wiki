***

**V NANDITHA**

**CB.SC.P2CYS23018**

***

# FILE CARVING

## ABOUT

- **File Carving** is done to **Get** / **Extract** the Data, Extracting Files or Data Fragments from a **Storage Device** or a **Disk Image** without having Metadata or information about the file system structures.

  - Extracts the Data from a **Damaged / Deleted / Formatted Disk**
  - File carving operates by analyzing the **Raw Binary Data** of a storage device and identifying recognizable **File Signatures** or **Headers**.
  - These signatures provide clues about the **Beginning** and **End of Files**, allowing the forensic analyst to extract files even if they have been deleted or fragmented.
  - If the Drive or the Disk is very much Damaged (Very **Worse Condition**) -------------> Can **Partially** Recover the Data from it.
  - Can be used in **Data Breaches**, **Crime / Criminal Investigation**, etc.

- Data Cannot be Recovered when the Disks or Drives are :

  - **Over-Written** (Like Wiping out using Pattern)
  - **Fragmented** (If Data is Stored in some Random Location)

## STEPS

- Steps Involved :

  - **Header/Footer Identification** : Identifying unique signatures or markers that denote the beginning and end of a file.

  - **Carving** : Scanning through the raw data, extracting data fragments that match known file signatures.

  - **Validation** : Verifying the integrity of the extracted files by checking for consistency and completeness.

  - **Reconstruction** : Reassembling the extracted data fragments into coherent files.

>
> **SEARCHING**
>
> - Starts Searching with 
>
>   - Header --------> Signature of File (Eg. `FF D8 FF E0` - `jpg`, `89 50 4E 47` - `png`)
>
>   - Footer --------> Signature of File (Eg. `60 82` - `png`, `FF D9` - `png`)

## TOOLS

- Tools Used for Carving

  - Foremost
  - Autopsy
  - PhotoRec
  - EnCase
  - EnCase Forensic
  - R-Studio
  - TestDisk
  - Bulk Extractor
  - Volatility

## FOREMOST

- It is an open-source file carving tool primarily used for recovering image and multimedia files. 
- It operates on a wide variety of file systems and is capable of extracting files even when file system metadata is unavailable.

  - Data Recovery Tool
  - Linux / Unix Based
  - Detects Headers / Footers, Data Structures, etc.
  - Valid for : 

    - Images
    - Videos
    - Audio
    - Documents

## COMMANDS

### (1) Check Available Drives

- Command : `fdisk -l`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/f6aead73-7e00-4d6c-aea9-4716aca35e38)

> SELECTING : `/dev/sdb1`

### (2) Create a DD File (`.dd` File)

- Command : `dd if=/dev/sdb1 of=/home/kali/VNANDITHA/kali.dd status=progress conv=noerror`

> `dd` - To create **.dd** File
>
> `if=/dev/sdb1` - Input File (**/dev/sdb1**)
>
> `of=/home/kali/VNANDITHA/kali.dd` - Output File (Will be Stored in **Kali.dd** which is located in `/home/kali/VNANDITHA/` Directory)
>
> `status=progress` - Shows the Progress of the Process
>
> `conv=noerror` - During Conversion, if there's an error, it'll bypass it and go through it
>

> STARTED

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/4b2afdae-5e41-486a-88c7-b2fbc8e7a995)

> A `.dd` File got Created in the respective mentioned Directory 

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/cc5d7f89-b16e-4b68-aead-80b815889601)

> COMPLETED CREATION

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/4b5f685e-e24f-436a-b50b-415d62f50790)

### (3) INSTALLATION

- Command : `sudo apt install foremost`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/26e8be55-8407-4fd3-8b00-92da6a767ccb)

### (4) GET HELP

- Command : `foremost -h`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/83b19392-59b3-4c5e-980c-d1ce53e6d0fa)

### (5) CREATE A FOLDER 

- Create a Folder in Kali Linux

  - Under Directory : `/home/kali/VNANDITHA/`

  - Folder Name : `foremostrecoveredfiles`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/c26918d2-682b-4c11-a2d1-3f3c80ac4e04)

### (6) RECOVER THE FILES

- Command - `foremost -v -t all -i /home/kali/VNANDITHA/kali.dd -o /home/kali/VNANDITHA/foremostrecoveredfiles`

> PROCESS STARTED

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/e234b896-e4b8-4c2c-97a6-9bcf04b35c88)

> We can observe that under `foremostrecoveredfiles`, the Folders are Created with respect to the File Extensions.

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/6f8cc30d-73ce-47e2-816f-0697ea1fa2ca)

> Under File Extension `png`, we can see **2 Files Extracted**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/21cbae84-41ea-4394-909f-c05a8dad862f)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/6dbc0388-4f5d-46dd-8b48-813380dbca1c)

> FINISHED


***


 













































