##ubuntu-bakery.ps1

ubuntu bakery is a Joint work fro Project dodo do deploy a simple, streamlined ´, Basic configuration of Openstack running on ubuntu including components like EMC SaleIO with Cinder Support.

##example
```Powershell
.\ubuntu-bakery.ps1 -Openstack_Controller -scaleio -Defaults
```
this will install:

* 3 Ubuntu 14_4 Nodes
* ScaleIO Configuration with MDM´s on Ubuntu1 and Ubuntu2, Gateway / TB on Ubuntu3
* ScaleIO SDS on all 3 Nodes
* Horizon Dashborat on Ubuntu3
* Nova Compute on Ubuntu1 and Ubuntu2



![image](https://cloud.githubusercontent.com/assets/8255007/18465728/87da1d90-7998-11e6-90ae-759df4d285d6.png)
