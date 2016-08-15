##  build a hyper-v lab with scaleio 
to build a ScaleIO Hyper-V CLuster using Defaults, run
```Powershell
.\build-lab.ps1 -HyperV -ScaleIO -defaults
```

if you want to run a Specific Version / specific master, you may try
```Powershell
.\build-lab.ps1 -HyperV -ScaleIO -defaults -ScaleIOVer '2.0-7120.0' -Master 2016TP5
```

when installing hyper-v cluster with scaleio in labbuildr, first task is to check available software
if scaleio for windows is not found in sources, the latest version is downloaded from emc.com


![image](https://cloud.githubusercontent.com/assets/8255007/17181449/787566f4-5420-11e6-94e8-c1a9cbbdb1fc.png)  
you can also specify a version with -scalio_ver, that needs to be beresented in \sources\scaleio
if no version is specified, the latest from defaults is taken.
![image](https://cloud.githubusercontent.com/assets/8255007/17181545/d5b698ce-5420-11e6-80f8-052e5401cd8a.png)  

nest step is automatic download of openssl.  
once all downloads are done, the domain controller will be checked (and installed if not available ) 
3 nodes will be setup per default. each node gets installed roles and features required after sysprep

![image](https://cloud.githubusercontent.com/assets/8255007/17181674/399c32ae-5421-11e6-880a-f0ecbdb9b43d.png)  
once all roles are installed and the node has joined the domain, openssl and scaleio is going to be installed  
![image](https://cloud.githubusercontent.com/assets/8255007/17181807/a4ef1756-5421-11e6-85d9-41a268052a4b.png)   
openssl installed on the nodes as prereq for scaleio  
![image](https://cloud.githubusercontent.com/assets/8255007/17182100/b30b3abc-5422-11e6-91d9-c8ff81e1e298.png)  
scaleio is beeing installed   
![image](https://cloud.githubusercontent.com/assets/8255007/17182059/88fa2e90-5422-11e6-9302-8082e143baf1.png)   

the 3rd node als is installed with the scaleio gateway  
![image](https://cloud.githubusercontent.com/assets/8255007/17187342/21ec5a7c-5439-11e6-8fd6-ef51ffca1c4b.png)   

once all 3 nodes are installed, the hyper-v cluster is created.  
![image](https://cloud.githubusercontent.com/assets/8255007/17187132/464e340e-5438-11e6-93b7-f6e0c2b4ff81.png)  
next step is the automatic setup of the scaleio system. this is started start again from node one by querying all hyper-v nodes in the cluster.  
![image](https://cloud.githubusercontent.com/assets/8255007/17187228/b31e9420-5438-11e6-92cb-757b1e60247b.png)  
![image](https://cloud.githubusercontent.com/assets/8255007/17187264/d49a5a26-5438-11e6-98a8-0c335be4e40d.png)  
during the setup, CSV´s vill be bublished from ScaleIO to all 3 Nodes





