#about Labtools#

labtools is a Set of helpers that can be used to set lab-specific environment parameters to be used with [Solutionpacks](https://github.com/bottkars/labbuildr/wiki/SolutionPacks) and BuildLabs 

<h2 id="Enable-LABfolders">Enable-LABfolders</h2>
This Command enables Shared Folders for all running VM´s.
This might be use in Cases where the Folder/USB Drive containing Sources was diconnected and re-connected.
In those Cases, VMware Workstation Automatically Disables the Shared Folders
<h2 id="Expand-LABZip">Expand-LABZip</h2>
This is a labbuildr Function to expand Zip Files using Powershell and Windows Copy Functions. Mostly used during automated Software Downloads
<h2 id="Get-LABDefaults">Get-LABDefaults</h2>
This will list the Default Values of the Default.xml, used by [Build-Lab] and Scenarios
an example 

```powershell
PS F:\labbuildr_beta> Get-LABDefaults


Master           : 2012R2FallUpdate
ScaleIOVer       : 1.32-402.1
BuildDomain      : labbuildr
MySubnet         : 192.168.2.0
vmnet            : vmnet2
DefaultGateway   : 192.168.2.4
DNS1             : 192.168.2.10
Gateway          : True
AddressFamily    : IPv4
IPV6Prefix       : FD00::
IPv6PrefixLength : 8
Sourcedir        : g:\Sources
SQLVer           : SQL2014
ex_cu            : cu9
NMM_Ver          : nmm85.BR3
NW_Ver           : nw85.BR3
NMM              : True
Masterpath       :    
```  

<h2 id="Get-LABFTPFile">Get-LABFTPFile</h2>
Helper Program to Download Packages from ftp
```Powershell
Get-LABFTPFile -Source <Object> [-TarGet <Object>] [-UserName <Object>] [-Password <Object>] [-Defaultcredentials]
```  
<h2 id="Get-LABHttpFile">Get-LABHttpFile</h2>
Helper Program to Download Packages from http where BiTs does not work
```Powershell
Get-LABHttpFile [-SourceURL] <Object> [-TarGetFile <Object>]  [<CommonParameters>]
``` 
<h2 id="Get-LABJava64">Get-LABJava64</h2>
Helper Program to Download Latest 64-Bit java
```Powershell
Get-LABJava64 [-DownloadDir <Object>]  [<CommonParameters>]
``` 
<h2 id="Get-LABscenario">Get-LABscenario</h2>
<h2 id="Get-LAByesnoabort">Get-LAByesnoabort</h2>
<h2 id="New-LABdefaults">New-LABdefaults</h2>
<h2 id="Save-LABdefaults">Save-LABdefaults</h2>
<h2 id="Set-LABBuilddomain">Set-LABBuilddomain</h2>
<h2 id="Set-LABDefaultGateway">Set-LABDefaultGateway</h2>
<h2 id="Set-LABDNS1">Set-LABDNS1</h2>
<h2 id="Set-LABGateway">Set-LABGateway</h2>
<h2 id="Set-LABnmm">Set-LABnmm</h2>
<h2 id="Set-LABSources">Set-LABSources</h2>
<h2 id="Set-LABsubnet">Set-LABsubnet</h2>
<h2 id="Set-LABvmnet">Set-LABvmnet</h2>
<h2 id="Start-LABPC">Start-LABPC</h2>
<h2 id="Start-LABScenario">Start-LABScenario</h2>
<h2 id="Stop-LABScenario">Stop-LABScenario</h2>