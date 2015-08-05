#about SolutionPacks#
Solution Packs are Standalone Builds of VM´s that may run with Labbuildr Labs, but do not require them.
They can leverage the DCnode and DNS infrastructure, but also can use your own Settings.
By using the -Defaults Switch, Solution Packs will Point to the (LAB) Infrastructure described in Defaults.xml
see [Get-Labdefaults](https://github.com/bottkars/LABbuildr/wiki/LABtools#get-labdefaults)  

Here is a list of available Solution Packs:

[install-ave.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-ave)  
[install-centos4scaleio.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-centos4scaleio)  
[install-cloudarray.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-cloudarray)  
[install-coprhd.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-coprhd)  
[install-ddve.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-ddve)  
[install-ecs.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-ecs)  
[install-esxi.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-esxi)  
[install-hadoop.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-hadoop)  
[install-isi.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-isi)  
[install-rdostack.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-rdostack)  
[install-scaleiosvm.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-scaleiosvm)  
[install-vipr.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-vipr)  
[install-vnx.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-vnx)  

<h2 id="install-ave">install-ave</h2>
<h2 id="install-centos4scaleio">install-centos4scaleio</h2>
<h2 id="install-cloudarray">install-cloudarray</h2>
<h2 id="install-coprhd">install-coprhd</h2>
<h2 id="install-ddve">install-ddve</h2>
<h2 id="install-ecs">install-ecs</h2>
<h2 id="install-esxi">install-esxi</h2>
<h2 id="install-hadoop">install-hadoop</h2>

<h2 id="install-isi.ps1">install-isi</h2>
Downloads and Installs EMC Isilon ONEFS Simulator 
```Powershell
NAME
    F:\labbuildr_beta\install-isi.ps1

SYNOPSIS
    .\install-isi.ps1 -defaults


SYNTAX
   .\install-isi.ps1 -Defaults [-Nodes <Int32>] [-Startnode <Int32>] [-Disks <Int32>] [-Disksize <String>]
    [-MasterPath <Object>] [<CommonParameters>]

    .\install-isi.ps1 [-Nodes <Int32>] [-Startnode <Int32>] [-Disks <Int32>] [-Disksize <String>] [-Subnet
    <Object>] [-BuildDomain <String>] [-MasterPath <Object>] [-vmnet <Object>] [-Sourcedir <Object>] [<CommonParameters>]
```  
###example###
run install-isi.ps1 -defaults -nodes 3

here is a Verbose Output of the above Run:

![](https://github.com/bottkars/training/blob/master/blob/install_isi1.png)

How dos it work:
if no Masterpath is Specified, Install-isi looks for any Isilon Master in your Labbuildr Home.
If no Master is Found, it will look for a zip Package or a extracted OneFS Simulator in your Source Directory.
If not found, it will get the latest download from http://www.emc.com/getisilon

After extraction, boot, nvram and config files are copied. The config file is altered and tweaked to allow for Custom Drive Configs.
After Tweaking, a Base Template Snap will be created.
Now all Nodes are Created as Linked Clones and Disks will be added to each node.

Upon Finish, a Config Sheet for ISI Cluster Creation is displayed, incorporation default config

<h2 id="install-rdostack">install-rdostack</h2>
<h2 id="install-scaleiosvm">install-scaleiosvm</h2>
Install-Scaleiosvm.ps1 Downloads, Imports and configures a ScaleIO "Grid" based on the ScaleIO SVM.
It is a 2-Step Process.
###Step1###
to download and import the ScaleIO SVM as a Vmware Woktstation 1x compatible Machine, simply run 
```Powershell
install-scaleiosvm.ps1
```
This will try to Download/import ScaleIO for VMware Free and Frictionless  to a Source Directory and import it.
If no -Sourcedir is given, the script will try to get the Sourcedir from the labbuildr defaults.xml.
![SVM Download](https://github.com/bottkars/training/blob/master/blob/import_siosvm.png)
After Download has finished, the script will import/convert the OVA using the OVAtool int a VMware Workstation format, as a Master template into your VMXdir ( labbuildr directory )
![SVM Import](https://github.com/bottkars/training/blob/master/blob/Import2_svm.png)
If, for any reason, you want to check for new Vesrions of ScaleIO, you may want to try 
```Powershell
.\install-scaleiosvm.ps1 -forcedownload
``` 
The Downloader will ask you on any Package to re-download ( Hint: only load the Windows one first to see what Version is in :-) )
![force_download](https://github.com/bottkars/training/blob/master/blob/SIO_Forcedownload.png)

once finished, you have to run the script again:
###Step2###
simply run
```Powershell
.\install-scaleiosvm.ps1 -Defaults -configure
``` 

- Specify -defaults to use labbuildr default Parameters for IP Configs
- Specify -Configure to have the MDM Configured automatically
A ScaleIO Environment with 3 Hosts is then build an configured.
![install_sio](https://github.com/bottkars/training/blob/master/blob/Install_siosvm.png)

Optionally, you can secify -singlemdm if your host has less than 12GB Memory
Optionally, you can Specify a Number of drives per VM with -disks
Under rare occasions, some of the MDM Commands might fail.
The Install method i am using has a Retry Feature for each Bash Command i am sending. If a Command fails, the user can  retry yes/no or abort. 
All Commands during install and Configure are logged on the nodes under /tmp/install_sio.log and /tmp/configure_sio.log   
install_sio.log:
![SIO_INSTALL_LOG](https://github.com/bottkars/training/blob/master/blob/SIO_install.log.png)
configure_so.log:
![SIO_LOG](https://github.com/bottkars/training/blob/master/blob/SIO_Configure_log.png) 

After Successfull configuration, you may want to point your ScaleIO Gui to 192.168.2.191 ( ip address may vary based on your config )
![ScaleIO_UI](https://github.com/bottkars/training/blob/master/blob/ScaleIO_UI.png)
<h2 id="install-vipr">install-vipr</h2>
<h2 id="install-vnx">install-vnx</h2>