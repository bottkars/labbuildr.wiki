Welcome to the labbuildr wiki!

Find all important Information about labbuildr on the next Pages.
## about labbuildr
labbuildr is a powershell based automation tool for building demolabs on VMware Workstation. in order to automate creation of vm´s, i have written a powershelltoolkit for vmware workstation, the [vmxtoolkit](https://github.com/bottkars/labbuildr/wiki#vmxtoolkit)  
A demolab is a abstracted virtual datacenter that is made upon netowrk/domain name, ip address ( class-c  ) segement, dns/ad, vitual VMware Network
the Description for a lab environment is stored in an [Lab-Defaults](https://github.com/bottkars/labbuildr/wiki/labtools#get-labdefaults) file that is used to identify base lab parameters. 
####Master Images 
Master Images are PreBuild, sysprepped Images running Windows Eval Builds or Open Linux Distros.
In case of Windows Master Images, they will expire after 180Days, but need an Internet Connection one Time.
Internet can be served with two methods:
- Gateway Switch installs a defaultgateway on nwserver (.11)  
- setting an own gateway with set-labdefaultgateway [GatewayIP] and set-labgateway -enabled:$false   
####Internet Access via NAT Gateway    
An own Gateway ca be provided via an [Labbuildr OpenWRT](https://my.syncplicity.com/share/brnanwsqe0n6wg3/OpenWRT) Image or any other router / nat gateway.
The [Labbuildr OpenWRT](https://my.syncplicity.com/share/brnanwsqe0n6wg3/OpenWRT) Image simply hast to be extracted. it is pre-configured for brideget ip 192.168.2.4 on vmnet2 and routes / nats to vmnet8 device
####Scenarios 
Lab´s in labbuildr are called [Scenarios](https://github.com/bottkars/labbuildr/wiki/Scenarios), and may use multiple VM´s to funfction.  
the base of each lab in labbuildr is the Domain Controller, referred as DCnode. It also serves DNS amd NTP to all other machines
Virtual Machines in a Scenario are linked Clones of [Master](https://github.com/bottkars/labbuildr/wiki/Master)  Virtual Machines, typically a late Version of Windows Server 2012R2
####Solution Packs
[Solution Packs](https://github.com/bottkars/labbuildr/wiki/SolutionPacks) are Standalone Installers for many different kinds of (EMC) Appliances.The can Leverage the default Labbuildr infrastructure, but can also be "Standalone" installed 

####vmxtoolkit
labbuildr uses and requires the [vmxtoolkit](https://github.com/bottkars/vmxtoolkit/wiki), which is a Powershell extension to VMware Workstation, and free of charge.
It is part of the Download and the automated Update Process
  
<h2 id="Hardware Requirements">Hardware requirements</h2>
* **Drive techonology**
labbuildr uses VMware "linked clones" to build VM´s of a Master.
Thus, a SSD is highly recommended.
* **Free Space**
Depends on Scenraios to be Deployed. Minimum Recommendation is 40GB free space.
I use a Dedicated 1TB SSD´s Hosting Multiple Instances of labbuildr
* **Memory**
The amount of Memory fairly Depends on how Many VM´s you will run. You may Start with a 8GB Machine, but 16GB on your PC is highly recommended  


<h2 id="Software Requirements">Software requirements</h2>
Make sure **Powershell is 3 or greater** and _executionpolicy is unrestricted / bypass_
```Powershell
set-executionpolixcy -executionpolicy unrestricted
```
Windows Management Framework4 with Powershell 4 ( Requires also .Net 4.5 )  
Download [WMF4](http://www.microsoft.com/en-US/download/details.aspx?id=40855)  
Download [.Net 4.5](http://www.microsoft.com/en-us/download/details.aspx?id=30653) 
 
<h2 id="Installation">Installation</h2>

1. Download labbuildr AND the vmxtoolkit from https://community.emc.com/blogs/bottk/2015/03/30/labbuildrbeta
( you may  have to unblock the files after download, Right click and select  unblock )  
![Unblock](https://github.com/bottkars/training/blob/master/blob/unblock.png)
2. Extract labbuildr to where you want ,eg x:\labbuildr4 ( avoid deep, Long Pathnames )
3. Extract vmxtoolkit to that folder, eg x:\labbuildr4\vmxtoolkit. Folder Name must be vmxtoolkit
![Install Folder Location](https://github.com/bottkars/training/blob/master/blob/Install_folder.png)

4. If Upgrading, move content from your sources.vhd for a sources folder of your choice ( eg external vhd\sources )
5. Extract a [Master](https://github.com/bottkars/labbuildr/wiki/Master) to labbuildr4, recommended [2012R2fallUpdate]( https://my.syncplicity.com/share/tera6jiehfvcrgi/2012R2FallUpdate )
6. Open a powershell
7. Change to labbuildr4 Directory
```Powershell
Set-Location -Path E:\labbuildr4\
```
8. Run _./profile.ps1_
9. Run _./build-lab -createshortcut_ , this will create a Shortcut on your Desktop for next use
10. Run _./build-lab.ps1 –update_
11. Run _./build-lab –dconly  –savedefaults –sourcedir –verbose_
12. At pause, ctrl-c.
13. Examine your defaults.xml
14. Run your desired build …