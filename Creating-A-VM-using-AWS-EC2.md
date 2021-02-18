# Today we will leverage the cloud by using AWS
## Creating our Linux VM
First we log into our web portal and launch a virtual machine:  
![](https://i.imgur.com/fqBkc8i.png)

For our vm we are going to use Ubuntu Server 20.04 LTS  

![](https://i.imgur.com/MLJYPZm.png)

Then the t2.micro instance with 1 vcpu and 1gb of ram:  

![](https://i.imgur.com/yg6qhK5.png)  

Then We can click review and launch at the bottom and then Launch

It will then ask us to create a ssh keypair.  

we will select new keypair, name it and then download the ssh keys.    
**These are what's used to remote into your server do not lose them!!**  

![](https://i.imgur.com/sFrMVsc.png)  


Now we can launch our instance!   

![](https://i.imgur.com/W2C50UT.png)

To view our IP we click view instances and look at the instance we just created:  

![](https://i.imgur.com/rvK3ksa.png)  

Now using a ssh program that supports Key Based Auth, we can use enter the vm!  

![](https://i.imgur.com/NAcB4Bp.png)


![](https://i.imgur.com/Abod7AY.png)

## Creating our Windows VM

Now going back to the same menu we are going to select a windows vm instead this time:  

![](https://i.imgur.com/1LaPiVb.png)  


Now we use the default values until we reach step 6:  

Here we select the security group we used before:

![](https://i.imgur.com/5JubCHh.png)


Use our existing keypair and launch the instance  


Go back to our Security Group and add port 3389 to our security group:

![](https://i.imgur.com/hOXAbWj.png)

Now to get our windows password we select our vm and click the get windows password via the dropdown:

![](https://i.imgur.com/AExJw4Y.png)

Enter our private key and we now have our windows password!


Now we can RDP into our windows Box!


![](https://i.imgur.com/SQ719LT.png)

## Reflection:

AWS is super cool. There is tons of options for instances you can spin up for almost everything. It is super eazy controllable and fast to set up. The pricing also seems competitive. I may use it for some of my projects in the future.
