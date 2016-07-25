## Building a default domaincontroller
a domaincontroller is required for a windows based labs an labs requiring services like ad, dns etc ( dns may also be provided from OpwenWRT )

to install a DC, simply enter

```Powershell
.\build-lab.ps1 -defaults -DConly
```
if the default master is not found, labbuildr will ask you for download permission to download from the labbuildr repository on azure.  
the download may take some minutes depending on your network speed
![image](https://cloud.githubusercontent.com/assets/8255007/17090970/33a93d3e-5236-11e6-9215-16f85404569f.png)  
once the download has finished, labbuildr will extraxt the master and create a base snaphot.