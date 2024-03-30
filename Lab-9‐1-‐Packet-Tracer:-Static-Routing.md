To use static routing:

1. First go into CLI on the router 
 * type "enable"
 * type "config terminal"

2. Use the "ip route" command (all same command)
 * then include the destination network
 * Subnet mask
 * Next hop address 

For example: You want to ping network 3 from network 1 but you need to configure the routers first. The configure one of the routers, you might need to use the following commands. 

ip route 192.168.10.0 255.255.255.0 10.10.20.1 (the first IP address is the destination network, then the subnet, the next hop address)
ip route 10.10.10.0 255.255.255.0 10.10.20.1
ip route 192.168.20.0 255.255.255.0 10.10.20.1