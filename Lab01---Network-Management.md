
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
* 


