
***

**V NANDITHA**

**CB.SC.P2CYS23018**

***

# PRESERVING / SECURING

- Snapshot of Memory------------> Captured for memory analysis
- Contains Data related to running data process
- It's related to Live Memory
- Once Powered Off -------------> Mostly the data will be LOST / Erased
- Encrypted Content, Windows Registry Hive, passwords
- PAGING --------> RAM requires extra space to tun, so it takes space

> Steps : FTK Imager > Add Evidence > Image File > Select earlier Created Folder (.001) > Evidence Tree

> In the Evidence Tree

> Steps : **Right Click** (on the file that had to be preserved) > **Add to Custom Content Image (AD1)** > Select **Highlighted** Partition (on left panel) > Select : **Create Image** (on Bottom) > Click : **Add** > Give Evidence Item Info > Write the **Information** Required > Next > Select Image **Destination** (Browser: Disk Imaging3) > Next > Gets Added > **Finish** -----> Creating Image -----> Drive/Img Verify Results (Hash is Created). 

## (a) Capturing Memory

- Open : **FTK Imager (File)** 
- Click : **Add Evidence Item**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/f8fe96a9-cbaa-4f72-832b-29b14528fedc)

- Select Source : **Image File**
- Click : **Next**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/e941ef32-8cb5-4868-a6e5-fa267f2b9611)

- Browse Earlier Created Folder (USB-001.001)
- Click : **Next**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/367ca9c4-5d71-4e85-9988-2cc204adb73c)

- Now in the Evidence Tree you can see the VN-PENDRIVE

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/ec565309-c05e-45cb-879c-7d5746884140)


## (b) Preserving / Securing

- **Right Click** on the File you want to Preserve
- Click : **Add Custom Content Image (AD1)**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/84b710a8-0a27-4e01-a5b4-801d88cef9eb)

- On the Left Panel : Select the **Highlighted** Item
- And then, Click on Create Image (on the Bottom of the Page)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/5a5cbb37-531a-4d13-b875-d7cb59c5a941)

- Then, Click on : **ADD**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/0978aaeb-7c95-49db-a54f-678783280ee7)

- Give the **Case** Details

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/8213bcc3-8ba3-4109-a332-217ccb58b1d0)

- Browse : Destination Folder (To Save the File Encrypted)
- Give the **Image Fragment Size** : **50**
- Select the **Check-Box** for **Encryption**
- Click : **Next**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/6862ea3f-391e-48d5-9259-391aac5b454d)

- It'll ask for **Password** 
- After setting a password, Click **Next**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/10fac63a-ad9d-4144-bd13-5365c9ea20bf)

- Now it got added
- Click : **START**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/4d1ac573-0e87-4e63-a025-d60959d2d411)

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/c9860e2f-d921-409b-9db5-0843b5c43740)

- Hash is Created

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/10d5e320-ff59-4aa0-9c71-4bd907617701)

## (c) Saved File

- **File** 
- **Add Evidence Item**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/16399b92-4a27-473f-af41-4ebbe67ce7b9)

- Click : **Image File**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/e941ef32-8cb5-4868-a6e5-fa267f2b9611)

- Browse the file that was earlier created to save the Encrypted File
- Click : **FINISH**

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/3c13d589-a3e7-4f19-b2b6-b62dc579dcb4)

- It'll ask you **Password**, as it's an Encrypted File

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/7f9a7225-4ed0-4ccc-a0fc-20ebd8599b99)

- Now we can see that the Preserved / Secured File (From USB-001.001----->Screenshots) appears in the Evidence Tree

![image](https://github.com/NANDITHA90/CYBER-FORENSICS-Labs/assets/85455463/2aa7cc6d-e4bf-4191-9e45-39d0cfc01c5d)















































