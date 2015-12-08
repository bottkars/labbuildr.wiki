##### tis has to be updated to vmware procedure !   
Mount your Scripts folder into your Virtual Machine (pic to follow )
Navigate to the sysprep Folder in Scripts. right click on prepare.ps1 to run with powershell
This will create a Sysprepped Image with Default "en-Us" locale Settings.   

![hv_sysprep](https://github.com/bottkars/training/blob/master/blob/hv_sysprep.png)   
if you want to have other Keyboard/locale Settings ( e.g. German ) start the  script from commandline:     
![hv_sysprepde](https://github.com/bottkars/training/blob/master/blob/hv_sysprepde.png)    
Wait for sysprep to be finished:
![hv_syspreprun](https://github.com/bottkars/training/blob/master/blob/hv_syspreprun.png)   

###copying the master

Once your machine has finished sysprep and is powered og, copy the vhdx file over to your labbuildr_hyperv
![hv_masterlocation](https://github.com/bottkars/training/blob/master/blob/hv_masterlocation.png) 
the naming convention is [labbuildr-hyperv]_\master\master.vhdx_ , wher _master_ is the Name of the supported masters in labbuild-hyper-v ````Powershell get-help .\build-hvlab -Parameter master ````
   
![hv_master](https://github.com/bottkars/training/blob/master/blob/hv_master.png)  
