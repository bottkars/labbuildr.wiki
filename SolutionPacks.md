#about SolutionPacks#
SOlution Packs are Standalone Builds of VM´s that may run with Labbuildr Labs, but do not require them.
They can leverage the DCnode and DNS infrastructure, but also can use your own Settings.
By using the -Defaults Switch, Solution Packs will Point to the (LAB) Infrastructure described in Defaults.xml
see [Get-Labdefaults](https://github.com/bottkars/LABbuildr/wiki/LABtools#get-labdefaults)  

Here is a list of available Solution Packs:

install-ave

install-ave.ps1

install-centos4scaleio.ps1

install-cloudarray.ps1

install-coprhd.ps1

install-ddve.ps1

install-ecs.ps1

install-esxi.ps1

install-hadoop.ps1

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

install-rdostack.ps1

install-scaleio.ps1

install-scaleiosvm.ps1

install-vipr.ps1

install-vnx.ps1

