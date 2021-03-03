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