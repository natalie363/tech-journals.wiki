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






