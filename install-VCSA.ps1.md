##about
intsall-vcsa will install a vCenter Server Virtual Appliance on VMware Workstation.  
It will utilize labbuildr dfault vlues to integrate into your Environment.  
It is a 2 Step process:
* Import the OVA from Template to create a Master 
* Create a VCSA Appliance from Master

##Import the OVA
Prior Import, you Need to download the [VCSA Appliance ISO from VMware](https://my.vmware.com/de/web/vmware/details?productId=491&downloadGroup=VC60U2)   ( Login required )   
once downloaded, extract the VMware-vcsa file and save it with Extension.ova  
![image](https://cloud.githubusercontent.com/assets/8255007/17770991/12cda41a-6541-11e6-81df-97c0b676c564.png)
run
```Powershell
.\install-vcsa.ps1 -ovf C:\Sources\vmware-vcsa.ova
```
![import-vcsa](https://cloud.githubusercontent.com/assets/8255007/17772123/4856fc7a-6547-11e6-8c5c-4a83c980e9b2.gif)  

##Install VCSA Node
```Powershell
.\install-vcsa.ps1 -Masterpath c:\SharedMaster -Mastername vmware-vcsa
```

once installed, give it 10 minutes to configure / warm up.
Connect to the System using the proposed credentials

![image](https://cloud.githubusercontent.com/assets/8255007/17770692/69625b42-653f-11e6-84ee-679982517342.png)  

Special thanks to @liamw for his awesoome work.
See http://www.virtuallyghetto.com/ for all his stuff on automating VMware vCenter / ESX