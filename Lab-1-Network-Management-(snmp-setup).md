# SNMP
In order for our future TIG stack to operate (Telegraf, Influx DB, and Grafana) we need to supply it with data. we will be using SNMP to do so.  

# New Boxes!
With this Lab 2 new boxes are added to our network.  
Web01-thomas and nmon01-thomas  

We give these boxes IP addresses of 10.0.5.200 and 10.0.5.11 respectively  

# FW01 SNMP
To configure SNMP on our PfSense box we need to navigate to services -> SNMP and configure our options, save then reload the service with the circular arrow at the top:  

![](https://i.imgur.com/LykJG4d.png)

Before we can view our SNMP data we need something to view it with  

we issue the following command on nmon-01  
`sudo yum install net-snmp-utils -y`

we can now check for the snmp data using nmon01!  

`snmpwalk -Os -c SYS265 -v2c fw01-thomas`

![](https://i.imgur.com/HYtSKlo.png)

# Web01-SNMP

Next up is our web server  
first we install a snmp client with:  

`sudo yum install net-snmp-utils net-snmp -y`

And then edit our config as shown:  

![](https://i.imgur.com/nYVkQVU.png)

Allow the service through the firewall:  
`sudo firewall-cmd --permanent --add-port=161/udp`  
`sudo firewall-cmd --reload`

Boom! now we can query web01 for snmp data:  

![](https://i.imgur.com/yDKpynj.png)

# AD-01 and mgmt01

First we Install the SNMP service on our server using remote administration from mgmt01:  

![](https://i.imgur.com/6OMQCqm.png)

After that Install the SNMP tools on MGMT01: 

![](https://i.imgur.com/HkaTkLX.png)

Then we need to enable a firewall rule on ad01 using a remote PowerShell session:  
`Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True`  
This allows us to manage the snmp service

We can now go through remote computer management and setup our snmp service:  
![](https://i.imgur.com/a53iCwY.png)  

Once We Restart the SNMP Service on ad01 we are good to view the data!

![](https://i.imgur.com/ZvgYkaU.png)  


# Three Learned Topics
1.) While I somewhat knew of SNMP I did not know the security implications of using older versions. With the way it is set up here, we can capture the packets in and see our community id in cleartext! Not very secure!

2.) It took me some clicking around but after a bit I was able to find where the SNMP tools feature was listed on the add roles and features wizard. It was under feature remote administration tools. 

3.) After some searching we decided to use [Grafana Influx DB and Telegraf](https://techexpert.tips/grafana/grafana-monitoring-snmp-devices/) for our network monitoring project. This allows us to create cool graphs and alerts for our SNMP data. https://techexpert.tips/grafana/grafana-monitoring-snmp-devices/ 




