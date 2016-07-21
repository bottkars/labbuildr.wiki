## install-nve to install networker virtual edition
nve (networker virtual edition) is a ova deliverd, pre-configured networker server.
nve uses the avp package format to deliver upgrades.

install-nve is a 2-step process:
* [import](https://github.com/bottkars/labbuildr/wiki/install-nve.ps1#import)
* [install](https://github.com/bottkars/labbuildr/wiki/install-nve.ps1#install)

## import
to download / import an nve from OVA as a master, run
```Powershell
.\install-nve.ps1 -import
```
if no downloaded nve is available, labbuildr will download the required nve from ftp://ftp.legato.com
![image](https://cloud.githubusercontent.com/assets/8255007/17021437/4e0728da-4f48-11e6-89b3-7a860b76c447.png)


## install 