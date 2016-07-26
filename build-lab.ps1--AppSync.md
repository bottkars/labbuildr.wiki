## using build-lab to  add an appsync server
labbuildr can automatically build an appsync server. i expects the appsync software extracted in [sources]  
an appsync supported iscsi target is required, currently only unity is available from labbuildr  
* see to  [install-unity](https://github.com/bottkars/labbuildr/wiki/install-unity.ps1)install a unity vsa  
* see [labbuildr-iscsi](https://github.com/bottkars/labbuildr/wiki/install-unity.ps1#labbuildr-iscsi) to register iscsi initiators   
## installation    
at the labbuildr shell enter
```Powershell
.\build-lab.ps1 -AppSync -APPSYNC_VER '3.0.0' -defaults
```
to start the build of an appsync server
![image](https://cloud.githubusercontent.com/assets/8255007/17136488/f85807dc-5335-11e6-9fef-37d0d6678fcd.png)
when the sysprep is finished, labbuildr installsbasic roles and components, and does basic system configuration.  
than appsync unattended install starts
![image](https://cloud.githubusercontent.com/assets/8255007/17136928/6ecd35b6-5338-11e6-9f2c-86fe90bc1757.png)
you can monitor the vm for warnings / corrective actions 
![image](https://cloud.githubusercontent.com/assets/8255007/17136676/0b894c84-5337-11e6-9e70-6baa9d0ca17a.png)
once the installer has finished, the installation is done.
you can click on the AppSync Icon on the Desktop to connect or use http://192.168.2.14:8085/appsync  after adding appsync server to your local hosts file (or your subnet.14 )
![image](https://cloud.githubusercontent.com/assets/8255007/17137183/1bbf5bae-533a-11e6-859f-08e1e6b31536.png)
first task in appsync after installation is adding storage. the wizard will guide you trough the process.
![image](https://cloud.githubusercontent.com/assets/8255007/17137364/1b56ae6e-533b-11e6-99e1-60f3b2c3e1e0.png)  
in settings -->storage infrastructure, click on add unity
![image](https://cloud.githubusercontent.com/assets/8255007/17137426/6a3df5b4-533b-11e6-9bba-516e1f5508f5.png)
the new unity should be displayed
![image](https://cloud.githubusercontent.com/assets/8255007/17139407/8fc6774e-5344-11e6-890a-be75900a39d4.png)

