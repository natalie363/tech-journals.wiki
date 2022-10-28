The majority of this lab focused on setting up a web server. To do this, I had to install httpd and allow it through the firewall, and then configure the main landing page in PHP. I will lay out the steps below.

## Web Server Configuration
This assumes that all networking, hostnames, and basic accounts are set up and functional.
* Install httpd to enable web services
> * `sudo yum install httpd`
* Add ports 80/tcp and 443/tcp to the firewall to allow access to the httpd services
* Remember to include the --permanent flag to leave the ports open permanently on the firewall
> * `sudo firewall-cmd --add-port=80/tcp --permanent`
> * `sudo firewall-cmd --add-port=443/tcp --permanent`
* Be sure to restart the firewall service to have these commands take effect
* Enable httpd to allow it to automatically start when the server restarts or powers on
* Start httpd
> * `sudo systemctl enable httpd`
> * `sudo systemctl start httpd`
* Test the configuration by browsing to the webserver's hostname on another PC
### The Result of Testing a Newly Installed Web Server
![image](https://user-images.githubusercontent.com/112715413/198446876-b7af704d-e1d5-418c-a281-a2736e8802ea.png)


## Creating Web Server Pages
* The pages accessible through the web server are located in the directory **/var/www/html/**
* After accessing that directory, you can write files in HTML or PHP, just make sure you give the new file the proper file extension
* To access the newly created page via web server, go to **server-name/file_name.extension**. In this case, that would be **web01-natalie/index.php**
### A Sample PHP Code and the Resultant Webpage
![image](https://user-images.githubusercontent.com/112715413/198447403-6abefa07-322b-40df-9d7a-35816549ee7e.png)
