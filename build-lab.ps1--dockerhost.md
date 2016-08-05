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

once the docker Service is up and running, it will pull the nano Server Container from docker hub


![image](https://cloud.githubusercontent.com/assets/8255007/17429642/00bac970-5af0-11e6-95ba-29d7ab9384cc.png)


once the Container finished downloading, the installation will start a nano Server as hyper-v Container 


![image](https://cloud.githubusercontent.com/assets/8255007/17428391/5f97ad6c-5ae8-11e6-8146-8056eb0c9527.png)

