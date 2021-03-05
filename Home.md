Welcome to the Networking-Basics wiki!

Cables - Copper, fiber

Crosstalk - 

Networking devices
----------------

1.Hub layer 1 device
-Collision domain 

2.Switch layer 2
-Inspect the data, reduce collision domain

Both are used on single n/w

3.Router - layer 3
Used on independent n/w’s, used in LAN & WANs
Routing table - to find optimal path

Physical layer
------------
Ethernet
—
CSMA/CD - ensure communication channels are clear, free to send data

MAC address -48 bit number
—
Two sections - OUI, 3 octets
Vendor assigned

Datalink layer
-------------
Unicast, multicast, broadcast
Ethernet frame

Network layer
--------------

Static IP addressing & DHCP

IP datagram
TTL field - avoid an endless loop

IP address - Network IP+Host id

IP address classes 

ARP - to find the hardware address

![arp](https://www.practicalnetworking.net/wp-content/uploads/2017/01/traditional-arp-process.gif)

ARP Cache- table of ip address to mac address mappings

Types of nameservers -
Caching/recursive nameservers
root nameservers
tld nameservers
authoritative nameservers.

DHCP protocol - n/w layer

1) DHCP Discovery
2) DHCP OFFER
3) DHCP Request
4) DHCP ACK

DHCP Lease 

**NAP**

IP Masquerading

VPNs - tunneling the traffic

Proxies- cache data

Reverse proxy - mutiple server behind it, looks like single server for client

