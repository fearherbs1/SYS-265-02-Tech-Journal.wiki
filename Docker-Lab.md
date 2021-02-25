# In this lab we will be doing some work with docker containers!

## Setting up our machine that will run out containers.

This machine is running ubuntu instead of our usual centos so setting up our networking and user account is a bit different:  

### Networking:

`sudo vim /etc/netplan/00-installer-config.yaml`  

Then we change the config to this:

```
network:
  ethernets:
    enp0s3:
      addresses: [10.0.5.12/24]
      gateway4: 10.0.5.2
      nameservers:
        addresses: [10.0.5.5, 10.0.5.2]
  version: 2
```

And then apply our settings with:  
`sudo netplan apply`  

To edit our hostname we do:    
`sudo vim /etc/hostname`  
change the value, then reboot.

### Sudo User:
`adduser thomas`  
`usermod -aG sudo thomas`  

Now we have our sudo user!

## Now it's time for docker!

Install some dependencies:   
`sudo apt install apt-transport-https ca-certificates curl software-properties-common`  

Add the GPG key for the docker repo:  
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`  

Add the docker Repo to APT:  
`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`  

Update our sources:  
`sudo apt update`  

Install Docker:  
`sudo apt install docker-ce`  

Docker should now be running!    
`sudo systemctl status docker-ce`  


