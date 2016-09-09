##install-clpoudarray.ps1

cloudarray installation also follows labbuildr´s two step process:
* import ova as template
* deploy from template
 
## import
to get your copy and license for cloudarray, contact https://cloudarray.com
to import cloudarray ova, use 
```Powershell
.\install-cloudarray.ps1 -ovf C:\Users\bottk\Downloads\CloudArray_ESXi5_7.0.6.0.8713\CloudArray_ESXi5_7.0.
6.0.8713.ovf
```

the import will present you the default CloudArray installation Option once finished
![image](https://cloud.githubusercontent.com/assets/8255007/18385999/35c640bc-7694-11e6-8148-1cb4d463af57.png)   

##installation
to install cloudarray using 3 Cache Volumes, use

```Powershell
.\install-cloudarray.ps1 -Defaults -MasterPath [you masterpath]\CloudArray_ESXi5_7.0.6.0.8713\ -Cachevols 3 -Cachevolsize 146GB
```
this will create a new cloudarray instance with 3 Cachevolumes  
![image](https://cloud.githubusercontent.com/assets/8255007/18386070/b0ba18d4-7694-11e6-9b0b-35286627fbe4.png)  


proceed to the vm console
![image](https://cloud.githubusercontent.com/assets/8255007/18386144/35b44212-7695-11e6-8de9-6052aff852fe.png)  


login with admin password   
![image](https://cloud.githubusercontent.com/assets/8255007/18386185/890802e6-7695-11e6-92f4-8d7e4177f479.png)  

you will be promptet to change your password  
![image](https://cloud.githubusercontent.com/assets/8255007/18386236/d9a3aa20-7695-11e6-9951-0c51907a6e7d.png)  

proceed with network configuration 

![image](https://cloud.githubusercontent.com/assets/8255007/18386289/4a25c440-7696-11e6-8a91-101b553d782c.png)  

fill in your dns and gateway config 

![image](https://cloud.githubusercontent.com/assets/8255007/18386327/a0cd93b8-7696-11e6-8723-0a37c88bd3fd.png)  

and enter defaults for your primary nic  

![image](https://cloud.githubusercontent.com/assets/8255007/18386346/c91d920a-7696-11e6-87fd-1904335cc1d0.png)


save twice and continue configuration using the web ui.

for provider setting examples ( ecs ) see 

https://community.emc.com/blogs/bottk/2016/01/24/using-the-emc-elastic-cloud-storage-with-emc-software-and-appliances-part1-cloudarray



