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


  
<h2 id="-SharePoint">-SharePoint</h2>
<h2 id="-SQL">-SQL</h2>
<h2 id="-NWserver">-NWserver</h2>
<h2 id="-Isilon">-Isilon</h2>
<h2 id="-Spaces( currently not updated )">-Spaces( currently not updated )</h2>
<h2 id="-Panorama">-Panorama</h2>
<h2 id="-Blanknode">-Blanknode</h2>
<h2 id="-SOFS( currently not updated )">-SOFS( currently not updated )</h2>
