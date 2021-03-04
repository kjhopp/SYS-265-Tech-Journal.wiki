# Configuration

## Information
hostname: docker01-katie
IP address: 10.0.5.2
user: katie
operating system: Ubuntu 20.04

## How to set a Static IP on Ubuntu Using Netplan
* To access the configuration file using netplan with `sudo vi /etc/netplan/00-installer-config.yaml` and enter the following information:
![image](https://user-images.githubusercontent.com/56058382/109734223-a80e1600-7b8e-11eb-8bb2-0f5fd393d1f2.png)
* After you edit the file run this command: `sudo netplan apply`

## How to Add Users on Ubuntu
* `sudo add user katie`
* `sudo usermod -aG sudo katie` -- this will add the user to the sudo group

## How to Change Hostname on Ubuntu
* `hostnamectl set-hostname katie` -- permanently change the hostname
* `hostnamectl` -- make sure the hostname was changed
* `reboot` -- make sure to reboot after making the changes

## Add A and PTR records to DNS and disable remote root SSH

# Installing Docker

* `sudo apt update` -- update the existing list of packages
* `sudo apt install apt-transport-https ca-certificates curl software-properties-common` -- prerequisite packages that will let apt use packages over HTTPS
* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -` -- add GPG key for the Docker repository onto our system
* `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"` -- add docker repository to the APT sources
* `sudo apt update`
* `sudo apt install docker-ce` -- install docker
* `sudo systemctl status docker` -- check to see if it is running
* `sudo usermod -aG docker ${USER}` -- add username to the docker group
* log out and back in -- then type `su - ${USER}`
* `id -nG` -- will confirm that the user is added to the docker group

# Docker Hello-World

* `docker pull busybox`
* `docker run busybox`
* Should get the following output:
![image](https://user-images.githubusercontent.com/56058382/109736727-cb3ac480-7b92-11eb-96ea-c1184dadec5e.png)

# Install Docker-Compose
* `sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`  --downloads the 1.27.4 release of docker compose
* `sudo chmod +x /usr/local/bin/docker-compose` -- set the permissions to make sure the docker-compose command is able to be executed
* `docker-compose --version` -- will verify that the installation was executed successfully

# Docker Arch Linux Container

The following commands will:
* Print out the current version of Ubuntu on docker01.
* Print out the current version of docker01's linux kernel.
* Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt.
* Print out the kernel being used by the Ubuntu container.
![image](https://user-images.githubusercontent.com/56058382/109737468-1e614700-7b94-11eb-8aab-75272b5f682f.png)

# Docker Web Application and Docker Networking

* docker run -d -P training/webapp python app.py
* allow port 32768/tcp on firewall with the command: `sudo ufw allow 32768/tcp`
* go to site: http://docker01-katie:port that is found under the command `docker ps`
* `docker stop "name of port on docker ps"`

# Dockerized Wordpress

* create new directory for the project: `mkdir /my_wordpress`
* then change into that new directory: `cd /my_wordpress`
* create a docker-compose.yml file with the following inside: 
![image](https://user-images.githubusercontent.com/56058382/109893409-9c3b5600-7c59-11eb-9c17-af9066588737.png)
* For the above I used SCP to put the file I copied into my home directory and then moved it to my /my_wordpress directory as docker-compose.yml
* run `docker-compose up -d`
* go to HTTP://docker01-katie:8000
