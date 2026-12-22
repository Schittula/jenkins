
Partition the disk
```
growpart /dev/nvme0n1 4

lvextend -L +10G /dev/mapper/RootVG-varVol
lvextend -L +10G /dev/mapper/RootVG-rootVol
lvextend -l +100%FREE /dev/mapper/RootVG-homeVol

xfs_growfs /
xfs_growfs /var
xfs_growfs /home
```

Installation commands from Jenkins official doc 
                                            
sudo rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key

sudo wget -O /etc/yum.repos.d/jenkins.repo \
https://pkg.jenkins.io/rpm-stable/jenkins.repo

sudo yum upgrade -y

sudo yum install fontconfig java-21-openjdk -y

sudo yum install jenkins -y

sudo systemctl daemon-reload

sudo systemctl enable jenkins

sudo systemctl start jenkins

sudo systemctl status jenkins

#### Plugins:
* Stage view

#### Master Agent Architecture
* Create credentials to connect agent
* Install Java in agent
* Select Non verification strategy
