## install-scaleiosvm   

install-scaleiosvm installs a 3-Node ScaleIO Cluster based upon the ScaleIO VMware Storage Virtual Machine ( SVM ).  
the process is devided in 2 steps:
* import
* install

## import  

we import the SVM with 
```Powershell
.\install-scaleiosvm.ps1 -import
```
labbuildr will select the sourcedir from defaults as well as the master directory  
if no svm to import is found, you will be asked fro download ( can be surpressed with -confirm:$false )
![image](https://cloud.githubusercontent.com/assets/8255007/17014178/723d85d4-4f23-11e6-9902-6f07029a45d5.png)

the download i then started by using the labbuildr command receive-labscaleio

![image](https://cloud.githubusercontent.com/assets/8255007/17014288/1ee2a4f4-4f24-11e6-8970-17ce85e6d507.png)
