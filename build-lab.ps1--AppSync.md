## using build-lab to  add an appsync server
labbuildr can automatically build an appsync server. i expects the appsync software extracted in [sources]  
at the labbuildr shell enter
```Powershell
.\build-lab.ps1 -AppSync -APPSYNC_VER '3.0.0' -defaults
```
to start the build of an appsync server
![image](https://cloud.githubusercontent.com/assets/8255007/17136488/f85807dc-5335-11e6-9fef-37d0d6678fcd.png)
when the sysprep is finished, labbuildr installsbasic roles and components, and does basih system configuration.  
than appsyn install starts
![image](https://cloud.githubusercontent.com/assets/8255007/17136928/6ecd35b6-5338-11e6-9f2c-86fe90bc1757.png)
you can monitor the vm for warnings / corrective actions 
![image](https://cloud.githubusercontent.com/assets/8255007/17136676/0b894c84-5337-11e6-9e70-6baa9d0ca17a.png)