On AWS, a **VPC is a virtual private cloud**. Creating a VPC means creating a set of available IPs that will be further organized in subnets. AWS has some pre-configured VPCs. Choose the "**VPC with Public and Private Subnets**" to be able to set up a simple and secure configuration.

* VPC IPv4 CIDR block : 192.168.0.0/16    (which makes 65 531 available IPs for the VPC)
* No IPv6
* Public Subnet IPv4 CIDR block : 192.168.1.0/24    (which makes 251 available IPs for the VPC)
* Private Subnet IPv4 CIDR block : 192.168.2.0/24
* AZ : no preference (as long as I am in France)
* Use a NAT instance: t2.nano with a key pair (just in case you need to connect to it)
* Enable DNS hostnames
* Default hardware tenancy

Path:
* -> VPC Dashboard (home page) 
* -> Launch VPC Wizard 
* -> Choose VPC with public and private subnet
* -> (enter parameters) 
* -> Create VPC

Tip : make sure that your VPCs IP ranges don't overlap in case you want to peer them.

Warning : NAT instance will be started at once therefore charges will start running too.
