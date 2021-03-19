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
* add [webmin] above ansible2-kate in the inventory.txt
* now you should be able to run the command: `ansible webmin -m ping -i inventory.txt`
* you should output a success

##webmin playbook installation and execution
* download ansible galaxy which is like docker hub and can run a set of ansible scripts
`ansible-galaxy install semuadmin.webmin - roles/`
* create a playbook that is called webmin.yml with the following content:
![image](https://user-images.githubusercontent.com/56058382/111728993-6f379780-8844-11eb-89a3-c87370c90b55.png)
* execute the ansible playbook with the following code:
`ansible-playbook -i inventory.txt roles/webmin.yml`
* log into webmin as root@ansible2-katie on mgmt01-katie with the URL: ansible2-katie.katie.local:10000
* I then deployed another rule called Apache TomCat and this is my playbook execution:
![image](https://user-images.githubusercontent.com/56058382/111729186-e53bfe80-8844-11eb-9f50-6a3b831bfa74.png)
* This is what it looks like deployed:

![image](https://user-images.githubusercontent.com/56058382/111729209-f1c05700-8844-11eb-9d65-7fe4b9aa538e.png)

## Preparing MGMT01-katie for Ansible
* install OpenSSH in powershell:
`Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'`
* make powershell the default shell for SSH by running the following two commands:
`Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`
`New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`
* edit the inventory.txt on controller with the following information:
![image](https://user-images.githubusercontent.com/56058382/111729690-03562e80-8846-11eb-95c7-de1864a73eb8.png)
* make sure to add wks01-katie under the Windows category
* to fix the error add the following under ansible.cfg:
![image](https://user-images.githubusercontent.com/56058382/111729815-529c5f00-8846-11eb-9733-bee2272acf5f.png)
* make sure it worked by running the playbook to ping on wks01-katie:
![image](https://user-images.githubusercontent.com/56058382/111729861-6c3da680-8846-11eb-8537-9c7a102d762f.png)

## Software Deployment Using win_chocolatey
* create a new playbook under the roles/windows_software.yml on controller-katie:
![image](https://user-images.githubusercontent.com/56058382/111730047-e79f5800-8846-11eb-8673-f2bf0ff9c333.png)
* install:
![image](https://user-images.githubusercontent.com/56058382/111730171-364cf200-8847-11eb-97ce-296d5ae29834.png)
* install notepad ++ on both wks01-katie and mgmt01-katie

##  Issues with the Lab
* Typos in the yaml file got me this lab
* I had two wks01-katie under DNS Manager and that was causing an error at deliverable 11, but I had to delete the incorrect PTR record to get that to work

