Here is a list of Usefull commands / Tips and Tricks

Always start the Labbuildr Environment from Powershell.
The Desktop Shortcut will automatically run the required profile.ps1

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