# Lab 0
In this lab we will be doing a basic setup of our boxes inside a windows active directory environment.

# Box 1 Windows AD Server (ad01-thomas)
* This first box will run windows server core 2019, unlike last year where we used normal windows server.
* It has A IP of 10.0.5.2/24
* The services It will be running are:
   1. DNS
   2. DHCP
   3. Active directory domain controller

# Box 2 PfSense
* Our second box is our router, running PFsense a router OS based on FreeBSD
* WAN IP: 10.0.17.116/24
* LAN IP: 10.0.5.2/24
* The services It will be running are:
   1. Routing
   2. NAT

# Box 3 Management Windows Server
* Our Third box is running windows server 2019 standard
* This will have a GUI and we will use it to manage our Windows Server Core.
* It is joined to the domain created by our domain controller.
* IP: 10.0.5.10
* The services It will be running are:
   1. Windows Server AD Remote Management Tools.

# Box 4 Windows 10 Client
* Our Final Box (for now) is running windows 10 pro
* It will be used to simulate a client computer in our infrastructure
* It is joined to the domain created by our domain controller. 
* IP: 10.0.5.100 
* It will not be running any services.



# 3 Terms / Topics

## 1.) Structure of the Get-DnsServerResoucre Record
This was something I had to research in order to list all of my PTR records for one of the lab questions. 
After consulting [Microsoft's Documentation](https://docs.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverresourcerecord?view=win10-ps)
I was able to find the commands structure to craft the right command for PowerShell.
```
Get-DnsServerResourceRecord
   [[-Name] <String>]
   [-ComputerName <String>]
   [-ZoneName] <String>
   [-Node]
   [-ZoneScope <String>]
   [-VirtualizationInstance <String>]
   [-RRType <String>]
   [-CimSession <CimSession[]>]
   [-ThrottleLimit <Int32>]
   [-AsJob]
   [<CommonParameters>]

```



