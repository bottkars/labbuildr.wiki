Welcome to the labbuildr wiki!
![logo](https://cloud.githubusercontent.com/assets/8255007/17669992/3d3a18ba-6310-11e6-829a-2d8fc7995712.jpg)  
### NEW, FOLLOW [STUDENT GUIDE](https://github.com/bottkars/labbuildr/wiki/Student-Guide) FOR SETUP
Find all important Information about labbuildr on the next Pages.
### about labbuildr
labbuildr is a powershell based automation tool for building demolabs on VMware Workstation.  
the heart ov labbuildr is the [vmxtoolkit](https://github.com/bottkars/labbuildr/wiki#vmxtoolkit), a Windows (osx in design as of August 17.th 2016 ) powershell wrapper for vmware´s [VIX API](https://www.vmware.com/support/developer/vix-api/) 
labbuildr creates "demolab" environments. A demolab is a abstracted virtual datacenter that is made upon network/domain name, ipv4/ipv6 segment, dns/ad and virtual VMware Network definitions. internet access is granted to the vm´s using a nat gateway running OpenWRT  
the Description for a lab environment is stored in an [Lab-Defaults](https://github.com/bottkars/labbuildr/wiki/labtools#get-labdefaults) file that is used to identify base lab parameters. 
### Master Images 
Master Images are PreBuild, sysprepped Images running Windows Eval Builds or Open Linux Distros and VMware ISO´s/OVA´s.
In case of Windows Master Images, they will expire after 180Days, but need an Internet Connection one Time. 
### Sources
Sources are essentially a Software Repository, where all required Software is automatically downloaded by labbuildr´s receive-xxx commands.  
### Student Guide
i recommend reading the [student guide](https://github.com/bottkars/labbuildr/wiki/Student-Guide) for installation instructions and getting started   

### Internet / NAT Connection
Internet can be served with three methods:
- using the default method with the labbuildr provided OpenWRT (pre-configured for bridge ip 192.168.2.4 on vmnet2 and routes / nats to vmnet8 device) , see [OpenWRT](https://github.com/bottkars/labbuildr/wiki/Student-Guide#131-openwrt)
- using a nat gateway on networker server (Gateway Switch installs a default gateway on nwserver (.11)) 
- setting an own gateway with set-labdefaultgateway [GatewayIP]

### Scenarios 
Lab´s in labbuildr are called [Scenarios](https://github.com/bottkars/labbuildr/wiki/Scenarios), and may use multiple VM´s to funfction.  
the base of each lab in labbuildr is the Domain Controller, referred as DCnode. It also serves DNS amd NTP to all other machines
Virtual Machines in a Scenario are linked Clones of [Master](https://github.com/bottkars/labbuildr/wiki/Master)  Virtual Machines, typically a late Version of Windows Server 2012R2
### Solution Packs
[Solution Packs](https://github.com/bottkars/labbuildr/wiki/SolutionPacks) are Standalone Installers for many different kinds of (EMC) Appliances.The can Leverage the default Labbuildr infrastructure, but can also be "Standalone" installed 

### vmxtoolkit
labbuildr uses and requires the [vmxtoolkit](https://github.com/bottkars/vmxtoolkit/wiki), which is a Powershell extension to VMware Workstation, and free of charge.
It is part of the Download and the automated Update Process
### labtools
labtools are common tools used to retrieve software from external sources and control lab settings like network parameters and download locations. for more info see [labtools](https://github.com/bottkars/labtools/wiki/)  
<h2 id="Hardware Requirements">Hardware requirements</h2>
* ** Drive techonology **
labbuildr uses VMware "linked clones" to build VM´s of a Master.
Thus, a _**SSD is highly recommended**_.
* ** Free Space**
Depends on Scenraios to be Deployed. Minimum Recommendation is _**40GB free space**_.
I use a Dedicated 1TB SSD´s Hosting Multiple Instances of labbuildr
* **Memory**
The amount of Memory fairly Depends on how Many VM´s you will run. You may Start with a _**8GB Machine, but 16GB**_ on your PC is highly recommended  


