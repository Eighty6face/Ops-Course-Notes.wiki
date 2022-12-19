Alex WIse
12/19/2022

 # Network Address Translation (NAT) 

The main Idea of NAt is to allow multiple devices to access the internet through a single public address. To achieve this, the translation of private IP addresses to public IP addresses is required. This also does the translation for port numbers. NAt usually operates on a router or firewall.

How does NAT work?- Works by selecting gateways that sit between two local networks: the internal network and the outside network

Why mask port numbers? This tells NAT to forward new incoming traffic on a specific port to another  IP and the port behind it….

Nat Topology. (inside and outside addresses) 


Inside local address-IP address assigned to a workstation inside a network 

Inside global address - represents one or more inside local Ip addresses to the outside world 

Outside local address- The outside host’s actual address or another translated private address from a different private address block

Outside Global address- The actual IP address assigned to a host resides in the outside network, typically on the internet.

NAT TYPES

Static NAT- Maps network traffic from a static external IP address to an internal IP address or network.

Dynamic NAT- a many-to-one mapping of a private IP address or subnet inside the SD-WAN network to a public IP address or subnet outside the SD-WAN network

Port address translation NAT - an extension of network address translation (NAT) that permits multiple devices on a LAN to be mapped to a single public IP address to conserve IP addresses


Advantages of NAT – 
 -NAT conserves legally registered IP addresses. 
 -It provides privacy as the device’s IP address, sending and receiving the traffic,    will be hidden. 

 -Eliminates address renumbering when a network evolves. 
 
The disadvantage of NAT – 
 
-Translation results in switching path delays. 
 -Certain applications will not function while NAT is enabled. 
- Complicates tunneling protocols such as IPsec. 
 -Also, the router being a network layer device, should not tamper with port numbers(transport layer) but it has to do so because of NAT. 
From- https://www.geeksforgeeks.org/network-address-translation-nat/


