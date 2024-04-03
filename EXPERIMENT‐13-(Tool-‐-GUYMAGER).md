***

**V NANDITHA**

**CB.SC.P2CS23018**


***

# GUYMAGER

- Guymager is a Kali Linux GUI Tool, it can perform both Disk Imaging as well as Disk Cloning

  - Disk Imaging : 

    - Bit-By-Bit Copy of the Data
    - Compressed Format
    - Copies everything except Free Space
    - Exact Copy of Functional Data

  - Disk Cloning

    - Over-Writes the Entire Output File with Disk [Recommended to use 2 PenDrives -------> Cloning One PenDrive to Another PenDrive]
    - Uncompressed Format
    - Copies everything including the Free Space
    - Exact Replica of the Disk


## Commands

### INSTALLATION

- `sudo apt-get install guymager`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/0d30941d-5777-4b7c-bb58-2a9473ca93c8)

### START GUYMAGER

- Make sure you have Inserted a PenDrive
  
  - `sudo fdisk -l`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/9a57836a-23b2-40e7-87e1-58c93416d5e1)

> A PenDrive is Inserted

- `sudo guymager`

> STARTING

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/b874fe66-3ada-44d7-a4f3-13712f4ac70f)

- On the Opened Tab

  - Right Click on **State** (On Selected PenDrive)
  - Select **Acquire Image**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/d97ec6a0-60e0-43e8-a374-ce84c11af375)

- Acquiring Image

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/a1e2df85-ec2e-4126-ac41-c9a80307ecf9)

- Select Exert Witness Format and Fill the Details

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/38f8f304-fe81-4827-8c89-8262e6e8e6f7)

- Click on **START**

> RUNNING

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/4bcee97a-de32-4838-91e3-251db08f234a)

> - When you Select **Linux DD Raw** Image 
>
>   - It'll give a Single DD file (`.dd` File)
>   - Should also Uncheck the Split Image Checkbox
>
> - When you Select **Expert Witness Mode** 
>
>   - It Gives Output in a **Segment-By-Segment** Format
>   - It Starts with `.E01` 

- It is Finished 

  - It says It's `Verified and OK`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/82daa797-4e0a-4dda-ac12-8f98f1043e0a)

- We also got the `HASH Value` of the Created Image file

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/8aa2be56-07fd-40bd-897a-3e08a6a30197)


***



















































































