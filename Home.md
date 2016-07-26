Welcome to the labbuildr wiki!

Find all important Information about labbuildr on the next Pages.
## about labbuildr
labbuildr is a powershell based automation tool for building demolabs on VMware Workstation. in order to automate creation of vm´s, i have written a powershelltoolkit for vmware workstation, the [vmxtoolkit](https://github.com/bottkars/labbuildr/wiki#vmxtoolkit)  
A demolab is a abstracted virtual datacenter that is made upon netowrk/domain name, ip address ( class-c  ) segement, dns/ad, vitual VMware Network
the Description for a lab environment is stored in an [Lab-Defaults](https://github.com/bottkars/labbuildr/wiki/labtools#get-labdefaults) file that is used to identify base lab parameters. 
####Master Images 
Master Images are PreBuild, sysprepped Images running Windows Eval Builds or Open Linux Distros.
In case of Windows Master Images, they will expire after 180Days, but need an Internet Connection one Time. 

### Student Guide
i recommend reading the [student guide](https://github.com/bottkars/labbuildr/wiki/Student-Guide)

### Internet / NAT Connection
Internet can be served with three methods:
- using the default method with the labbuildr provided OpenWRT
- using a nat gateway on networker server (Gateway Switch installs a default gateway on nwserver (.11)) 
- setting an own gateway with set-labdefaultgateway [GatewayIP]

####Internet Access via NAT Gateway
An own Gateway ca be provided via an [Labbuildr OpenWRT](https://my.syncplicity.com/share/brnanwsqe0n6wg3/OpenWRT) Image or any other router / nat gateway.
The [Labbuildr OpenWRT](https://my.syncplicity.com/share/brnanwsqe0n6wg3/OpenWRT) Image simply hast to be extracted. it is pre-configured for bridge ip 192.168.2.4 on vmnet2 and routes / nats to vmnet8 device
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
Thus, a _**SSD is highly recommended**_.
* **Free Space**
Depends on Scenraios to be Deployed. Minimum Recommendation is _**40GB free space**_.
I use a Dedicated 1TB SSD´s Hosting Multiple Instances of labbuildr
* **Memory**
The amount of Memory fairly Depends on how Many VM´s you will run. You may Start with a _**8GB Machine, but 16GB**_ on your PC is highly recommended  
* **Virtualization enbled in Bios**  
Check that VT Bit and virtualization is enabled in you Computers Bios   
***For Lenovo:***  
Press enter to interrupt Startup, the F1 for BIOS  
In Security enable both, Intel Virtualization Technology and VT-d Feature


<h2 id="Software Requirements">Software requirements</h2>
* Make Sure _**.Net Framework**_ is a least 4.5   
Download .Net Framework here: [.Net 4.5](http://www.microsoft.com/en-us/download/details.aspx?id=30653)   
* Make sure **Powershell** is 3 or greater and _executionpolicy is unrestricted / bypass_   
to Check PS Version   
enter start-->run-->powershell.exe   
at Powershell Prompt enter   
```Powershell
$PSVersionTable
```
PSVersion Value should report at least 3.0
```Powershell
Name                           Value
----                           -----
PSVersion                      4.0
WSManStackVersion              3.0
SerializationVersion           1.1.0.1
CLRVersion                     4.0.30319.34209
BuildVersion                   6.3.9600.17400
PSCompatibleVersions           {1.0, 2.0, 3.0, 4.0}
PSRemotingProtocolVersion      2.2

```
To set Execution Policy for allowing Powershell Scripts open Powershell as Administrator an run    
```Powershell
set-executionpolicy -executionpolicy unrestricted
```
Download  _**Powershell 4**_ ( Requires also .Net 4.5 ) here:
[WMF4 with Powershell](http://www.microsoft.com/en-US/download/details.aspx?id=40855)  
     
* Make sure _**VMware Wokstation**_ at level 12 recommended, get latest here: [VMware 12 Trial](https://download3.vmware.com/software/wkst/file/VMware-workstation-full-12.1.1-3770994.exe)
 