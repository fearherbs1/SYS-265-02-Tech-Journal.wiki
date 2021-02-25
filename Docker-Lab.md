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

## Now we need also will install docker-compose:  
First check for the latest version at the repo here:  
https://github.com/docker/compose/releases  

And add the version number to this command in this case we are using 1.28.4:  

`sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`  

Allow it to execute:  
`sudo chmod +x /usr/local/bin/docker-compose`  

Now we can check our work by running:  
`docker-compose --version`  

 
## Test Container  

Now we will spin up a wordpress container to test our work:  

First make a folder for our project:  
`mkdir my_wordpress/`  

Then make a docker compose file inside that folder:  
`sudo vim docker-compose.yml`

Enter this into that file:  
```
version: '3.3'

services:
   db:
     image: mysql:5.7
     volumes:
       - db_data:/var/lib/mysql
     restart: always
     environment:
       MYSQL_ROOT_PASSWORD: somewordpress
       MYSQL_DATABASE: wordpress
       MYSQL_USER: wordpress
       MYSQL_PASSWORD: wordpress

   wordpress:
     depends_on:
       - db
     image: wordpress:latest
     ports:
       - "8000:80"
     restart: always
     environment:
       WORDPRESS_DB_HOST: db:3306
       WORDPRESS_DB_USER: wordpress
       WORDPRESS_DB_PASSWORD: wordpress
       WORDPRESS_DB_NAME: wordpress
volumes:
    db_data: {}
```

Then we can build and run our prodject:  
`docker-compose up -d`  

We can now access wordpress via the port listed in: `sudo docker ps`  

![](https://i.imgur.com/8NRsopL.png)


