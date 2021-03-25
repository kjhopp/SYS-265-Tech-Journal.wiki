# About the Lab
* changing IP address with nmcli
* using cockpit with centOS 8
* adding ansible to the AD domain with cockpit
* add Windows Domain Admins group to the sudoers on cockpit
***
# Changing IP address with nmcli
* Want to change the IP address on ansible2-katie to 10.0.5.234 and need to use the following command line:

> ![image](https://user-images.githubusercontent.com/56058382/112413449-9a176500-8cf6-11eb-80b7-a50026d4ce6f.png)

# Installing Cockpit on CentOS 8
* `sudo systemctl enable --now cockpit.socket`
* `sudo systemctl start cockpit`
* `sudo dnf install cockpit-dashboard`
* `sudo systemctl restart cockpit`
* If you want to install on CentOS 7: `sudo yum install cockpit`
* To install on the controller-katie: `sudo apt update` `sudo apt install cockpit`

# How to Join a Domain Using Cockpit
* go to `http://10.0.5.234:9090` 
* on this site, go to health, then overview, then configuration and under domain add katie.local with the following information:

> **Domain address**: katie.local

> **Authentication**: Administrator Password

> **Domain Administrator Name**: katie.hopkins-adm

> **Domain Administrator Password**: normal sudo password

* make sure to logout and back in again as the user katie.hopkins-adm@katie.local

# Joining ansible2-katie to the Windows Domain
* on ansible2-katei go to the file `/etc/sudoers.d/sys265` and add the following:

![image](https://user-images.githubusercontent.com/56058382/112414880-38a4c580-8cf9-11eb-9616-8f4d0bc9e92c.png)

