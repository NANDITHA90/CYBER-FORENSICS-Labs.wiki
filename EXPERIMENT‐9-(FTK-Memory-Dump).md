
***

**V NANDITHA**

**CB.SC.P2CYS23018**

***


# FTK MEMORY DUMP

- Snapshot of memory-----------> Captured for memory analysis

- Contains data related to running data process

- Live Memory

- Power OFF - Mostly data is erased/lost

- Encrypted content, windows registry hive, passwords

- Paging - RAM requires extra space to run, so it takes space from RAM

## (a) FTK Imager

- Go to FTK Imager > File > Capture Memory

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/bf7400e4-b705-443b-917e-942b748372a3)

- Browse Folder to Save the File

![Screenshot 2024-02-06 095405](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/0def33c1-e97c-43ca-a4ef-424f3cb84e32)

## (b) Evidence

- Go to File > Add Evidence Item 

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/612a2572-a274-4263-86af-b365dbdb545f)

- Select Source : Contents of a Folder > Next

![Screenshot 2024-02-06 100114](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/f4f236ea-7bc4-4b3e-bbfe-bdff7f26e987)

- Browse the folder that was saved > Next (Finish)

![Screenshot 2024-02-06 100149](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/242ad16e-71b0-400f-805b-213aafdf4192)

## (c) Find

- `CTRl+f` > Find : `89 50 4E 47` ------> `le2fa2dl0`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/f49ec830-a28d-41be-a30d-f5a71b87ceeb)

- `CTRl+f` > Find : `60 82` ------> `le2fa2ea0`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/48d7dd03-493e-4a17-85af-158bdcff107c)


> Now Highlight the Start OFFSET till the End OFFSET

> Copy the HIGHLIGHTED Content

![Screenshot (579)](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/954ec9b1-fc45-453f-a141-8b6bbd1bb49e)

- Open Hex Editor > File > New 

- Paste the Copied Content > Save it in a Folder

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/dc57c2f1-a916-4429-ae25-d472c7783a6b)

- Folder Containing the PNG File :

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/80b0e8a5-28db-49c9-989b-69b5b4ff4b6b)

- Image

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/24122550-b859-4bd8-9623-f570d921a064)





















































