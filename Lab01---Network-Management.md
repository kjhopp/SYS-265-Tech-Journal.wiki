
# Configuration of FW01, WKS01, AD01, MGMT01
**IP addresses:**
* fw01: 10.0.5.2
**Windows Server:**
* ad01: 10.0.5.5
* mgmt01: 10.0.5.10
* wks01: 10.0.5.100
**CentOS 7:**
* web01: 10.0.5.200
* nmon01: 10.0.5.11

# Configure web01
* `systemctl restart network` after configuring web01
* create user "katie" on web01 with the `useradd katie` and then create password with `passwd katie`
* add "katie" into administrators group with `usermod -aG wheel katie`
* add web01 on DNS Manager on Server Manger on mgmt01

# Enable SNMP on fw01
* on wks01 go to 10.0.5.2 web GUI and go under services -- SNMP
* set system location, contact, and set the community string (I chose 'katiestring'), and bind interface to LAN
* restart SNMP service at top of page

# Install SNMPD (a SNMP Server) on web01
* `sudo yum install net-snmp-tuls net-snmp`
* add the following to the /etc/snmp/snmpd.conf:
com2sec myNetwork 10.0.5.0/24 katiestring
group myROGroup v2c myNetwork
view all included .1 80
access myROGroup "" any noauth exact all none none
* enable and start snmp service: `systemctl restart sshd.service`
* check status of snmpd: `sudo systemctl status snmpd`
* `snmpwalk -Os -c SYS265 -v2c web01-katie system` will query web01 on nmon01

# Install SNMP Service on AD01 and MGMT01
*



