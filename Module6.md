In this module, we had to rebuild our environments from scratch after they were wiped away. We had a 24 hour time limit, in order to simulate SLAs and industry style deadlines. Contained here is my anticipated workflow, and general information about the original environment that we completed.

## The Firewall
* Set interfaces in VSphere
* Link interfaces to em0/em1
* Set IP Addresses
## WKS01
* Set interface in VSphere
* Networking! IP Address, Subnet, DNS, Default Gateway. DNS/Gateway are both the LAN FW interface
* Change Windows hostname
* Add -loc user account and convert it to admin

Access FW from web browser
> * Set domain name
> * Allow RFC 1918 to allow private addresses from the WAN interface to communicate
> * Change hostname
> * Set DNS as 8.8.8.8
## Active Directory
* Set interface in VSphere
* Hostname, IP, Subnet, DNS, Gateway
* Create -loc account and convert to admin

Enter Server Manager
* Make AD discoverable when prompted
* Download/install ADOS
* Promote to Domain Controller - make sure hostname/networking is set up properly first!
* Create regular and admin accounts - admin in Domain Admin group

Set Up DNS
* Create reverse lookup
* Add 'A' records for FW and WKS
* Ensure that the PTR records have been generated

On WKS:
* Change DNS from FW to AD server
* Join the domain
## DHCP
* Set interface in VSPhere
* Set IP, DNS, and Hostname with nmtui
* Create a user account and elevate to Wheel
* Reboot

On AD01 
* add the DHCP server A and PTR records

Installing DHCP
* sudo yum install dhcp
* Edit dhcpd.conf file
> * netconfig with IP, Subnets, Routers
> * Address range
> * Domain name and nameserver
> * Lease times if applicable
* In regular console, use enable command to start on boot
* Start service
* firewall-cmd --add-service=dhcp --permanent - Allows IPv4 communication, and saves it permanently
* Reload FW 

On WKS01
* Set Windows to use DHCP
* ipconfig /release and ipconfig /renew

## Important Notes
* If you have communication one way but not the other, check the firewall
* Use --permanent flag on firewall
* Ensure all DNS records are up to date in AD
* May have to manually enable network discovery in AD if you can't click it in time

## The Original Network Map
![image](https://user-images.githubusercontent.com/112715413/192930076-0853cf4a-e936-490d-b546-820798f0e03b.png)
