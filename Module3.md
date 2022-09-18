## Lab Three: Linux
This lab was fairly straightforward. I completed initial setup for a DHCP server by configuring the network information using the nmtui application, adding a privileged user, and changing the hostname. I also had to ensure that there were A and PTR records in the DNS server. After testing those settings, I worked on familiarizing myself with the CentOS Linux distribution. Although I have previously worked with Rasbian Linux in Raspberry Pis and Ubuntu, I had not previously used CentOS. It was largely the same commands, with some small differences.

## Steps for Basic Set-up
1. Wire the devices to the proper networks
2. Set up IP address and subnet, along with DNS server (using nmtui)
3. Change device name (using nmtui)
4. Set up user accounts and grant privileges
> adduser (username)

> passwd (username) 

> usermod -a -G wheel username 

5. Create DNS A and PTR records in the DC
6. Reboot and test all configurations

## Network Configuration
1. **nmtui** command to bring up setup wizard
2. Edit a Configuration
3. ens192
4. Add IP Address - 10.0.5.3/24
5. Add gateway - 10.0.5.2
6. Add DNS and Domain - 10.0.5.5, natalie.local
7. Return to the nmtui home screen and select Set System Hostname
8. Set the hostname and return to CLI
9. Reset the network configuration using **systemctl restart network**
10. Check results using **ifconfig**

## Useful Linux Commands
* ctrl + l --> Clears the CLI
* grep --> This command allows you to search a text file for a given word, and highlights the results
* kill --> This allows you to manually close unresponsive programs
* vi --> Allows you to access and edit text files
* sudo --> Elevates permissions
* yum --> Used to install updates and packages
* man hier --> Gives descriptions of directories
* pwd --> Shows current directory
