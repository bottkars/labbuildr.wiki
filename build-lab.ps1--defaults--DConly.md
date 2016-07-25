## Building a default domaincontroller
a domaincontroller is required for a windows based labs an labs requiring services like ad, dns etc ( dns may also be provided from OpwenWRT )

to install a DC, simply enter

```Powershell
.\build-lab.ps1 -defaults -DConly
```
if the default master is not found, labbuildr will ask you for download permission to download from the labbuildr repository on azure.  
the download may take some minutes depending on your network speed
![image](https://cloud.githubusercontent.com/assets/8255007/17090970/33a93d3e-5236-11e6-9215-16f85404569f.png)  
once the download has finished, labbuildr will extract the master. please be patient during extraction, as it may take a while.  
the extracted size of a Server2012R2 base image is approximately 10GB in size.   
![image](https://cloud.githubusercontent.com/assets/8255007/17091348/de00a79c-5239-11e6-92fb-37f33850ca56.png)  
after extraction, labbuildr will create a basenapshot of you master, create a linked clone and start the installtion.  
![image](https://cloud.githubusercontent.com/assets/8255007/17091368/0caf97ce-523a-11e6-9243-faf591287f60.png)  
labbuildr will run several phases:  
* finish sysprep and configure
* install ad required roles and features  
* create ad with required rorles and features   
you may want to follow the processes inside the vm, but make sure _not_ to click into the powershell windows inside the vm. this may pause the running process. 

![image](https://cloud.githubusercontent.com/assets/8255007/17091388/2fbe3446-523a-11e6-9e7a-2198ff65e50c.png)



