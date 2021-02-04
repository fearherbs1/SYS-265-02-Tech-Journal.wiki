# Static IPs are annoying so we need a DHCP server!  
We have two options here: Windows Server or Put it on our PF Sense box.

In order to save the load off our windows server I chose to put it on PF Sense. 

To Do this we:  
1.) Sign into Pf Sense   
2.) Navigate to Services ---> DHCP Server  
3.) Enter Our DNS Settings as seen in the photos below  


![](https://i.imgur.com/XUcpOVB.png)

![](https://i.imgur.com/5125btd.png)


4.) Save at the Bottom and we are done! Now our Workstation can get An IP from DHCP

![](https://i.imgur.com/gL1tVz8.png)
