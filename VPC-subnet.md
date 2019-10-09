Right after creating a new VPC, one should create subnets inside. Creating a subnet, one reserves IPs that must be a subrange of what has been reserved at VPC creation. I usually use:

IPv4 CIDR block : 192.168.1.0/25

Path: VPC Dashboard -> Create subnet -> (enter parameters) -> Create

Don't forget to give it a name tag !