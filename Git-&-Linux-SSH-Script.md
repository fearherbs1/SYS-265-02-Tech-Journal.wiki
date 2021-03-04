# Git



# SSH Script
In order to create our ssh users fast and effectively I create a script to do so:  

```
#!/bin/bash
USER="$1"
CURRENTUSER="$2"
sudo useradd -m -d /home/${USER} -s /bin/bash ${USER}
sudo mkdir /home/${USER}/.ssh
sudo cp /home/${CURRENTUSER}/SYS-265-02-TechJournal/linux/public-keys/id_rsa.pub /home/${USER}/.ssh/authorized_keys
sudo chmod 700 /home/${USER}/.ssh
sudo chmod 600 /home/${USER}/.ssh/authorized_keys
sudo chown -R ${USER}:${USER} /home/${USER}/.ssh
```

It has two arguments, the first is the name of the user you want to create and the second is you username (so the script can find the public key file)  
