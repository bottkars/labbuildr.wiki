Labbuildr Scenarios allow to deploy a Set of  Machines for a given Scenario. Scenarios share the same Network and Domain Infrastructure and can interact with each other. The Base of every Scenario is a Domaincontroller, referred as DCnode

The following Scenarios can be deployed with labbuildr:

[-DConly](https://github.com/bottkars/labbuildr/wiki/Scenarios#-DConly)  
[-AlwaysOn](https://github.com/bottkars/labbuildr/wiki/Scenarios#-AlwaysOn)  
[-Exchange2013](https://github.com/bottkars/labbuildr/wiki/Scenarios#-Exchange2013)  
[-Exchange2016](https://github.com/bottkars/labbuildr/wiki/Scenarios#-Exchange2016)  
[-Hyper-V](https://github.com/bottkars/labbuildr/wiki/Scenarios#-Hyper-V)
[-SharePoint](https://github.com/bottkars/labbuildr/wiki/Scenarios#-SharePoint)  
[-SQL](https://github.com/bottkars/labbuildr/wiki/Scenarios#-SQL)  
[-NWserver](https://github.com/bottkars/labbuildr/wiki/Scenarios#-NWserver)  
[-Isilon](https://github.com/bottkars/labbuildr/wiki/Scenarios#-Isilon)  
[-Spaces( currently not updated )](https://github.com/bottkars/labbuildr/wiki/Scenarios#-Spaces( currently not updated ))   
[-Panorama](https://github.com/bottkars/labbuildr/wiki/Scenarios#-Panorama)  
[-Blanknode](https://github.com/bottkars/labbuildr/wiki/Scenarios#-Blanknode)
[-SOFS( currently not updated )](https://github.com/bottkars/labbuildr/wiki/Scenarios#-SOFS( currently not updated ))   
[-ViPRSRM](https://github.com/bottkars/labbuildr/wiki/Scenarios#-ViPRSRM)     

<h2 id="-DConly">-DConly</h2>
<h2 id="-AlwaysOn">-AlwaysOn</h2>
<h2 id="-Exchange2013">-Exchange2013</h2>
<h2 id="-Exchange2016">-Exchange2016</h2>
<h2 id="-Hyper-V">-Hyper-V</h2>
page currently added from scratch.
build-lab.ps1 [-HyperV] [-HyperVNodes <Int32>] [-ScaleIO] [-ScaleIOVer <String>] [-singlemdm] [-SCVMM]
[-ConfigureVMM] [-SQLVER <Object>] [-Master <Object>] [-Masterpath <Object>] [-Disks <Int32>] [-VMnet <Object>]
[-savedefaults] [-defaults] [-Cluster] [-Size <Object>] [-BuildDomain <String>] [-NMM] [-nmm_ver <Object>] [-NW] [-nw_ver<Object>] [-NoDomainCheck] [-MySubnet <Object>] [-AddressFamily <Object>] [-IPV6Prefix <Object>] [-IPv6PrefixLength<Object>] [-Sourcedir <String>] [-ConsoleLog] [-WhatIf] [-Confirm] [<CommonParameters>]

steps:
run build-lab.ps1 -HyperV [Options]  
-Cluster  Installs a Clustered hyper-V ( Without shared Storage )  
-ScaleIO  Installs a Cluster with 3 ScaleIO Nodes and Pre-Configured Shared Storage  
-SingleMDM   This Option is used to install ScaleIO with SingleMDM  

Optional Post Install Tasks: 
In c:\scripts there are some automation Tasks that create Various Ressources and Users. 
If you do not want to create those ressources manually, use the Scripts:  

Install a Virtual Machine in Cluster
.\new-clusteredvm.ps1 -vmname HVVM1  
Installs a clustered vm using the Standard Server2012 Image from [sources]\HyperV
Optionally, a differens Image can be specified  

Optional Networker Modules tasks
1.: from one of the nodes, run .\create-csvbckupuser.ps1  
Creates a Default User domain\HyperVBackupUser with Password123!
The user is added as Cluster Admin and as local Admin for each Node  
2.: From NWserver, run .\add-nsruser.ps1 -BackupAdmin HyperVbackupuser -Hostprefix HV  
this ads AppAdmin Privileges tos System,Administrator and HyperVBackupUser for each of the Nodes to Netorkers Privileges
3.: Add Hyper-V Cluster ( use FQDN ) to Networker:

- USE FQDN
- Test with Bronze first
- 


  
<h2 id="-SharePoint">-SharePoint</h2>
<h2 id="-SQL">-SQL</h2>
<h2 id="-NWserver">-NWserver</h2>
<h2 id="-Isilon">-Isilon</h2>
<h2 id="-Spaces( currently not updated )">-Spaces( currently not updated )</h2>
<h2 id="-Panorama">-Panorama</h2>
<h2 id="-Blanknode">-Blanknode</h2>
<h2 id="-SOFS( currently not updated )">-SOFS( currently not updated )</h2>
<h2 id="-ViPRSRM">-ViPRSRM</h2>
