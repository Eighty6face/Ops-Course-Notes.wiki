Alex Wise
12/14/2022

# CIDR Block notation 

A CIDR is simply a block of IP addresses developed for use while creating a network.without being wasteful. An IPV4 is usually represented by an 8-bit decimal number (Example 127.0.0.0) and all four octets add up to 32 bits for a range of 0.0.0.0-255.255.255.255 and after the final digit, a “/” represents how many bits make up the mask

	10.0.0.0/16 mean half of the available bits are being used.(8 bits per decimal point)
32 X .5=16. The above IP address gives us a range of 10.0.0.0-10.0.255.255 as the first two digits are masked (Do not change and used 16 of the available 32 bits) THEREFOR 10.0.0.0/16 gives a CIDR range of 65,536 (or 2 to the 16th power) Ip Addresses

If you wanted half of that range the input would be 10.0.0.0/17….WHAT
	The larger the mask the smaller the range……

Gonna have to pay real attention today lol
