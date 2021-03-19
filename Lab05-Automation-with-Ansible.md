# Automation with Ansible

## Setup/Configurations:
*  **controller01-katie:** (Ubuntu) 10.0.5.90
*  **ansible1-katie:** (CentOS 7) 10.0.5.91
*  **ansible2-katie:** (CentOS 8) 10.0.5.92

*  make sure to add A and PTR records
* `systemctl restart NetworkManager` will restart network on CentOS 8 
*  On controller-katie -- two sudo users -- katie and deployer
*  On ansible1 and ansible2 -- sudo user -- deployer and make sure the passwords are the same

## Installing Ansible
`sudo apt install ansible sshpass python3-paramiko`
* create a /etc/sudoers.d/sys265 on ansible1-katie, anisble2-katie, and controller-katie with the following contents:
![image](https://user-images.githubusercontent.com/56058382/111727307-08fd4580-8841-11eb-95fa-8cd2fb306910.png)
* create a RSA keypair with a passphrase 
`ssh-keygen -t rsa -C "sys265"`
* copy the keys over to ansible1-katie and ansible2-katie:
`ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible[1 and then 2]-katie`
* first ssh into ansible1-katie and then ansible2-katie with the password first
* test passwordless login with `ssh ansible[1 and 2]-katie`

## First Run
* set up directory hierarchy and inventory file on controller-katie
`mkdir -p ansible/roles`
`cd ansible/`
`echo ansible1-katie >> inventory.txt`
`echo ansible2-katie >> inventory.txt`
`ansible all -m ping -i inventory.txt` this should output a success
this is the executed command I chose:
![image](https://user-images.githubusercontent.com/56058382/111728727-d99c0800-8843-11eb-8100-03efa805dd44.png)



##  Issues with the Lab
* Typos in the yaml file got me this lab
* I had two wks01-katie under DNS Manager and that was causing an error at deliverable 11, but I had to delete the incorrect PTR record to get that to work

