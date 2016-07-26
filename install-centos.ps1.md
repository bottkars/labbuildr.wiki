install-centos is used to install a new, blank centos system.  
it is a general purpose machine to be used for sdc / networker storage node / iscsi or other things.  
options to pre-install a praphical ui like cinnamon desktop are available.  
the sources directory is available via _/mnt/hgfs_   
start the installer with  
```Powershell
.\install-centos.ps1 -Defaults -centos_ver 7
```
this will launch the centos install. if no master is available for $MasterPath, labbuildr will ask for download ( remember, -confirm:$false will do without asking )  
![image](https://cloud.githubusercontent.com/assets/8255007/17127022/a2d2bf10-5302-11e6-989e-4b614c80aeb7.png)
once the master is extracted an prepared, the vm will be prepared and boot for customization

![image](https://cloud.githubusercontent.com/assets/8255007/17127086/31cb1582-5303-11e6-8c23-737692475245.png)  
during the node configuration, all bash commands with return state are beeing displayed  
![image](https://cloud.githubusercontent.com/assets/8255007/17127109/689bce6c-5303-11e6-90ee-b4d1de22b77e.png)  

to view the passwords of the vm in the annotation, just enter:  
```Powershell
Get-VMX .\Centos1\ | Get-VMXAnnotation
```
![image](https://cloud.githubusercontent.com/assets/8255007/17129181/e9da5e18-5311-11e6-9d41-468719266a10.png)

passwordless authentication is supported vi ssh rsa keys. see https://community.emc.com/blogs/bottk/2016/01/31/labbuildrthe-hidden-secrets-connect-linux-vm-with-putty-and-private-key


## options
```Powershell
SYNTAX
    C:\labbuildr2016\install-centos.ps1 -Defaults [-Disks <Int32>] [-centos_ver <String>] [-Desktop <String>] [-Nodes <Int32>] [-Startnode
    <Int32>] [-Defaultsfile <Object>] [-forcedownload] [-ip_startrange <Int32>] [-WhatIf] [-Confirm] [<CommonParameters>]

    C:\labbuildr2016\install-centos.ps1 [-Disks <Int32>] [-centos_ver <String>] [-Desktop <String>] [-Sourcedir <Object>] [-Nodes <Int32>]
    [-Startnode <Int32>] [-subnet <IPAddress>] [-BuildDomain <String>] [-vmnet <Object>] [-forcedownload] [-ip_startrange <Int32>] [-WhatIf]
    [-Confirm] [<CommonParameters>]
```