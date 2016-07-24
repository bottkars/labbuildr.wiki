This Student Guide is used to run labbuildr classes.  
Manadatory in each class is the preparation of Student Laptops/pc´s
For Windows 10 users, please make sure no not use edge browser for copy paste operations 

## 0.1 Install required Software
VMware Workstation 12 is recommended for the class. get you eval copy here [VMware 12 eval](https://download3.vmware.com/software/wkst/file/VMware-workstation-full-12.1.1-3770994.exe) 
EMCer can get their Licence Key here: [EMC VMware eval Keys](https://community.emc.com/docs/DOC-36202) ( login required )  
labbuildr uses powershell for all automation tasks. A minimum Version of 3.0 is required.    
to check the powershell version, use [win+R] to open a run prompt, and enter "powershell.exe"
![image](https://cloud.githubusercontent.com/assets/8255007/17082305/27b8e622-5179-11e6-9800-f7ee6c4d6ada.png)
a new powershell window opens.
## 0.1.1
at the prompt, enter
```Powershell
($PSVersionTable).PSVersion -ge "3.0"
```
if the answer is "true", skip to 0.1.3, 
![image](https://cloud.githubusercontent.com/assets/8255007/17082310/aa99e2c6-5179-11e6-8347-0ce2982b4fea.png)
## 0.1.2 .Net Framework 
Prereq for Powershell 3.0/4.0 is Net Framework 4.5
````Powershell
(Get-ItemProperty -Path 'HKLM:\Software\Microsoft\NET Framework Setup\NDP\v4\Full' -ErrorAction SilentlyContinue).Version -ge '4.5*'
```
## 0.1.3 Powershell
## 0.1.4 Execution Policy