# nmcli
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

