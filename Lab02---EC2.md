# Linux and Windows on Amazon's EC2

##  Accept the AWS Classroom Invitation

## Setting Up a Redhat Instance VM via EC2
* I used a Ubuntu VM on my home computer to do this
* Go to your AWS Educate Account (there is a link in the email that was sent) and click on AWS Console
* Then click on "Launch a virtual machine with EC2"
* Select "Red Hat ENterprise Linux 8 (HVM), SSD Volume Type" in 64-bit(x86)
* Follow all the steps and leave everything to the default
* Launch the instance
* Create a new key pair (I named mine "SYS265-katie") and download the key pair
* Then in the terminal of the Ubuntu machine type the following commands:
> `chmod 400 /home/katie/Downloads/SYS265-katie/SYS265-katie.pem`
> `ssh ec2-user@IP Adress -i /home/katie/Downloads/SYS265-katie/SYS265-katie.pem`
> `sudo yum update` -- to update the software on my ec2 instance
> `sudo apt install python3.8`

##  Firewalls in EC2
* Now setup a python HTTP server on port 9000, getting a test index.html page from a test-firewall on the directory on the EC2 instance while SSHing into the instance type the following code:
> `mkdir test-firewall`
> `cd test-firewall/`
> `echo "Testing EC2 Firewall" > index.html`
> `python3 -m http.server 9000`
* In instance details, go to security, then security group
* Edit inbound rules
* Add Inbound rule:
> Custom TCP, Port Range 9000, 0.0.0.0/0 source, description "Testing the EC2 Firewall"
* Save Rules
* Go to website of public ipv4 DNS and add ":9000" at the end of it

## Server 2019
* Create a new instance that is Microsoft Windows Server 2019 Base with Containers and set up like you did the first instance
* Make sure to make the security group the initial group launch-wizard 1
* There will be a message about port 3389
* Then once the instance is started all port 3389 to the security group with RDP type, port range 3389, source 0.0.0.0/0, and description "RDP Inbound"
* Make sure to name the instances "rhl" and "windows server 2019" accordingly
* To decrypt the administrator password -- select the windows server 2019, go to actions, security, get Windows password
* Then follow the instructions and select the correct pem file and it will decrypt the password
* To RDP use the public IP address of server 2019, Administrator as the username, and the password provided (I RDP'ed from my Windows laptop)

