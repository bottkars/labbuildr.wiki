## install-unity
install-unity is the import / installation tool for emc unity vsa

you must download you version of unity vsa from http://www.emc.com/products-solutions/trial-software-download/unity-vsa.htm  
a login / registration is required for download, that is why an automatic download is not provided.  
once the download has finished, simply enter
```Powershell
.\install-unity.ps1 -ovf D:\EMC_VAs\UnityVSA-4.0.0.7329527.ova
```
where -ovf specifies the path to your downloaded OVA file

labbuildr then uses vmxtoolkit to convert the OVA image to a vmware workstation format. you can ignore the warnings

![image](https://cloud.githubusercontent.com/assets/8255007/17103322/17b92e8e-527e-11e6-9e26-560b8059eff5.png)

once finished, the command to continue is displayed