***

**V NANDITHA**

**CB.SC.P2CS23018**


***

# Creating Forensic Image of PenDrive

- DD Command 

  - Disk Imaging 
  - Disk Cloning
  - Converts and Copies  -----> Allows to Copy and Convert the data files
  - Data Duplicators (Data Dump) / Disk Duplicators
  - Bit-By-Bit (Recovers-Copy of all Information) [Slack Space, Unallocated Space] / Copying Partitioning

## DD Commands


### Converting

- `sudo bash`

  -  Allows you to have **Root** privileges 

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/94289985-9aa7-4aeb-9009-2d42467140ea)


### Displaying Disks

- `fdisk -l`

  - Displays the Disk Partitions in the System

  - We can Observe the name of my Disk : `SanDisk 3.2 Gen1`, `Flash Disk`

  - It is Available in the `/dev/sdb1` Device

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/9bbd5c6e-5dc8-4e67-ba8b-7ba395fb933e)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/ba00eb1a-be81-4d32-a289-014cf75990d9)


### Storing It

- `dd if=/dev/sdb1 of=kali.img`

  - `if=/dev/sdb1` ---> Input File ---> Takes **/dev/sdb1** as the Input File

  -  `of=kali.img` ---> Output File ---> Stores the Output in **kali.img**

  - An Image file gets created in the respective Directory ---> Bit-By-Bit copy will be getting Stored

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/d371132a-9838-4cac-ab99-bf2f100b741a)

> We can also store it in another file format
>
>  - `dd if=/dev/sdb1 of=kali.iso`
>
>  - `dd if=/dev/sdb1 of=kali.img bs=512 conv=noerror,sync`
>
>    - `bs` ---> Setting Size
>
>    - `conv=noerror,sync` ---> Conversion happens even if some error occurs 

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/6f27748b-e95e-4823-b3f7-69eeb4ac508b)

- Forensic Image of **Pendrive** is **Created**



## Differences

- Disk Imaging 

  - Bit-By-Bit Copy of all the information
  - Data, Slack Space, **Free Space**, Data, Unallocated Space -----------------> Data, Slack Space, Data, Unallocated Space
  - **Free Space** doesn't get Copied during Disk Imaging
  - Compressed Form of the Disk/Drive
  - Order of Files are NOT Preserved
  - Defragmented (While Restoring)

- Disk Cloning

  - Bit-By-Bit Identical Copy of all the Disk
  - Data, Slack Space, **Free Space**, Data, Unallocated Space -----------------> Data, Slack Space, **Free Space**, Data, Unallocated Space
  - **Free Space** also gets Copied during Disk Cloning
  - Uncompressed Form 
  - Order of Files are Preserved

- `dd if=/dev/sdb of=/dev/sdc conv=noerror`
> Clones the Input File **/dev/sdb** to the Output File **/dev/sdc** 

- `dd if=/dev/sdb of=kali.dd conv=noerror`
> **kali.dd** ---> Cloned File of Particular Disk
>
> `.dd` ---> Cloned File, Raw File, Uncompressed

- `dd if=/dev/sdb of=/home/kali/Downloads/kali.dd conv=noerror status=progress`
> **status=progress** ---> Shows the Status
>
> We can also set Path of the Output Directory
>
> **conv=noerror** ---> Even though an error occurs during the conversion, it gets Bypassed / goes through it and still processes


## Enhanced DD Commands

### dc3dd

- Command

  - Enhanced Version of DD Command
  - Department of Defense Cyber Crime Centre Data Dump
  - On the Fly Hashing
  - Splits the Output Files
  - Verify Hash Value -------> Chain of Custody
  - To Image and Submit in Court of Law

# Generating HASH

- `dc3dd if=/dev/sdb1 log=K of=test.img
sha256sum test.img > test.img.sha256`

  - **dc3dd** -----> Disk Imaging Tool
  - **log=K** -----> Specifies logging options
  - **log=K** instructs **dc3dd** to log the progress of the operation to a file named `K`
  - **of=test.img** -----> Specifies the output file for the disk image
  - This command **calculates** the `SHA-256` hash value of the disk image file created in the `test.img`
  - **sha256sum** -----> Command used to calculate the SHA-256 hash value of a file
  - **test.img** -----> Specifies the file for which the hash value will be calculated
  - `> test.img.sha256**` -----> Redirects the output of the **sha256sum** command to a file named `test.img.sha256` 
  - `>` ---> Output Redirection (Saved to File instead of Displaying it in the terminal)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/57afbcfa-41b0-4bcc-a45c-2e628d62f17b)

> We can also use another Command : 
>
> - `dc3dd if=/dev/sdb hash=SHA256 log=split_sub ofsz=500M ofs=split_test.img.000`
>
>   - In this each Segment Size is `500M`
>
>   - Sarts with `.000`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/0910df4e-3ab1-444b-bf96-fda215e24a7f)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/2eb4170f-b5cc-4c47-9795-3a4baf5008b1)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/9620dc6a-a06e-4e06-b4fe-73198dc870df)

- `SHA256 Generated` : `97b529cf003741312e27d67fe127bf47ecc76b6c7730360e56e1cb798a63bfe3` for the file **test.img**

# Disk Wiping

- Deleting Data Completely
- Unrecoverable
- Hard Disk Wiping

- What it Does : 
  
  - Over-writes the location with some Random numbers / Data

## Commands

### Check the Disk

- `fdisk -l`

  - From the Displayed Disks, select a Disk which you want to Wipe 

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/3d6afd7a-2c6f-4a8c-babb-4b1000904a11)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/f1df3edd-0acf-4487-ad7f-9496e1ca8147)



### Select the Disk

- `dc3dd wipe=/dev/sdb1`

  - `wipe` -----> Command used to Wipe out the Data Completely (With No Recovery)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/d1ba3aa0-0a65-4867-9375-00afaddf0248)


### Wipe Out Using Pattern

- `dc3dd wipe=/dev/sdb pat=00011`

  - `pat=00011` -----> Over-Writes the Selected Disk with this Pattern 

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/aa541f93-c377-4f5e-b5bf-6356e46d906f)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/43efc372-a076-438e-b825-e2cd4efb437e)


> We can also Over-Write the File with Text
>
> - `dc3dd wipe=/dev/sdb tpat=cfsi`
>
>   - **tpat=cfsi** 
>
>     - c - Complement -----> Each Byte -----> Bit Wise NOT of each byte
>     - f - First Hexadecimal
>     - s - Second Hexadecimal
>     - i - Data Pattern Increments with the Sector

- The Drive Before

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/c16d7d0c-3d09-42f6-93e2-5d077b220040)

- Using Other Pattern

  - `dc3dd wipe=/dev/sdb1 tpat=cfsi`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/15255cc7-86e8-4a61-a768-72d1c7a4eebc)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/ff4b741a-4f3d-434f-ab98-237398919f6a)

> WIPED OUT

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/caed3817-1d13-4973-872d-937ac394cf26)


***













































































