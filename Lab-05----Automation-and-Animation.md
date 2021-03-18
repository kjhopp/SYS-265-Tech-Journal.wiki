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

##  Issues with the Lab
* Typos in the yaml file got me this lab
* I had two wks01-katie under DNS Manager and that was causing an error at deliverable 11, but I had to delete the incorrect PTR record to get that to work

