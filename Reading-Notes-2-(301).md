Alex Wise
12/13/2022

What is a port scanner and how does it work?
	A port scanner is a program that checks if ports are open, closed, or filtered.
They're used to diagnose NW connectivity issues and “Hackers” with other motivations used them for more nefarious activities such as breaking into personal networks to view what devices are on said network for possible vulnerabilities (Weak Firewalls or Proxy;s and VPN’s) 

A port scanner works by sending a request to connect to a port while waiting on one of the three responses. It does this by sending a packet (TCP or UDP)  This helps discover connectivity issues 

Basic responses 
	Open (accepted) - PC responds and ask if any request
	Closed (Not listening) -This port is currently in use) 
	Filtered (Blocked) -Will not respond 


Types of scans
	Ping- Easiest- send a “ping” and wait for a reply to see if active
	TCP half-open- Fast and common, request and ACK packet
	TCP connect- Completes a TCP  connection
	UDP- Very specific payload to target (DNS request) 
	Stealth- Implied definition- Used by attackers 

Ways to detect
	PortSentry
	Scanlog
	Netcat
	Any intrusion detection system 

