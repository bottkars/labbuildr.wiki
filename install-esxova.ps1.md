##about
install-esxiova.ps1 installs nested ESX Servers using  William Lam´s templates from [VirtuallyGhetto](http://www.virtuallyghetto.com/2015/12/deploying-nested-esxi-is-even-easier-now-with-the-esxi-virtual-appliance.html)    
the installation is in 2 steps:
* download and Import template
* install machine(s)

##Import
to download and Import the ova, simply enter
```Powershell
.\install-esxova.ps1  -nestedesx_ver Nested_ESXi6
```
this will browse @lamw´s blog for the latest template version (hostet on VMware download site)
if not locally available, the template will be downloaded  
the OVA will be imported using vmxtoolkit features

![import_esxova](https://cloud.githubusercontent.com/assets/8255007/17780246/f9601cea-656a-11e6-991d-a935376939b2.gif)


##Install
the install utilizes labbuildr default environment to prepopulate the guestconfig.  
to start the Installation, use
```Powershell
.\install-esxova.ps1 -Defaults -Mastername Nested_ESXi6.x_Appliance_Template_v5 -Nodes 3
```
this example installs 3 nodes.   
![nested_esxi_3_nodes](https://cloud.githubusercontent.com/assets/8255007/17780248/fce5219e-656a-11e6-9439-14fcd4925267.gif)

##Syntax
`C:\labbuildr2016\install-esxova.ps1 [<CommonParameters>]

    C:\labbuildr2016\install-esxova.ps1 [-ovf <String>] [-Mastername <String>] [-MasterPath <Object>]
    [<CommonParameters>]

    C:\labbuildr2016\install-esxova.ps1 -nestedesx_ver <String> [<CommonParameters>]

    C:\labbuildr2016\install-esxova.ps1 -Mastername <String> -MasterPath <Object> [-Startnode <Int32>] [-Nodes
    <Int32>] [-subnet <IPAddress>] [-BuildDomain <String>] [-VMnet <Object>] [<CommonParameters>]

    C:\labbuildr2016\install-esxova.ps1 [-Mastername <String>] [-MasterPath <Object>] [-Startnode <Int32>] [-Nodes
    <Int32>] -Defaults [-Defaultsfile <Object>] [<CommonParameters>]`