***

**V NANDITHA**

**CB.SC.P2CS23018**


***

# GUYMAGER

- Guymager is a **Forensic Imaging Tool** used primarily for creating **Forensic Images** of storage devices such as **hard drives**, **USB drives**, **memory cards**, and **disk partitions**. 
- It is designed to create bitwise images of storage media, ensuring a precise and complete copy of the original data.
- Guymager is a Kali Linux GUI Tool, it can perform both Disk Imaging as well as Disk Cloning.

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

### ACQUIRING IMAGE

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/a1e2df85-ec2e-4126-ac41-c9a80307ecf9)

- Select Exert Witness Format and Fill the Details

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/38f8f304-fe81-4827-8c89-8262e6e8e6f7)

- Click on **START**

> RUNNING

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/4bcee97a-de32-4838-91e3-251db08f234a)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/491cedb0-32d1-4a4d-a9ce-415d335431fa)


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

### CHECKING HASH

- We also got the `HASH Value` of the Created Image file

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/8aa2be56-07fd-40bd-897a-3e08a6a30197)

> `B1.info` File Created

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/15b359a0-5739-4e93-91ae-9b0d66a6a965)
![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/78a6e236-51c6-4193-a22a-1ff856aaac34)


- Other Created Files' **HASH** Value

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/1022a4c0-1654-45b7-a61d-32eb6258e8ba)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/e94bfb87-8d0b-4a7c-9303-a4653fbc9ccc)

 > `B2.info` File Created

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/98d1ba52-da92-4655-84b8-ed001f8c89ba)
![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/e0ef9b79-42a4-495e-a150-d6520a707644)

- **Verification and Integrity Checking** : 

  - After creating a forensic image, **Guymager** can perform **verification and integrity checks** to ensure the **accuracy** and **integrity** of the image. 

  - This involves **comparing** the **checksums** of the original device and the **forensic image** to **confirm** that they **match**, indicating a **successful and reliable imaging process**.


***



















































































