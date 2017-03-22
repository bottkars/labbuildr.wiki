## about

install-unity-falcon.ps1 deploys a DELL|EMC Unity VSA on VMware Workstation.  
it is a fully automated process.  
other than pre-falcon release, some tweaks have to be made.

* unity Needs to run pvscsi devices
* only System disks are allowed at System boot time
* uuid has changed from a SP uuid to a System UUID ( randomly changed with every deployment )

this requires the deployment process to invoke at least one shutdown - reconfig and a incetion of the licfile in a "watched tray" ( only if you want to autoconfigure luns, iscsi and fileservices )

## Import   
to start a unity deployment, we have to initially Import the ova. simply run    

```Powershell
.\install-unity-falcon.ps1 -ovf C:\Downloads\UnityVSA-4.1.0.9058043.ova  
```

where you have to replace the ovf with your downloaded Version

## Deploy

there are multiple Option to deploy a unity.
a full flavored unity including join to an Active Directory can be done with:

````Powershell
.\install-unity-falcon.ps1 -Masterpath C:\Users\KarstenBottlabbuildr\Master.labbuildr -Mastername UnityVSA-4.1.1* -configure -Defaults -lic_dir C:\labbuildr2017\ -Protocols cifs,
iscsi,nfs -Disks 6 -iscsi_hosts all
````

# used switches
* **lic_dir**  drop-in Directory fo the licence we have to download once we get the System uuid upon first reboot
* **Masterpath Directory where the master was deployed from the ova  
* **Mastername Name of the Mater to be picked
* **configure do a base configuration
* **Protocols if lic_dir is present, luns for iscsi, nfs and cifs Servers are deployed

the workflow starts with the deployment and first boot of the unity System.
the first boot may take up to 10 Minutes

![image](https://cloud.githubusercontent.com/assets/8255007/24214548/24c009b6-0f36-11e7-9fa0-9956beee042f.png)


once the first deployment Phase reached System ready, the System uuid is presented and the System reboots. you may now copy the UUID and paste it in https://www.emc.com/auth/elmeval.htm 


