# SCENARIO

The City of New Orleans passed a Law in 2004 making possession of 9 or more unique rhinoceros’ images a serious crime. The network administrator at the University of New Orleans recently alerted police when his instance of RHINOVORE flagged illegal rhino traffic. Evidence in the case includes a computer and USB key seized from one of the University labs. Unfortunately, the computer had no hard drive. The USB key was imaged and a copy of the dd image is the case1.zip file you’ve been given.

In addition to the USB key drive image, three network traces are also available these were provided by the network administrator and involve the machine with the missing hard drive. The suspect is the primary user of this machine, who has been pursuing his Ph.D. at the University since 1972.


***

### REQUIREMENTS

- Windows Machine
- Autopsy Installed

### PURPOSE

- Reading a scenario
- Verifying a hash value
- Extracting files from a disk image with Autopsy

***


## DOWNLOAD - EVIDENCE FILE

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/cfddf101-80e4-430a-9164-c34b5c9f6bca)


***


## VERIFYING - HASH VALUES

> Drag the case1.zip file and drop it on the Hashcalc window.

> Both the Values **MATCH**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/ebec088a-7e56-463e-9d8a-3a25ad2c408a)
![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/a5ce4a4b-00e1-4eb0-af1c-f32ca052e93f)

### (1) TASK : F201.1
 
  - 1st Portion of **SHA1**

    - Flag : **a46f**


***


## UNZIPPING - EVIDENCE FILE

> Extracting all to the same folder.

> Right-click the **case1.zip** file and click **Extract All...**. 

> Click the **Extract** button.

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/b2281265-d165-423f-b723-6f6567bb60e0)


***


## CREATING AN AUTOPSY CASE

> - Launch **Autopsy**. 
> 
> - In the Welcome box, click **New Case**.
> 
> - Make these **selections** :
> 
>   - Case Name: Name your case **F201**
> 
>   - Base Directory: Select your **Documents folder** and click **Next**.
> 
>   - Assign it a case number of **F201** and click **Finish**.
> 
>   - "1. Select Host" page, click **Next**.
> 
>   - "2. Select Data Source Type" page, accept the default of "**Disk Image or VM File**" and click **Next**.
> 
>   - "3. Select Data Source" page, click **Browse**, navigate to the **RHINOUSB.dd** file, and double-click it. Then click **Next**.
> 
>   - "4. Configure Ingest" page, click the "**Select All**" button and click **Next**.
> 
>   - "5. Add Data Source" page, Click **Finish**.

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/05746dc0-1c53-4f86-bafb-d469af5e8e88)

### (2) TASK : F201.2
 
  - **MOTHER** & **CHILD** **RHINO** 🦏 

    - Flag : **f0105864.jpg**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/bfae1d2c-b8bf-486b-82b0-d5fec367f30d)


***


## EXAMINING – DELETED FILES

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/480e8b80-a194-4ac2-a03e-d94647afb315)

***


## SORTING BY FILE TYPE

> •	In the top right pane, scroll to the **right**. 
> 
> •	Click **MIME Type**, outlined in red in the image below, to sort the files.
> 
> •	Put the **application/msword** file at the top.

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/6810f3f9-9a4b-463b-bf29-905c220a2da8)

### (3) TASK : F201.3
 
  - **Reading** the **Diary**
  - The **application/msword** file is a diary

    - Flag : **Missing HARD DRIVE location**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/173f2dec-e3dd-4559-bcbc-1977b17acad1)


### (4) TASK : F201.4
 
  - **EMAIL ADDRESS**

    - Flag : **Unalloc_18_279040_259506176**
    - Flag Image : **f0103512.jpg**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/d0c4f91a-c4e9-4a62-9782-c921651b4678)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/05e17d4b-6fd9-4758-b263-df4660321c03)


***


