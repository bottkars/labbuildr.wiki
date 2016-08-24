Here is a list of Usefull [commands](https://github.com/bottkars/labbuildr/wiki/Tips-and-Tricks#commands) / [utils](https://github.com/bottkars/labbuildr/wiki/Tips-and-Tricks#utils) and  [Tips and Tricks](https://github.com/bottkars/labbuildr/wiki/Tips-and-Tricks#tips)

Always start the Labbuildr Environment from Powershell.
The Desktop Shortcut will automatically run the required profile.ps1
<h2 id="commands">network</h2>
to access you VM´s from your host on the (default) vmnet 2, connect a host virtual adapter to it and set the network to default 192.168.2.0 
![image](https://cloud.githubusercontent.com/assets/8255007/17013871/5dbe8434-4f21-11e6-8dba-6237d9cdc6bb.png)


<h2 id="commands">commands</h2>
The "Mother" of all commands is get-vmx
get vmx gives you the basic info on a Virtual Machine, and accepts a Path to a VM or the VMname
The default Parameter is VMXname
```Powershell
get-vmx  -VMXName ECSNode1
```
to stop the above machine, simply do

```Powershell
 get-vmx  -VMXName ECSNode1 | stop-vmx
```
To Start the Virtual machine, simply type
```Powershell
 get-vmx ECSNode1 | start-vmx
```

to remove a vm, use
```Powershell
 get-vmx ECSNode1 | remove-vmx
```

If you do not want to have "long" boottime, you also can suspend a machine:

```Powershell
 get-vmx ECSNode1 | suspend-vmx
```

If you want to query for multiple Machines, just use Wildcards or use only a Prefix
The |ft means format-table and does output formatting:

```Powershell
get-vmx AAGNODE | ft
```
However, if you want, for example, stop the machines in a descending order, you might want to use powershell sort-object:

```Powershell
get-vmx AAGNODE | Sort-Object -Descending | stop-vmx
```
The other start, suspend, remove commands a similar.
However, to start you may want to use the standard sort-order, so do not pass an argument:
```Powershell
get-vmx AAGNODE | Sort-Object | start-vmx
```

<h2 id="utils">utils</h2>
<h2 id="tips">tips</h2>
###
[Using ssh keys to Linux VM´s with pageant](https://community.emc.com/blogs/bottk/2016/01/31/labbuildrthe-hidden-secrets-connect-linux-vm-with-putty-and-private-key)

###passwords
typically, passwords are stored in the annotation of a vm. the function i use is called set-vmxannotation

![labbuildr_annotation](https://github.com/bottkars/training/blob/master/blob/labbuildr_annotation.png)
the function for it is:
```Powershell
SYNTAX
    Set-VMXAnnotation -config <Object> -Line1 <Object> [-VMXName <Object>] [-Line2 <Object>] [-Line3 <Object>] [-Line4 <Object>]
    [-Line5 <Object>] [-builddate]  [<CommonParameters>]
``` 

##Trick 👍 Repair, defrag an shrink disk
A heavy loaded System was crashed by Powwer outage. The vm doesn not boot, error message
> the specified virtual disk needs repair (0x3e86)


use vmxtoolkit to get the vm, disks, and initiate Repair
```Powershell
get-vmx .\ECSNode1\ | Get-VMXScsiDisk | Repair-VMXDisk
```
![image](https://cloud.githubusercontent.com/assets/8255007/17942625/79cf5112-6a38-11e6-983d-287916050999.png)  

##Trick 👍 defrag of all SCSI disk belonging to a specific VM
```Powershell
get-vmx .\ECSNode1\ | Get-VMXScsiDisk | Optimize-VMXDisk
```

![image](https://cloud.githubusercontent.com/assets/8255007/17943298/1909f73a-6a3b-11e6-8cd8-29ad09ba9a58.png) 

##Trick 👍 shrink Diskfile of all SCSI disk belonging to a specific VM
![image](https://cloud.githubusercontent.com/assets/8255007/17943525/130c69d4-6a3c-11e6-961c-cb8e19db9d39.png)  
```Powershell
get-vmx .\ECSNode1\ | Get-VMXScsiDisk | Resize-VMXDiskfile
```