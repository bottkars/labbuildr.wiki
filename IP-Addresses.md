IP Addresses in labbuildr are most likely predefined.
Currently, i am using a Class C Network, wher the first 3 Bytes can be Predefined with Setting $Mysubnet to Something like 192.168.2.0 ( Default )
All Windows Machines set their Statik Address in a Range of 10 addresses in the last Byte from 0-9, where 0 is always the address of  Cluster.
Example: Hyper-H uses $subnet.15x, so Cluster addresss would be 192.168.2.150, Node1 192.168.2.151. Node2 192.168.2.152 ...
The Windows Scenario´s addresses are set during Node Creation and Propagated to AD/DNS, while all other Addresses are PreConfigured in the [DNS Server Script](https://github.com/bottkars/labbuildr/blob/harmony/Scripts/DC/dns.ps1) Script as Static A-records


So for a Class C-Subnet with 192.168.2.0 as $MySubnet we would have:  

1st Byte | 2nd Byte | 3rd Byte | last Byte  
------  | ------ | ------ | ------  
192 |  168 | 2 | xxx  


List of Addresses

Adress | Usage | Type
------------- | ------------- | ---------------   
.4 | OpenWRT as Gateway | Static A-Record
.9 | Vipr | Static A-Record
.10 | DCnode | Windows
.11 | NWserver / Itegrated Gateway | Windows
.12 | Networker Virtual Edition | Static A-Record 
.14 | AppSync | Windows 
.15 | Puppet Open Source | Static A-Record
.16 | Puppet Enterprise | Static A-Record
.17 | ViPR SRM Binary Install | Windows
.18 | SCOM Server | Windows
.19 | EMC Panorama Server | Windows
.20 | DDMCnode1 | Static A-Record
.21-.22 | DDVENode | Static A-Record
.3x | Avamar | Static A-Record
.5x | CoreOS | Static A-Record
.7x | Cloudboost | Static A-Record
.8x | ESX / VNX Simulator eth0 | Conflict, do not use ESX with VNX currently !! 
.9x | VNX Simulator eth1 | 
.10x | CoudArray | Static A-Record
.11x | Exchange2013 / DAG
.12x | Exchange2016/DAG
.13x | SQL
.14x | Sharepoint
.15x | HyperV
.16x | SQL Always On
.17x | Unity Storage
.18x | Blank Nodes
.19x | ScaleIO SVM | Static A-Record
.20x | Linux, ubuntu, centos
.21x | SOFS | 
.22x | CentOS Nodes for SIO | Static A-Record
.231-233 | Windows Docker Nodes  
.245 | CoprHD | Static A-Record 
.246-248 | ECS
.249 | ansible | Static A-Record 