On AWS, a VPC is a virtual private cloud. Creating a VPC means creating a set of available IPs that will be further organized in subnets. I usually choose the following ones.

* IPv4 CIDR block : 192.168.30.0/22    (which makes 1 024 available IPs)

* No IPv6

Path: VPC Dashboard -> Create VPC -> (enter parameters) -> Create

Don't forget to give it a Name tag !

Tip : make sure that your VPCs IP ranges don't overlap in case you want to peer them.
