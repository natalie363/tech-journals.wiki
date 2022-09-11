# DNS and the ADDS Role

## Configuring an Active Directory server and adding DNS to it

This lab focused on the initial set up of an Active Directory server, and on adding in DNS. For the most part, it was fairly straightforward. However, I did have difficulty in two places. The first place was when I was creating a PTR record for a pre-existing host. I was initially unable to locate the host in the file system in order to add the PTR record. However, I was eventually able to locate it and add the record in. The second place I had difficulty was when I was testing the network configuration. I was able to ping and perform nslookups on all devices, but I noticed that some of the records were pointing to forest.natalie.local, as opposed to ad01-natalie.natalie.local. Additionally, when I attempted to run the command nslookup natalie.local, it returned the proper server name, but not an IP address. While troubleshooting, I found that there were two servers appearing in the DNS section of my server. Only one showed the FQDN of my server. A quick search showed that this is a known issue, and that one can delete the extraneous server without issue. After doing so, I found that nslookups properly resolved the server name, and that a nslookup of natalie.local returned both the proper hostname and the proper address.

### Active Directory
* Active Directory is a Microsoft proprietary service used (on a basic level) to manage user accounts and permissions.
* A network administrator may use Active Directory to create user accounts, assign permissions, add accounts to user groups, and reset passwords.
* It can be used to join workstations to a domain, meaning that anyone with an account on that domain can sign into the device.
* Additionally, Active Directory can provide one of the fundamental principals of cybersecurity - AAA.
* AAA stands for Authentication, Authorization, and Accounting. When someone tries to log in, their password is checked against the one in the AD server. That is authentication. When that logged in person tries to access a particular service, AD may check their user group and settings to see if they are allowed to. That is authorization. Finally, AD has logs of who accessed what machine and when. The information that one could find by auditing an AD server provided accountability.  
> Microsoft. (2012, July 2). What’s New in Active Directory Domain Services (AD DS) in Windows Server 2008 R2: Active Directory Administrative Center. Microsoft Docs. Retrieved September 10, 2022, from https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-r2-and-2008/dd378856(v=ws.10) <

### DNS and Active Directory
* When you promote an AD server to a domain controller, DNS becomes an inseparable part of the server. 
* DNS resolves hostnames into IP addresses so that hosts can transmit packets across the network when the IP address is initially unknown.
* DNS operates on Layer 7 - the application layer - of the OSI model and uses port 53 for both TCP and UDP.
* DNS servers are arranged in a hierarchical structure, and subdivided by domain type (such as .com, .edu, or .gov). The highest level is known as Authoritative Domain servers, and can be used to resolve any domain name in their jurisdiction.
* Types of DNS records include A, AAAA, PTR, and CNAME, among many others. A and AAAA resolve names to IPv4 and IPv6 addresses respectively. PTR records are used for inverse lookups. They resolve an address to a hostname. Finally, CNAME records are used to create aliases, basically saying that PC02 is the same thing as PC01, and that both use a particular IP address.
> Microsoft. (2022, January 11). Domain Name System (DNS). Microsoft Docs. Retrieved September 10, 2022, from https://docs.microsoft.com/en-us/windows-server/networking/dns/dns-top <