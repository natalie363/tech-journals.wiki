In this surprise assignment, we found that the DHCP server had magically vanished! We had a time limit to rebuild it as a Windows DHCP server. This process is documented here.

## Step One: Minimize Downtime
Without a DHCP server, hosts cannot connect to the internet. To minimize downtime and end-user impact, manually assign IP addresses where feasible before beginning to troubleshoot or build a new server.

## Step Two: Troubleshoot
* We added a DHCP role to a pre-existing Windows Core fileserver
* In Active Directory, install the DHCP Server role on the fileserver
* Install DHCP Server Tools Feature on AD to get a GUI (I chose to configure in Powershell because Powershell is cool)

### Configuring the Server
* Add-DhcpServerv4Scope -Name "natalie.local" -StartRange 10.0.5.150 -EndRange 10.0.5.175 -SubnetMask 255.255.255.0 
> * This sets your address scope and subnet
* Set-DhcpServerv4OptionValue -DNSServer 10.0.5.6 -DNSDomain natalie.local -Router 10.0.5.2
> * This sets your domain, DNS server, and Default Gateway Address
* Set-DhcpServerv4Scope -LeaseDuration 0.12:00:00
> * Lease Duration takes days.hours:minutes:seconds

## Step 3: Test
* Run ipconfig /release and ipconfig /renew on a PC
* If it works, you can verify by entering DHCP Server tools on the DC and looking at the address leases
![image](https://user-images.githubusercontent.com/112715413/198112517-a4090194-12af-45a3-ab9f-00b5303ea93f.png)

