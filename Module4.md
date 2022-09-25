## Lab 4 - Setting Up DHCP in a CentOS server
This lab was fairly straight forward. We accessed the CentOS DHCP server through SSH, and configured it to extend leases. I chose to use SSH through Powershell, but I also could have accessed it through PuTTY (downloaded from Internet Explorer on the AD Server). I installed the DHCP server package using **sudo yum install dhcp**, then entered the privileged sudo -i mode. From there, I edited the configuration file with the command **vi /etc/dhcp/dhcpd.conf** and added the network configuration and lease times. It's important to remember to stop and restart the system each time you edit this file to allow the commands to take effect. Additionally, enable the system to start at boot (VERY IMPORTANT) with the command **systemctl enable dhcpd**. Next, we need to allow the server to receive DHCP requests. This is done via the command **firewall-cmd --add-service=dhcp --permanent**. The permanent flag is important because it saves the configuration, even if the system restarts. It's also important to note that you must reload the firewall for these changes to take effect. Your firewall should now be able to grant IP addresses to requesting clients.


## Lease Times
To edit the default and max lease times:
* Enter the file **/etc/dhcp/dhcpd.conf**
* **sudo vim /etc/dhcp/dhcpd.conf**
* These commands go within the network command block
* **default-lease-time** (time in seconds);
* **max-lease-time** (time in seconds);

To ensure the command takes effect:
* **systemctl stop dhcpd**
* **systemctl start dhcpd**

### Finalized Config File:


![image](https://user-images.githubusercontent.com/112715413/192001085-b915b2d3-ea6e-4b3d-8754-5859137d5584.png)


## Exploring DHCP in Wireshark
### APIPA Addresses
* APIPA stands for Automatic Private IP Addressing
* These are addresses in the subnet 169.254.0.0/16
* They are assigned when a host doesn't have an IP assigned manually or by DHCP
* APIPA addresses are able to communicate on the local LAN, but not on WANS or external LANS

If you see an APIPA address, and believe that you have configured DHCP correctly, there are several troubleshooting steps to take: 
* **ipconfig /release** and **ipconfig /renew** are always a good first step
* Check the network configuration! It never hurts to doublecheck the easy stuff
* Ensure that your server is on and has network connectivity
* If these steps fail, doublecheck your server configuration and (if possible) restart


**An Example of APIPA Addresses in Wireshark:**

![image](https://user-images.githubusercontent.com/112715413/192106928-c1bb7be0-42b9-4f0b-9d7a-ef01951ebeae.png)


### DHCP Packets
* DHCP Discover Packet: This is a broadcast packet sent by the PC, attempting to locate the DHCP server in order to get an IP address 
* DHCP Offer Packet: The DHCP server responds a unicast packet, giving a temporary IP address
* DHCP Request Packet: The PC responds with a broadcast Request packet, asking to keep the IP address that they were offered by the server
> * This packet is a broadcast in case there are multiple DHCP servers on the network
> * When that occurs, the PC accepts the first address that is offered to it
> * However, it must notify both servers as to which IP address it is accepting, so that they can both update their records accordingly
* DHCP ACK Packet: The server responds with a unicast packet, allowing the PC to keep the address and giving other network information

**A Wireshark Capture of DHCP Packets:**

![image](https://user-images.githubusercontent.com/112715413/192107578-f5717dbe-acb3-4f61-8c0f-76721a34db05.png)

### What Does DHCP Provide?
* IP Address
* Subnet mask
* DHCP Server Address
* DNS Server Address
* Default Gateway
* Domain Name
* Lease Time

This information is sent in the final packet of the DHCP process, the ACK packet.

**A Wireshark Capture of ACK Packet Data:**

![image](https://user-images.githubusercontent.com/112715413/192163106-6782580b-5b9d-4310-b37d-5ca3fdfd6b0a.png)


### DHCP Relays
* DHCP relays are used when the DHCP server is located on a different subnet than the requesting host
* This allows there to be one server per network, instead of one per subnet
* The router would be configured to forward the DHCP packets through to the server, or to the next-hop router
* The DHCP server could then provide addresses for multiple subnets

**Relay Section of DHCP Packet (via WireShark):**

![image](https://user-images.githubusercontent.com/112715413/192165226-007b87b1-df26-458f-a505-b888719a066d.png)

