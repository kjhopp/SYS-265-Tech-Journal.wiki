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


