## install-unity
install-unity is the import / installation tool for emc unity vsa

you must download you version of unity vsa from http://www.emc.com/products-solutions/trial-software-download/unity-vsa.htm  
a login / registration is required for download, that is why an automatic download is not provided.  
once the download has finished, simply enter
```Powershell
.\install-unity.ps1 -ovf D:\EMC_VAs\UnityVSA-4.0.0.7329527.ova
```
where -ovf specifies the path to your downloaded OVA file

labbuildr then uses vmxtoolkit to convert the OVA image to a vmware workstation format. you can ignore the warnings

![image](https://cloud.githubusercontent.com/assets/8255007/17103322/17b92e8e-527e-11e6-9e26-560b8059eff5.png)

once finished, the command to continue is displayed

for easy install, just use
```Powershell
.\install-unity.ps1 -Defaults
```
a new linked clone is created, drives are added ( a default of 2 drives, may be customized )

![image](https://cloud.githubusercontent.com/assets/8255007/17103417/7b6a2816-527e-11e6-9da7-69a5d8960707.png)

allow for the vm to boot, than start with the displayed confif commands on the vm console.
from the console, login with service/service and run    
```bash
svc_initial_config -4 "192.168.2.85 255.255.255.0 192.168.2.4"
```
where adding your specific IP requirements

the command may fail, if the system is not fully initialized. Just wait some more minites and repeat  
![image](https://cloud.githubusercontent.com/assets/8255007/17103703/eeeabe76-527f-11e6-8c06-04ef201aee98.png)  
once the configuration was sucessfull, you can proceed with your browser to configure unity 
![image](https://cloud.githubusercontent.com/assets/8255007/17103809/68ef5d30-5280-11e6-8aa1-65a9c2a71bdb.png)
  

login to https://unity_ip:443 with admin/Password123#

![image](https://cloud.githubusercontent.com/assets/8255007/17103898/d51ac1fc-5280-11e6-97f7-c340c3524e2e.png)



