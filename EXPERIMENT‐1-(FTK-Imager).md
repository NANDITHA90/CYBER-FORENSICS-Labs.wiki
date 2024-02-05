***

**V NANDITHA**

**CB.SC.P2CS23018**


***





# DISK IMAGING USING FTK IMAGER

- Copying image from **SOURCE(S)** to a **TARGET(T)** Device`     :    `**(S)--------------------COPY IMG-------------------->(T)**

- About :

  - Create Forensic Image
  - Check Integrity of Data
  - Analyse Forensic Image

- **FTK**

  - Copies Data Bit-by-Bit 
  - Handles Slack Space (Unallocated Space in storage system)
    - May contain remnants (of Deleted files)
    - Can Reveal Hidden Artifacts (Metadata)
    - Indicates User Activity


## (a) Creating Disk Image

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/a46de2b5-650d-403b-872b-b6b5aca162eb)

  - Go to : `File`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/831402c5-2725-46ef-85ec-ff5b7eb885ab)

  - Select : `Create Disk Image`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/0e76fb22-808a-4eed-8ad5-1e2f1ccae3c8)

  - Select : `Physical` 

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/e3c9efbb-c08d-4198-bcc0-65ecbd68ecb9)

  - Select the **USB** Drive 

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/d6f8d8dd-e6ac-4d28-a4fa-f90f7bf07f75)

  - Click : `FINISH`
  - Click : `ADD`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/bdf5a5e5-61f1-4ac3-997e-43db88a11b53)

  - Select : `Raw`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/4c962cbb-ac01-4385-8176-566bc0988157)

  - **Add** Details

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/ee35567c-59dc-44ad-89e5-36a49d6fdeb4)

  - Select **Image Destination**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/db681d68-60f4-4a4c-9869-fdfc139f52ce)

  - Image Destination got **Added** 

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/a9d68648-5b6c-48c8-9d64-34c856646837)

> Click : `START`

  - Creating Image

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/79eb2461-888f-4dd7-81b5-fc650617871a)

> Creating Disk Image can take some time.

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/03838d0e-815f-4ba9-968f-cdcbde8773df)

  - **Verifying**

> Drive/Image Verify Results -----> Calculates the Hash Value & Checks the Integrity (SHA1 / MD5)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/b4e834eb-cc5c-47bd-b730-ff6b1ee28bb9)

> **MATCH**

- We can also observe a **TEXT Document** in the Destination Folder in which we have saved

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/13efe5d2-f924-442a-b672-6c629f581526)

- **Destination Folder**  ---> **Disk Images**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/171ae8f3-35bd-4419-a565-e2f128f88d91)



## (b) Image Mounting

  - Go to : `File`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/3b18d297-d189-4ebe-b2d0-e98c93bd869d)

  - Select : `Image Mounting`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/125d0ddd-79d9-4528-8aba-c67bb05e3826)

> Browse for the File

> Select  : `VN.001`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/5e100372-af6b-4f83-ab6d-fe22168e611e)

> Click : `Open`

- Now, We can observe that it got added.

- **Mount** it now.

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/8394c76a-6f6a-4a2d-a05a-f511ca1b4c2b)

- It Got Mounted

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/50e5fdd9-224b-4099-9848-e842d261b186)

- Now, We can Check : `This PC`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/38babd90-e842-4720-8a65-69749730205f)

- Go to : `[root]`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/13d646af-b5b4-4314-959a-8f828bb68b77)

- In the `[root]` Folder

> The Images in Pen-drive are available here.

> These files **cannot be Deleted**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/942e3df4-f461-44d8-b0d3-488049217622)


