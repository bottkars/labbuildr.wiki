## install-ubuntu.ps1 will install a Default ubuntu minimal System   
currently, ubuntu 14_1,15_4 and 16_4 can be deployed.  
Masters are automatically downloaded from Azure labbuildr repo
A cinnamon Desktop can be installed.

```Powershell
```

```Powershell
SYNTAX
    C:\labbuildr2016\install-ubuntu.ps1 -Defaults [-Disks <Int32>] [-ubuntu_ver <String>] [-Desktop <String>] [-Nodes
    <Int32>] [-Startnode <Int32>] [-Defaultsfile <Object>] [-forcedownload] [-ip_startrange <Int32>] [-WhatIf] [-Confirm]
    [<CommonParameters>]

    C:\labbuildr2016\install-ubuntu.ps1 [-Disks <Int32>] [-ubuntu_ver <String>] [-Desktop <String>] [-Sourcedir <Object>]
    [-Nodes <Int32>] [-Startnode <Int32>] [-subnet <IPAddress>] [-BuildDomain <String>] [-vmnet <Object>] [-forcedownload]
    [-ip_startrange <Int32>] [-WhatIf] [-Confirm] [<CommonParameters>]
```