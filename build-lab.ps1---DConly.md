## Building a default domaincontroller
a domaincontroller is required for a windows based labs an labs requiring services like ad, dns etc ( dns may also be provided from OpwenWRT )

to install a DC, simply enter

```Powershell
.\build-lab.ps1 -DConly -defaults 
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

each installation step / script is displayed with parameters. a failing script is retryable, or might be re-kicked with different parameters fro within the vm. it is also possible to update a script in failure scenario´s

![image](https://cloud.githubusercontent.com/assets/8255007/17091501/35d6e2dc-523b-11e6-962f-76c530d77fa2.png) 


the vm hosts a labbuildr powershell icon on the desktop. this will directly open the scripts directory. dcnode scripts are located in the dcnode folder

![image](https://cloud.githubusercontent.com/assets/8255007/17091624/3fd3295c-523c-11e6-8bc8-ec4de000be80.png)  

![image](https://cloud.githubusercontent.com/assets/8255007/17091643/66d6fb14-523c-11e6-8cd7-a5fccc287e16.png)






