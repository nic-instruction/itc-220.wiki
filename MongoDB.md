Begin by spinning up an f1 micro with Centos 7 as the boot disk. 

Open an ssh connection and then copy and paste all these lines at once onto the command line:
```
echo "[mongodb-org-3.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.2/x86_64/
gpgcheck=1
enabled=1" > /etc/yum.repos.d/mongodb-org-3.2.repo
```

