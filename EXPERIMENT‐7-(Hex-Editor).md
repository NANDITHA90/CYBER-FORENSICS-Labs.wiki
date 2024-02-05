***

**V NANDITHA**

**CB.SC.P2CS23018**

***

# HEX EDITOR

- **Hexa-Decimal** Format ----> **Hex Editor Tool**

- This format gives **METADATA**

## (a) Pen-Drive Files

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/c492a597-72e9-4555-9bcd-ad5541333836)

## (b) Hex Editor

- Launch Hex Editor

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/a02ff07d-806a-46fc-8600-00e013eb79a2)

- Click : `FILES`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/b6eb4194-ea34-480d-aa3f-950091b4316f)

- Click : `OPEN`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/c283972c-ee15-4533-9290-0a79bd02d87d)

- Select : An Image from your Removable Drive

> Selecting : **vn1**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/628828c4-9af6-4989-a93a-f0111951d092)

- Hex Editor

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/fdd4f2f9-5234-4256-b8df-59a9ff6ec685)

> 89 50 4E 47 -----> **PNG File**

> FF D8 FF E0 -----> **JPG File**

> 89 ---------------> PNG Always starts with Hexadecimal Value (PNG File Signature)

> 0D 0A -----------> Carriage

> 60 82 -----------> End Of File (For PNG)

> FF D9 -----------> End Of File (For JPG)

## (c) Format

- Delete the Data available in the Removable Drive

- Then, FORMAT the Removable Drive

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/faf9d967-1bd5-43f6-b2ce-8ecf4a97b05a)

- Now, check the Hex Editor

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/246ada3b-57bf-4dd4-9488-e8c7bc030b30)

## (d) Tools

- Open : `Tools` > Select : `Open Disk`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/50b61316-cb85-42ff-a15c-a6e5ed0a3a08)
 
- Select : **Removable Drive** > Click : `OK`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/06ba7f45-94ba-474e-9218-e46ee8eb04bb)

- A New File Appears : `RVG (G:)`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/4646358a-ba63-4e03-a28f-2568a8c1356c)

## (e) Search

- Open : `SEARCH` > Select : `FIND`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/3f14a8bb-d362-40f3-b677-e3cbbb4becbd)

- Search in Hex-Values
  - Search for the HEX VALUE of the Files that have been deleted earlier.
  - `89 50 4E 47 0D 0A`

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/eab71386-f4f7-4574-81e7-0f0e4ffb5094)

- After Clicking on OK

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/cdc68207-ae9f-4a67-b045-efc6fbe93a27)

- Right-Click (on the selected part) > Select : **SELECT BLOCK**

> Note Down the Start OFFSET value : `1008000` ----> Click : **OK**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/d635b846-1f20-418b-a442-380a0a495ee0)

- Search for End Of File (60 82)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/564cf1b9-266d-4e9c-bdf1-5ad556a7beb1)

- Got the End Of FIle

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/71b872bd-9c9b-469d-bb24-cc960d3e522b)

- Right-Click (on the selected part) > Select : **SELECT BLOCK**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/306443f1-61af-4001-ae3b-340481c486c9)

> Now, Change the above Start OFFSET Value to the Previously Copied Start OFFSET Value

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/c24ef681-aa05-4117-9bb5-f1e23c34e9c6)

> Click : `OK`

- Hex Editor

> The Folder that was deleted and formatted earlier, is now being HIGHLIGHTED here

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/f728f239-ec8c-44d0-a53e-f1706786a5f7)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/3c3c8431-6ae5-4dc3-94ed-6fccd5f5af3f)

- Now, Copy the HIGHLIGHTED Block 

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/d5997d4b-c2cf-4fc2-b235-9a9364958035)

- Go To : `FILE` > Select : `NEW`

  - Paste it here

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/86bd6039-597c-4341-b6f5-844dd3740612)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/1b0ba7c9-d0b4-41c0-9062-12ae98816d8d)

- Now **Save** the file as **PNG** (as the **Original** file was PNG)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/50382886-0ba5-47c9-bdd8-c21152f2d674)

## (f) Check the Folder

- Go to the Folder where you saved this NEW file.

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/0937b9ca-1312-49c2-b8ea-c6b3230ff6f9)

- The Image that was earlier deleted : **RECOVERED**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/03cc9467-e2b6-494a-9500-a92beb92e8f3)


> RECOVERED

































