# Lab Prep

## Initial Firewall and Workstation Configuration

This lab was fairly simple, and focused on getting the basics set up for this virtual environment. I set up a PfSense Firewall, and also a Windows workstation. The set up for both was fairly simple - mostly networking and double checking configurations. Additionally, I had to change the hostnames and - for the PC - set up a local admin user account. However, I did have to complete this in multiple steps. I did the initial setup for the firewall, completely set up the PC, and then accessed the firewall through the PC web browser to finalize the setup. Overall, it was a fairly easy lab, and I didn’t run into any difficulties. One thing I would note is that you have to make sure that the firewall is ‘cabled’ correctly with both a LAN and a WAN port before you remote in to begin the actual setup. 

### Default Steps for Setting up Workstation:
1. Change PC name in order to easily identify it
2. Add user accounts
3. Assign user accounts the proper permissions
4. Manually add an IP address, subnet mask, and DNS server if not using DHCP
5. Check network connectivity through ICMP ping or accessing a website

### Setting up a PfSense Firewall
1. Ensure that you have both a LAN and a WAN connection
2. Click the FW name to access the configuration - LAN should be in Network Adaptor 2 and WAN in Network Adaptor 1
3. Login to the FW to assign interfaces - ensure that LAN (em1) has the MAC address of Network Adaptor 2 and that WAN (em0) has the MAC address of Network Adaptor 1
4. Configure IP addresses, default gateways, and DNS using the network information found below. DNS is the same as the default gateway - 10.0.17.2
5. We are not currently using DHCP, IPv6, or HTTP
6. On the PC, access the firewall through the web browser (10.0.5.2)
7. In the system wizard, set up the hostname (fw1-natalie), domain (natalie.local), and DNS
8. On the ‘Configure WAN Interface’ screen, find the option RFC1918 Networks. Uncheck the option “Block private networks from entering via WAN”

### Network Configuration
* WAN Network: 10.0.17.0/24
* FW WAN Address: 10.0.17.109
* FW WAN (Net Adaptor 1): 00:50:56:a1:90:b6
* Upstream Gateway (FW-SYS255): 10.0.17.2
* LAN Network: 10.0.5.0/24
* FW LAN Address: 10.0.5.2
* FW LAN (Net Adaptor 2): 00:50:56:a1:ad:b2
* LAN PC (wks01): 10.0.5.100

## Tech Terms

### DNS

* DNS stands for Domain Name System. It translates domain names - URLs- to IP addresses, allowing humans to more easily browse the internet.
* DNS servers are arranged in a hierarchy. The computer starts by querying the low level servers, and the request is escalated if the servers don’t have the necessary information.
* Although DNS is an essential component of the internet, there are many security risks involved with it.
* DNS is not encrypted, which means that attackers can see and gather information from DNS queries.
* Common attacks include DNS Cache Poisoning - which is used to change URLs in the DNS cache, sending the computer to a malicious site - and DNS hijacking - where the DNS queries are sent to a DNS server that has been compromised or built by the attacker. Both of these attacks can lead to the PC being directed to a malicious site, despite the URL the end user searched being valid.
> Cloudflare, Inc. (2022). What is DNS? | How DNS Works . Cloudflare, Inc. Retrieved September 5, 2022, from https://www.cloudflare.com/learning/dns/what-is-dns/ <

> Cloudflare, Inc. (2022). What is DNS Security? Cloudflare, Inc. Retrieved September 5, 2022, from https://www.cloudflare.com/learning/dns/dns-security/ <

### IPv4 Addressing
* IPv4 addressing is slowly being replaced by IPv6 due to depletion of available public addresses.
* There are two options moving forward - converting to IPv6 or using private addresses internally to the network. The private addresses would then be translated to public addresses using Network Address Translation, or NAT.
* Many people prefer using NAT as a security feature, as it masks the address scheme of the internal network.
* NAT is also available for IPv6 addresses. Additionally, link local addresses - which are shorter and easier to remember and type - can be used on an IPv6 network, although a global address would also be necessary for external routing.
* The biggest con of IPv6 addressing is that the addresses are long. They are easy to mistype, and it can be difficult to remember them. 
* The biggest pro is that there are many more IPv6 addresses, and companies will be able to easily request and receive a block of IPv6 addresses, which is much less possible for IPv4
> Odom, W. (2020). Ccna 200-301: Official Cert Guide. Cisco Press. <

### Firewall Evolution
* Firewalls are a rule based security mechanism. Traditional firewalls can filter based on IP addresses, ports, or protocols. The network administrator must write and deploy the rules for the firewall.
* Firewalls have been combined with other security devices, such as IPSs and IDSs. Intrusion Preventions systems find and block threats by analyzing traffic packets to look for existing threat signatures. They can also use machine learning to recognize threats that don’t have a known signature. Intrusion Detection Systems use the same systems, but only identify and alert about threats, instead of blocking them.
* These advanced firewalls are often referred to as Next Gen Firewalls or NGFWs. NGFWs can use stateful packet inspections, URL filtering, and even application awareness to block attacks on all levels of the TCP-IP model. The advanced features are necessary to combat the ever-evolving stream of malware and attacks.
* New firewalls will focus on updating their malware signatures in real time, to prevent previously unknown attacks. They may also try to be more proactive, preventing attacks instead of simply slowing them down. 
> Palo Alto Networks. (2022). The evolution of firewalls: From packet filtering to machine learning-powered ngfws. Palo Alto Networks. Retrieved September 5, 2022, from https://www.paloaltonetworks.com/cyberpedia/the-evolution-of-firewalls-from-packet-filtering-to-machine-learning-powered-ngfws <

> Cisco. (2022, August 5). What is a Firewall? Cisco. Retrieved September 5, 2022, from https://www.cisco.com/c/en/us/products/security/firewalls/what-is-a-firewall.html <

> Versa Networks. (2022). IDs vs IPS - Differences Between IDS and IPS. Versa Networks. Retrieved September 5, 2022, from https://versa-networks.com/sd-wan/ids-ips.php <


