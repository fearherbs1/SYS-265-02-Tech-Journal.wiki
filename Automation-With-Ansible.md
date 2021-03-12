# Prepare our Hosts and Controller:

## Controller:
Note: Our controller is running Ubuntu Server 20.04 LTS  

Create a deployer user and give it root access:  
`sudo adduser deployer`  
`sudo usermod -aG sudo deployer`

Install ansible with:  
`sudo apt install ansible sshpass python3-paramiko`  

Generate an ssh key to use when we log into systems:
`ssh-keygen -t rsa -C "{key comment goes here}"`  

Copy that key to all of your linux systems:  
`sudo ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@{IP OR HOSTNAME HERE}` 


## Linux:
Note: Our nodes will be running Centos, but it should not matter the distro besides the commands for creating a user.  

Add a deployer user that ansible can use and give it root access:
**MAKE SURE TO MAKE THE PASSWORDS THE SAME ON EVERY NODE**  

`sudo adduser deployer`  
`sudo passwd deployer`
`sudo usermod -aG wheel deployer`  
 
Now we will create a file that will allow our deployer user to elevate to root without a password:  

`sudo vim /etc/sudoers.d/ansible`  

Add the following line:  

`deployer          ALL=(ALL)          NOPASSWD: ALL`

## Windows:

