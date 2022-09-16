## Summary
Our first lab in this course involved NMAP TCP scans. These scans are used to find open ports on devices. They can also be used for network mapping and finding hosts on a network. In particular, we scanned from a Kali Linux machine located on our LANs to an Ubuntu Linux machine located on a different network segment. We were able to verify that two ports were open - port 22 for SSH and port 80 for HTTP. There are many types of NMAP scans, some of which I will explain below.

## A Sample NMAP Scan:
![sec-110 screenshot](https://user-images.githubusercontent.com/112715413/190683529-0acdaec2-82f7-4cb9-b671-9840c7273be2.png)


## NMAP TCP Scan Flags
* TCP Connect Scan (-sT) --> This scan makes a full TCP connection to the targeted device by completing the full 3-way handshake, as opposed to terminating it after the SYN-ACK packet is sent. This scan is useful for unprivileged users, and for IPv6 networks.
* TCP SYN Scan (-sS) --> This is the default NMAP scan option. It starts the TCP three-way handshake, but does not complete it. Instead, it sends an RST packet as soon as it receives the SYN-ACK packet, preventing the devices from fully connecting. This scan is seen as stealthier than the TCP Connect Scan because it does not complete the TCP connection.
* Version and OS Detection (-sV and -A) --> These two scans have overlapping functionalities and can tell you which server, version, and application is running on a particular port. They can also identify OS and host type. This is based off of fingerprints that have been gathered for various devices and services. -A is more robust, and can also perform script scanning and Traceroute. It combines many functionalities to make scans more efficient to perform.
* Specific Port Scanning (-p) --> The -p flag can be used to scan one particular port, by specifying the port number after the flag. Alternately, you could list a series of ports to check (separated by commas) after the flag. To scan all ports, you can add an additional hyphen after the flag (-p-). The precision that this grants can be very useful when checking for specific vulnerabilities and services.

> Lyon, G. (n.d.). Nmap: the Network Mapper - Free Security Scanner. nmap.org. Retrieved September 16, 2022, from https://nmap.org/ 