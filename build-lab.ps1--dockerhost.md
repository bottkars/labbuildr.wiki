##installs dockerhost on Windows Server 2016 ( aka Windows Sever Containers )
the Installation streamlines a simple dockerhost (for running Windows Containers and Hyper-V Containers)  
the Installation start with the download of (the latest) Windows Server 2016 (tp)  
![image](https://cloud.githubusercontent.com/assets/8255007/17427028/bc0ee61a-5add-11e6-9caf-dbcc7741a14e.png)  

once the master Image is extracted, the base snapshot is created and the Image is set to template mode.  
the clone vm is created and booted into sysprep. once sysprep is done, all required roles and Features are installed.  

![image](https://cloud.githubusercontent.com/assets/8255007/17427332/20f5517a-5ae0-11e6-87ae-61729a44ebd1.png)  
once the System has joined to the Domain, it will configure required roles and features, wich requires some reboots :-)   

docker on Windows Server requires the Container Feature and hyper-v role installed.
as Addition, the original docker daemons form docker need to be installed 
the latest docker binaries ( dockerd, docker and ... ) will be downloaded and installed automatically.
![image](https://cloud.githubusercontent.com/assets/8255007/17431043/21e0203e-5af8-11e6-8fe9-34ea3c6e5f15.png)

once the docker Service is up and running, it will pull the nano Server Container from docker hub


![image](https://cloud.githubusercontent.com/assets/8255007/17430370/14e9064c-5af4-11e6-966d-61459529705c.png)  
once the Container finished downloading, the installation will start a nano Server as hyper-v Container  
![image](https://cloud.githubusercontent.com/assets/8255007/17430500/d3119724-5af4-11e6-9db6-7aa0479fcb11.png)

```Powershell
SYNTAX
       
    C:\GitHub\labbuildr\build-lab.ps1 [-Dockerhost] [-Docker_VER <Object>] [-defaults] [-Toolsupdate] [-Master <Object>] [-Masterpath <Object>] [-VMnet <Object>] [-savedefaults] [-Size <Object>] 
    [-BuildDomain <String>] [-NW] [-nw_ver <Object>] [-NoDomainCheck] [-MySubnet <Object>] [-AddressFamily <Object>] [-IPV6Prefix <Object>] [-IPv6PrefixLength <Object>] [-Sourcedir <String>] 
    [-ConsoleLog] [-WhatIf] [-Confirm] [<CommonParameters>]```