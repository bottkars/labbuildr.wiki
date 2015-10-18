IP Addresses in labbuildr are most likely predefined.
Currently, i am using a Class C Network, wher the first 3 Bytes can be Predefined with Setting $Mysubnet to Something like 192.168.2.0 ( Default )
All Windows Machines set their Statik Address in a Range of 10 addresses in the last Byte from 0-9, where 0 is always the address of  Cluster.
Example: Hyper-H uses $subnet.15x, so Cluster addresss would be 192.168.2.150, Node1 192.168.2.151. Node2 192.168.2.152 ...
The Windows Scenario´s addresses are set during Node Creation and Propagated to AD/DNS, while all other Addresses are PreConfigured.


So for a Class C-Subnet with 192.168.2.0 as $MySubnet we would have:  

1stByte | 2ndByte | 3rdByte | lastByte  
------  | ------ | ------ | ------  
192 |  168 | 2 | xxx  


List of Addresses

Adress | Usage
------------- | -------------
.4 | OpenWRT as Gateway
.9 | Vipr
.10 | DCnode
.11 | NWserver / Itegrated Gateway
.12 | Networker Virtual Edition 
.15 | Puppet Open Source
.16 | Puppet Enterprise
.2x | Data DOmain
.3x | Avamar
.5x | CoreOS
.7x | Cloudboost
.10x | CoudArray
.11x | Exchange2013 / DAG
.12x | Exchange2016/DAG
.13x | SQL
.14x | Sharepoint
.15x | HyperV
.16x | SQL Always On
.17x | Storage Spaces
.18x | Blank Nodes
.19x | ScaleIO SVM
.20x | ---
.21x | SOFS / ECS
.22x | CentOS Nodes
.245 | CoprHD 

