NOTE: Centos8 is soon to be depreciated!  

# nmcli

This is another command line tool we can use to configure our networking.  
Here are some useful commands:  

Show connections:  
`nmcli con show`  

Show all connections (even disconnected interfaces):  
`nmcli dev status`  

Set static ip:  
`nmcli con mod (interfaceGoesHere) ipv4.addresses x.x.x.x/xx`  

Set static gateway:  
`nmcli con mod (interfaceGoesHere) ipv4.gateway x.x.x.x`  

Set static dns server:  
`nmcli con mod (interfaceGoesHere) ipv4.dns “x.x.x.x”`  

Set addressing setting to static:  
`nmcli con mod (interfaceGoesHere) ipv4.method manual`  

Apply Settings:  
`nmcli con up (interfaceGoesHere)`  

# Cockpit

Cockpit is a gui for our linux server we can use it to manage the server and even other servers.  

To install on Centos we do:  
`sudo yum install cockpit`  
and  
`sudo systemctl enable --now cockpit.socket`  

And then allow it though our firewall with:  
`sudo firewall-cmd --permanent --zone=public --add-service=cockpit`  
`sudo firewall-cmd --reload`  

We Can then access our web interface under https://(serveriphere):9090  

From this interface we can do may things from monitoring server status to joining domains and controlling vms.  

The full docs for cockpit are [HERE](https://cockpit-project.org/guide/latest/)   
and the Guide for RHEL/CentOS is [HERE](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/managing_systems_using_the_rhel_8_web_console/index) 

What the WebUI Looks Like:  
![](https://i.imgur.com/xlRmVmF.png)  


Installing the Dashboard Module:
`sudo dnf install cockpit-dashboard`  

This module allows us to add other servers so we can see all of our servers on one screen.  

Example:  
![](https://i.imgur.com/TJC64eH.png)  


Note on Joining AD Domins via the Join Domain Button:  

For some reason I could not login with my ad creds after joining the domain this way.  
In order to fix this I added:
`ad_gpo_access_control = permissive` to `/etc/sssd/sssd.conf`
and restarted sssd  

Also to make all domain admins Sudo users do this:  
`visudo`   
and add this line:  
`%Domain^Admins ALL=(ALL) ALL`  




