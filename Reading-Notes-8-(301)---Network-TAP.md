lex WIse
12/21/2022

# How to capture network traffic: port mirroring 

Port mirroring, also known as network traffic mirroring or port monitoring, is a technique used to capture and analyze network traffic on a network switch. Here's how to set up port mirroring:
Determine the port that you want to mirror, as well as the port or device that you want to use for capturing the mirrored traffic.
Configure the switch to enable port mirroring. This may involve using a command-line interface (CLI) or a graphical user interface (GUI) to access the switch's configuration settings.
Specify the source port or ports that you want to mirror, as well as the destination port or device that will receive the mirrored traffic.
Configure the device or software that you are using to capture the mirrored traffic. This may involve installing and configuring a network sniffer or other traffic analysis tool.
Start capturing the mirrored traffic and analyze it as needed.
Note that port mirroring is typically used for network troubleshooting and analysis, rather than as a long-term monitoring solution. It can also be resource-intensive and may affect network performance, so it should be used sparingly and only when necessary.

# Advantages
	Low Cost
	Can be used remotely
	The ONLY way to capture intra-switch traffic.
	Can capture traffic on several ports at once.

# Network TAP
	A network TAP is a device that allows you to monitor and access data passing through a network. It is often used by network administrators to monitor traffic, troubleshoot issues, and perform security assessments. Network TAPS are typically installed inline in a network cable, allowing them to passively capture and transmit data without disrupting the flow of traffic. Some network taps also have the ability to manipulate or inject data into a network which can be useful for testing or simulation purposes 

# Advantage of TAPS
	No risk of dropped packets
	Monitoring of all packets
	Provides full visibility
# Drawbacks of TAPS
	The device may need two listening interfaces for the analysis
	Costly
	No visibility on intra-switch traffic
	Not appropriate for the observation of a narrow traffic range

Cite:
	https://accedian.com/blog/capture-network-traffic-span-vs-tap/


	


