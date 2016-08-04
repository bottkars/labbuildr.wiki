#about SolutionPacks#
Solution Packs are standalone builds of VM´s that may run with Labbuildr labs, but do not require them.
They can leverage the DCnode and DNS infrastructure, but also can use your own Settings.
By using the -Defaults Switch, Solution Packs will Point to the (LAB) infrastructure described in Defaults.xml
see [Get-Labdefaults](https://github.com/bottkars/LABbuildr/wiki/LABtools#get-labdefaults)  
### the solution packs guide will be single pages from labbuildr 6. see install-xxx   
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
[install-isi8.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-isi8)  
[install-mesos.ps1](https://github.com/bottkars/labbuildr/wiki/install-mesos.ps1-%5Bwith-rexray%5D)
[install-openstack.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-openstack)  
[install-scaleiosvm.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-scaleiosvm)  
[install-unity.ps1](https://github.com/bottkars/labbuildr/wiki/install-unity.ps1)  
[install-vipr.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-vipr)  
[install-vnx.ps1](https://github.com/bottkars/labbuildr/wiki/SolutionPacks#install-vnx)  

<h2 id="install-ave">install-ave</h2>
<h2 id="install-centos4scaleio">install-centos4scaleio</h2>
<h2 id="install-cloudarray">install-cloudarray</h2>
<h2 id="install-coprhd">install-coprhd</h2>
### about
install-coprhd is an automated installation of EMC´s [Open Source CoprHD](http://coprhd.github.io/) controller    
###requirements  
requires the OpenSuse 13.2 Master from [Master](https://github.com/bottkars/labbuildr/wiki/Master)   
requires internet connection ( recommend openwrt as gateway from [Master](https://github.com/bottkars/labbuildr/wiki/Master)  )   
### defaults
coprhd uses the ip of xxx.xxx.xxx.245
### installation
optionally align your defaults dettings with [labtools]() 
( if not applying defaults, labbuildr standards will be used )
then run
```Powershell
.\install-coprhd.ps1 -Defaults
```  
The installer will create a linked clone of the suse master. After vmtoolsd is reached, network will be configured automatically.   the  repository cache will be configured to the sourcedir to reduce downloads  
![coprhd_inst_pre](https://github.com/bottkars/training/blob/master/blob/coprhd_inst_pre.png).


After cloning into the CoprHD repository, install-coprhd will call the required Installation and build steps as outlined below,   

![coprhd_repos](https://github.com/bottkars/training/blob/master/blob/coprhd_repos.png).




you can also monitor the Installation steps by going into the console/ ssh into .245 and do a 
```bash
tail -f /tmp/installxxx.log
```
![tail_pre](https://github.com/bottkars/training/blob/master/blob/tail_pre.png). 
the main compilation starts now for the build of the storageos rpm. depending on your internet connection, it may take a wile and may not work from corporate vpn´s (we are accessing blobs on amazon / azure )  
a detailed log is written to _/tmp/build_coprhd.sh.log_  
if everything runs fine, the final rpm located in _/root/coprhd-controller/build/RPMS/x86_64/_ will be installed automatically.  
You have to reboot the Host now  
Browse to https://xxx.xxx.xxx.245 ( give storageos 5 Minutes to warm up )
login with _root:ChangeMe_ 
![coprhd_login](https://github.com/bottkars/training/blob/master/blob/coprhd_login.png).  
the next step is changing he password
![coprhd_passwd](https://github.com/bottkars/training/blob/master/blob/coprhd_passwd.png).  
for dns and ntp, use the dcnodes settings
![coprhd_dns](https://github.com/bottkars/training/blob/master/blob/coprhd_dns.png).  
Click finish and you are done !
![coprhd_dash](https://github.com/bottkars/training/blob/master/blob/coprhd_dash.png).  
<h2 id="install-ddve">install-ddve</h2>
In order to install DDVE, you first need to signup for the preview on here: [DDVE Trial](http://www.emc.com/products-solutions/trial-software-download/data-domain-virtual-edition.htm):

![ddve_sign](https://github.com/bottkars/training/blob/master/blob/ddve_sign.png). 

no additional master is required. the install-ddve will convert the ddve into a vmware-workstation format. 
just copy / extract the zip file to your sources directory ( default c:\sources )
to start the installation, just run 

```Powershell
.\install-ddve.ps1 -Defaults  
``` 
![ddve_import](https://github.com/bottkars/training/blob/master/blob/ddve_import.png). 
the vm converter will convert the ddve to our desired ddve master.

then a new vm is provisioned.
after the vm is up and running, configure the vm according to the config sheet:  
![ddve_finish](https://github.com/bottkars/training/blob/master/blob/ddve_finish.png)
  

<h2 id="install-ecs">install-ecs</h2>
Install-ecs.ps1 installs an EMC Elastic Cloud Storage 2.1 / 2.2 Community Edition single node onto your VMware Workstation.
besides standard installing the "standard" form emccode, i added some net fetures to be used with my installer:  
* Customizable Memory
* Customizable Disk Size
* Offline store of ECS Docker Container ( great if you want o deploy on slow networks )
* Offline store of the Centos7 repository on Sources ( shared amongst all CentOS Scenarios )
###requirements
* Memory:   
* ECS 2.2 Single node requires 16GB, but we can downsize to 12GB.  
* ECS 2.1 Single node is a heavy Hit on Memory and requires 30GB, but we can downsize to 20GB.So make sure your System meets these requirements  
* OS: Centos7 is required, so please download my Centos7 Master from [master](https://github.com/bottkars/labbuildr/wiki/Master)
* Networking: You will need an Internet Connection, so make sure a gateway is in place ( nwserver or openwrt/ipcop or whatever you wish )

###Install Options 

install-ecs supports labbuuildr Defaults file with -Defaults  

-fullclone creates a full clone instead of a linked, if you want to transfer the vm to another System

-update runs a package update of installed packages for CentOS during install  

To start the install , simply type   
```Powershell
.\install-ecs.ps1  -Defaults -FullClone -Update
``` 
After Cloning the Base VM, the preparation phase starts to customize the CentOS Master for ECS. This might take a while, and the progress is logged in the VM in /tmp/1_prepare.log

The Powershell window opts out each command, and asks you for retry on failures.
![ecs_preinstall](https://github.com/bottkars/training/blob/master/blob/ecs_preinstall.png)

You might open putty and monitor the Progress:

![ecs_pre_log](https://github.com/bottkars/training/blob/master/blob/ecs_pre_log.png).

Once the preinstallation has finished, the installer continues with the ECS step 1 install, then downloads and configures the Docker container.
This step can be monitored as well in /tmp/ecsinst_step1.log 
![ecs_prepare_docker](https://github.com/bottkars/training/blob/master/blob/ecs_prepare_docker.png)

The installation may take a few moments and then brings up a Docker container.
The first boot of the ECS Container may take up to 5 Minutes, and the installer pauses for you to upload the license file of the ECS Appliance
![ecs_warning_step2](https://github.com/bottkars/training/blob/master/blob/ecs_warning_step2.png)

To upload the license, login to the ECS Appliance as written in the above output using **root:ChangeMe**
![ecs_login](https://github.com/bottkars/training/blob/master/blob/ecs_login.png)

Go to Settings -->Licensing to uplod the license file from the source directory
![ecs_license](https://github.com/bottkars/training/blob/master/blob/ecs_license.png)

Your ECS should now be fully licensed

![ecs_licensed](https://github.com/bottkars/training/blob/master/blob/ecs_licensed.png)

You may now continue with Step 2 ( or hit Ctrl-C to configure ECS from the user interface )

A default configuration set aligned with labbuildr naming will create a VDC and storage resources.
The process might take up to **45 Minutes**, so stay calm and relax

![ecs_step2](https://github.com/bottkars/training/blob/master/blob/ecs_step2.png)
This step can be monitored as well in /tmp/_method_.log  
you can monitor object creation with
```Bash
tail -f /var/log/vipr/emcvipr-object/ssm.log
```  


<h2 id="install-esxi">install-esxi</h2>
<h2 id="install-hadoop">install-hadoop</h2>

<h2 id="install-isi.ps1">install-isi</h2>
### about
install-isi automates the download and install of EMC Isilon ONEFS Simulator Clusters
### syntax 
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

Upon Finish, a configuration worksheet  for the Isilon Cluster creationn is displayed

![isi_tab](https://github.com/bottkars/training/blob/master/blob/isi_tab.png)   
go to all nodes an type yes to format the drives: 
![isi_fmt](https://github.com/bottkars/training/blob/master/blob/isi_fmt.png)

go to the first node and follow the wizard to change passwords
make sure not to enable support iq !
![isi_pass](https://github.com/bottkars/training/blob/master/blob/isi_pass.png)
next, follow the wizard and enter the information from the worksheet into the wizard
once finished, review and confirm:
![isi_config](https://github.com/bottkars/training/blob/master/blob/isi_config.png)

Then join the remaining nodes to the cluster.** always wait for a join to be finished before joining he next node !**
![isi_join](https://github.com/bottkars/training/blob/master/blob/isi_join.png)
to verify smartconnect and nodes, login on node1 and do a 
```Bash
ping -c 1 onefs
``` 
3 times.
Each time another node should respond !
![isi_ping](https://github.com/bottkars/training/blob/master/blob/isi_ping.png)   
   
 <h2 id="install-isi8.ps1">install-isi8</h2>
### about
install-isi8 is used to deploy VM´s for OneFS 8.0. Since the layout of VM´s differs slightly from the 7.x ( no more vvram required, new journal drive ) i decided to make a new installer for ISI8
A video including Download can be found here:
[Isilon Simulator Download](https://youtu.be/YkVeem9ecP4)
### syntax 
```Powershell
NAME
    .install-isi8.ps1

SYNOPSIS
    .\install-isi8.ps1 -defaults


SYNTAX
   .\install-isi.ps1 -Defaults [-Nodes <Int32>] [-Startnode <Int32>] [-Disks <Int32>] [-Disksize <String>]
    [-MasterPath <Object>] [<CommonParameters>]

    .\install-isi8.ps1 [-Nodes <Int32>] [-Startnode <Int32>] [-Disks <Int32>] [-Disksize <String>] [-Subnet
    <Object>] [-BuildDomain <String>] [-MasterPath <Object>] [-vmnet <Object>] [-Sourcedir <Object>] [<CommonParameters>]
```  
###example###
run install-isi8.ps1 -defaults -nodes 3  

<h2 id="install-openstack">install-openstack</h2>  
installs a single to 5-Node OpenStack System onto your VMware Workstation.

###requirements
* Memory:  4GB Per Node   
* OS: Centos7 is required, so please download my Centos7 Master from [master](https://github.com/bottkars/labbuildr/wiki/Master)
* Networking: You will need an Internet Connection, so make sure a gateway is in place ( openwrt/ipcop or whatever you wish )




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
### about
install-vnx installs a _vnx simulator_, available from emc support site.
it optionally configures networking.  
it optionally configures a vdm and joins it to the domain
it utilizes labbuildrs defaults.xml for ease of use
### requirements
make sure to download the latest version of vnx simulator( e.g. [8.1.0.15](https://download.emc.com/downloads/DL49032_VNX_File_Simulator_(OE_8.1.0.15)_Single/Dual_Data_Mover_(OVA_package).ova) 
### installation
install-vnx looks for a master in your $vmxdir, named VNX-Simulator*.
if not found, it looks in your Sources Dir for any OVA in "VNX-Simulator"
The latest version will then be imported as a Master into your $vmxdir
run
```Powershell
.\install-vnx.ps1 -Defaults -configurevdm
``` 
if no master is found, the OVA Import is started
![import_vnx](https://github.com/bottkars/training/blob/master/blob/import_vnx.png)
once the master is built and set to template mode, the new vnx vm gets deployed.
upon system boot, the installer waits for all required daemons to start up.
![vnx_daemons](https://github.com/bottkars/training/blob/master/blob/vnx_daemons.png)
if the -configue / -configurevdm switch is passed, the network for eth0 and eth1 is configured according labbuildr defaults
![vnx_configure](https://github.com/bottkars/training/blob/master/blob/vnx_configure.png)
if the -configurevdm switch is passed, a VDM is created and joined to the labbuildr domain _builddomain_
![vnx_configurevdm](https://github.com/bottkars/training/blob/master/blob/vnx_configurevdm.png)
the Domain Joined VDM can be viewed from Active Directory Users and Computers MMC:
![vnx_ad](https://github.com/bottkars/training/blob/master/blob/vnx_ad.png)