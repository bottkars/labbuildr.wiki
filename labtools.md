#about Labtools#

labtools is a Set of helpers that can be used to set lab-specific environment parameters to be used with [Solutionpacks](https://github.com/bottkars/labbuildr/wiki/SolutionPacks) and BuildLabs 

[Enable-LABfolders](https://github.com/bottkars/labbuildr/wiki/labtools#Enable-LABfolders)  
[Expand-LAB7Zip](https://github.com/bottkars/labbuildr/wiki/labtools#Expand-LAB7Zip)  
[Expand-LABZip](https://github.com/bottkars/labbuildr/wiki/labtools#Expand-LABZip)  
[Get-LABDefaults](https://github.com/bottkars/labbuildr/wiki/labtools#Get-LABDefaults)  
[Get-LABFTPFile](https://github.com/bottkars/labbuildr/wiki/labtools#Get-LABFTPFile)  
[Get-LABHttpFile](https://github.com/bottkars/labbuildr/wiki/labtools#Get-LABHttpFile)  
[Get-LABJava64](https://github.com/bottkars/labbuildr/wiki/labtools#Get-LABJava64)  
[Get-LABscenario](https://github.com/bottkars/labbuildr/wiki/labtools#Get-LABscenario)  
[Get-LABSwitchDefaults](https://github.com/bottkars/labbuildr/wiki/labtools#Get-LABSwitchDefaults)  
[Get-LAByesnoabort](https://github.com/bottkars/labbuildr/wiki/labtools#Get-LAByesnoabort)  
[New-LABdefaults](https://github.com/bottkars/labbuildr/wiki/labtools#New-LABdefaults)  
[New-LABSwitchdefaults](https://github.com/bottkars/labbuildr/wiki/labtools#New-LABSwitchdefaults)  
[Receive-LABBitsFile](https://github.com/bottkars/labbuildr/wiki/labtools#Receive-LABBitsFile)  
[Receive-LABExchange](https://github.com/bottkars/labbuildr/wiki/labtools#Receive-LABExchange)  
[Receive-LABNetworker](https://github.com/bottkars/labbuildr/wiki/labtools#Receive-LABNetworker)  
[Receive-LABScaleIO](https://github.com/bottkars/labbuildr/wiki/labtools#Receive-LABScaleIO)  
[Receive-LABSQL](https://github.com/bottkars/labbuildr/wiki/labtools#Receive-LABSQL)  
[Receive-LABSysCtrInstallers](https://github.com/bottkars/labbuildr/wiki/labtools#Receive-LABSysCtrInstallers)  
[Save-LABdefaults](https://github.com/bottkars/labbuildr/wiki/labtools#Save-LABdefaults)  
[Save-LABSwitchdefaults](https://github.com/bottkars/labbuildr/wiki/labtools#Save-LABSwitchdefaults)  
[Set-LABBuilddomain](https://github.com/bottkars/labbuildr/wiki/labtools#Set-LABBuilddomain)  
[Set-LABDefaultGateway](https://github.com/bottkars/labbuildr/wiki/labtools#Set-LABDefaultGateway)  
[Set-LABDNS1](https://github.com/bottkars/labbuildr/wiki/labtools#Set-LABDNS1)  
[Set-LABGateway](https://github.com/bottkars/labbuildr/wiki/labtools#Set-LABGateway)  
[Set-LABHostKey](https://github.com/bottkars/labbuildr/wiki/labtools#Set-LABHostKey)  
[Set-LABnmm](https://github.com/bottkars/labbuildr/wiki/labtools#Set-LABnmm)  
[Set-LABNoDomainCheck](https://github.com/bottkars/labbuildr/wiki/labtools#Set-LABNoDomainCheck)  
[Set-LABpuppet](https://github.com/bottkars/labbuildr/wiki/labtools#Set-LABpuppet)  
[Set-LABPuppetMaster](https://github.com/bottkars/labbuildr/wiki/labtools#Set-LABPuppetMaster)  
[Set-LABSources](https://github.com/bottkars/labbuildr/wiki/labtools#Set-LABSources)  
[Set-LABsubnet](https://github.com/bottkars/labbuildr/wiki/labtools#Set-LABsubnet)  
[Set-LABVlanID](https://github.com/bottkars/labbuildr/wiki/labtools#Set-LABVlanID)  
[Set-LABvmnet](https://github.com/bottkars/labbuildr/wiki/labtools#Set-LABvmnet)  
[Set-LABvmnet2hvswitch](https://github.com/bottkars/labbuildr/wiki/labtools#Set-LABvmnet2hvswitch)  
[Start-LABPC](https://github.com/bottkars/labbuildr/wiki/labtools#Start-LABPC)  
[Start-LABScenario](https://github.com/bottkars/labbuildr/wiki/labtools#Start-LABScenario)  
[Stop-LABScenario](https://github.com/bottkars/labbuildr/wiki/labtools#Stop-LABScenario)  
[Update-LABfromGit](https://github.com/bottkars/labbuildr/wiki/labtools#Update-LABfromGit)  



<h2 id="Expand-LAB7Zip">Expand-LAB7Zip</h2> 
>Expands 7zip Archives ( most Propably used for masters )
>Uses 7zip from the VMware Path  
```Powershell
Expand-LAB7Zip [[-Archive] <string>] [[-destination] <string>]  [<CommonParameters>] 
```
<h2 id="Expand-LABZip">Expand-LABZip</h2>  
```Powershell

```
<h2 id="Get-LABDefaults">Get-LABDefaults</h2>  
>This will list the Default Values of the Default.xml, used by [Build-Lab] and Scenarios
an example  
```Powershell
Get-LABDefaults  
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
```Powershell

```
<h2 id="Get-LABHttpFile">Get-LABHttpFile</h2>  
```Powershell

```
<h2 id="Get-LABJava64">Get-LABJava64</h2>  
```Powershell

```
<h2 id="Get-LABscenario">Get-LABscenario</h2>  
```Powershell

```
<h2 id="Get-LABSwitchDefaults">Get-LABSwitchDefaults</h2>  
```Powershell

```
<h2 id="Get-LAByesnoabort">Get-LAByesnoabort</h2>  
```Powershell

```
<h2 id="New-LABdefaults">New-LABdefaults</h2>  
```Powershell

```  

<h2 id="New-LABSwitchdefaults">New-LABSwitchdefaults</h2>  
```Powershell

```
<h2 id="Receive-LABBitsFile">Receive-LABBitsFile</h2>  
```Powershell

```
<h2 id="Receive-LABExchange">Receive-LABExchange</h2>  
```Powershell

```
<h2 id="Receive-LABNetworker">Receive-LABNetworker</h2>  
```Powershell

```
<h2 id="Receive-LABScaleIO">Receive-LABScaleIO</h2>  
```Powershell

```
<h2 id="Receive-LABSQL">Receive-LABSQL</h2>  
```Powershell

```
<h2 id="Receive-LABSysCtrInstallers">Receive-LABSysCtrInstallers</h2>  
```Powershell

```
<h2 id="Save-LABdefaults">Save-LABdefaults</h2>  
```Powershell

```
<h2 id="Save-LABSwitchdefaults">Save-LABSwitchdefaults</h2>  
```Powershell

```
<h2 id="Set-LABBuilddomain">Set-LABBuilddomain</h2>  
```Powershell

```
<h2 id="Set-LABDefaultGateway">Set-LABDefaultGateway</h2>  
```Powershell

```
<h2 id="Set-LABDNS1">Set-LABDNS1</h2>  
```Powershell

```
<h2 id="Set-LABGateway">Set-LABGateway</h2>  
```Powershell

```
<h2 id="Set-LABHostKey">Set-LABHostKey</h2>  
```Powershell

```
<h2 id="Set-LABnmm">Set-LABnmm</h2>  
```Powershell

```
<h2 id="Set-LABNoDomainCheck">Set-LABNoDomainCheck</h2>  
```Powershell

```
<h2 id="Set-LABpuppet">Set-LABpuppet</h2>  
```Powershell

```
<h2 id="Set-LABPuppetMaster">Set-LABPuppetMaster</h2>  
```Powershell

```
<h2 id="Set-LABSources">Set-LABSources</h2>  
```Powershell

```
<h2 id="Set-LABsubnet">Set-LABsubnet</h2>  
```Powershell

```
<h2 id="Set-LABVlanID">Set-LABVlanID</h2>  
```Powershell

```
<h2 id="Set-LABvmnet">Set-LABvmnet</h2>  
```Powershell

```
<h2 id="Set-LABvmnet2hvswitch">Set-LABvmnet2hvswitch</h2>  
```Powershell

```
<h2 id="Start-LABPC">Start-LABPC</h2>  
```Powershell

```
<h2 id="Start-LABScenario">Start-LABScenario</h2>  
```Powershell

```
<h2 id="Stop-LABScenario">Stop-LABScenario</h2>  
```Powershell

```
<h2 id="Update-LABfromGit">Update-LABfromGit</h2>  
```Powershell

```

