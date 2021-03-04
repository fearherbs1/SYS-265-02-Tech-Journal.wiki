# Git
Git is quite the amazing tool its like google drive but 10x cooler.  

some of the more useful commands I learned are:

`git clone` clones git repo    
`git commit -a` commits all changed files in a repo    
`git config --global user.name "username"` adds you username to github config    
`git config --global user.email "email"` adds you email to github config  
`git push` pushes changes    
`git remote add origin (githublink)` add origin for an existing remote repo (github in this case)  
`git status` check status of repo     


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

For the key authentication to work we had to create rsa keys.  
This was done with:
`ssh-keygen -t rsa -C "sys-265"`    

