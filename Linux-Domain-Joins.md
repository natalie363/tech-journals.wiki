Active Directory is an important service because it allows computers to be managed by a central location. Additionally, it allows group policies and user accounts to be propagated throughout the domain, and applied to each joined machine. We previously had only joined Windows devices to Active Directory. However, in this lab, we added our new CentOS Linux web server to the domain. It turned out to be a fairly simple process - after configuring the basics (internet connectivity, network settings, user accounts, hostname, etc), we used **realmd** to join the PC. Realmd does have several programs that it relies on to function (known as dependencies), so we had to install those first.

## Time Synchronicity
Active Directory is reliant on time stamps for authentication and for replication. If a device is in a different time zone or the times aren't synchronized correctly, then the domain may not be available for logins. Therefore, it's important to synchronize the times before joining the device to the AD domain.
* Time and date are controlled through **timedatectl**
* To get a list of timezones, use **timedatectl list-timezones | grep (in this case, America or whatever country you would like)**
* To set a timezone, use **timedatectl set-timezone America/New_York (or other preference)**
* This should automatically sync with the time servers via NTP (Port 123 UDP)
* You can confirm with the command **timedatectl** or simply with **date**

 
## Commands to Join Linux Machine to Domain
* sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
> * This installs Realmd, which is the application used for domain joining
> * The other installed programs are dependencies for Realmd, which are required for proper functionality
> * The **-y** flag automatically answers yes to installing the programs, basically meaning that you do not have to confirm each install
* sudo realm join --user=[insert your-domain-admin-username @yourdomain.local] [insert yourdomain.local]
> * This asks to join the specified domain, using a domain admin account
> * It will prompt you for two passwords - your Linux Admin to use Sudo and your domain admin to authorize the computer to join the domain
* realm list
> * This displays the joined domain
