This Student Guide is used to run labbuildr classes.  
Manadatory in each class is the preparation of Student Laptops/pc´s
For Windows 10 users, please make sure no not use edge browser for copy paste operations 

## 0.1 Prereq Checks
We Need to run Powershell 3.0 or greater

Prereq for Powershell 3.0/4.0 is Net Framework 4.5
````Powershell
(Get-ItemProperty -Path 'HKLM:\Software\Microsoft\NET Framework Setup\NDP\v4\Full' -ErrorAction SilentlyContinue).Version -ge '4.5*'
```
