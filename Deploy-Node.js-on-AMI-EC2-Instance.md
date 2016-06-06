We are going to deploy a node.js application using nginx as a reverse web server proxy. I assume this is a newly created instance with no prior configurations. This tutorial is also backend server agnostic; you can use express or what ever server tool is out there for your node.js application.

### Add non-root user to sudoers
`$ sudo adduser <USERNAME> sudo`

### Install nginx
`$ sudo yum install nginx`

### Configure nginx to start on reboot
`$ sudo chkconfig --level 345 nginx on`

### Edit nginx for port forwarding
`$ vim /etc/nginx/nginx.conf`
  ```

```

### Install NVM for node and npm
`$ sudo wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.31.1/install.sh | sudo bash`
* [Check here for details](https://github.com/creationix/nvm)

### Install node v5.9
`$ sudo nvm install 5.9`


### Install npm
* might be installed with current version of node via nvm

