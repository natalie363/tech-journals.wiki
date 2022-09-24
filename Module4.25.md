# Securing SSH
Allowing the root account to access a console via SSH is a large security risk. Port 22, the port over which SSH protocol communicates, is typically open. This means that it is frequently targeted in attacks. Since the root account has full control over a system, it is imperative that the root account doesn't have access to the terminal over SSH.

## Steps to Secure SSH 
* Access the SSH config file with the command **sudo vi /etc/ssh/sshd_config**
* Locate the line that reads **#PermitRootLogin yes**
* Change it to read **PermitRootLogin no**
* Remember to remove the hashtag to uncomment it and allow the command to take effect
* Reload the SSH module with the command **sudo systemctl restart sshd.service**
* Test the effects 

## Checking the Log
* You can check the event log to see if the command is blocking Root login or if there have been attempted logins
* The logs are located in the file **/var/log/secure**
* Locate the relevant ones with the command **cat /var/log/secure | grep "not met"**


### A Blocked Login Shown in Log
![image](https://user-images.githubusercontent.com/112715413/192071243-88700283-593e-4198-a08e-b17dc5def322.png)
