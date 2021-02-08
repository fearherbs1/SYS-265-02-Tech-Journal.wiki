# SNMP
In order for our future TIG stack to operate (Telegraph, Influx DB, and Grafana) we need to supply it with data. we will be using SNMP to do so.  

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

