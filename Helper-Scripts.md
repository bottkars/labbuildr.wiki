### About Helper Scripts  
helper scripts are installed during scenario builds on the nodes
the sort of helpers depends on the role

general helpers on all nodes

[install-sdc.ps1](https://github.com/bottkars/labbuildr/wiki/Helper-Scripts#install-sdc)




<h2 id="install-sdc">install-sdc</h2>
installs an ScaleIO SDC on the node and connects to an mdm

```Powershell
C:\Scripts\install-sdc.ps1 [-ScaleIOVer] <Object> [-mdma] <IPAddress> [[-mdmb] <IPAddress>] [<CommonParameters>]
``` 
SCaleIO Version is required and can be Tabbed,
At least mdma IP Address is required, of only usinge singlemdm, 
For Dual MDM, specify mdma and mdmb IP Address

![ScaleIO-SDC](https://github.com/bottkars/training/blob/master/blob/install_isi.png)


