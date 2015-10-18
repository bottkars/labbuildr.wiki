IP Addresses in labbuildr are most likely predefined.
Currently, i am using a Class C Network, wher the first 3 Bytes can be Predefined with Setting $Mysubnet to Something like 192.168.2.0 ( Default )
All Windows Machines set their Statik Address in a Range of 10 addresses in the last Byte from 0-9, where 0 is always the address of  Cluster.
Example: Hyper-H uses $subnet.15x, so Cluster addresss would be 192.168.2.150, Node1 192.168.2.151. Node2 192.168.2.152 ...
The Windows Scenario´s addresses are set during Node Creation and Propagated to AD/DNS, while all other Addresses are PreConfigured.


List of Addresses

Adress | Usage
------------- | -------------
.4 | OpenWRT  
.10 | DCnode