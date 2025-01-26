# Guide
## Enable SNMP on pfsense (firewall)
1. Go to SNMP deamon
* Enable SNMP
* Polling Port: 161
* System Location: Lakeside
* System Contact: Nathan Kreit
* Community String: SYS265
* SNMP Traps: Off
* All modules: ON
* Interface Binding: LAN
2. Restart the SNMP service
* There should be a button
* Run this command on the firewall shell if no button "service bsnmpd onerestart"

## Setup nmon01
* Addresses
* Named Accounts
* Hostname
* DNS Records

## Install and test SNMP on nmon01
1. sudo yum install net-snmp-utils
2. snmpwalk -Os -c SYS265 -v2c fw01-nathan system

## Install SNMPD on web01
1. sudo yum install net-snmp-utils net-snmp
2. mv snmpd.conf old_snmpd.conf
3. vi snmpd.conf
* com2sec myNetwork 10.0.5.0/24 SYS265
* group myROGroup v2c myNetwork
* view all included .1 80
* access myROGroup "" any noauth exact all none none
4. Start the snmpd service
* service snmpd start
5. check the status of the snmpd service
* chkconfig snmpd on
6. Allow port 161/udp or snmpd service through the firewall
* sudo firewall-cmd --zone=public --add-port=161/udp --permanent
* sudo firewall-cmd --reload
* sudo firewall-cmd --list-ports
7. SNMP walk web01 from nmon01
* snmpwalk -Os -c SYS265 -v2c web01-nathan system

## Install SNMP on ad01
1. Open server manager
2. Add 'SNMP Service' (feature)

## Install SNMP Tools on mgmt01
1. Open server manager
2. Go to features
3. Remote Server Administration Tools> Feature Administration Tools> SNMP Tools

## Enable Remote management on ad01
1. Open ad01
2. powershell
3. Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True

## SNMP Service Security Properties on ad01
1. Services and Applications
* Services> SNMP Service Properties
2. Change the community string and linit queries
* Community: SYS265
* Hostname: nmon01-nathan
3. Use the button to restart the service

## Query ad01 from nmon01
* snmpwalk -Os -c SYS265 -v2c ad01-nathan system

## Capturing SNMP packets from nmon01 to web01
* sudo dnf install tcpdump
* sudo tcpdump -i ens192 port 161 -c 10 -A
* snmpwalk -Os -c SYS265 -v2c web01-nathan system

# SNMP
* Used for managing and monitoring devices on a connected IP network
* SNMP uses UDP port number 161
* Can be used to detect network faults