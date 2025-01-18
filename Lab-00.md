# Installation of System
## Description
Re-do almost everything from SYS-255 :)


## Basic Steps
### Snapshots
Take your snapshots for all VMs or suffer the consequences!

### Check adapter settings
Make sure the VMs have the correct adapter settings. fw01 should have both WAN and LAN adapters. All other VMs so far are only on the LAN so make sure they have the LAN adapter.

### Configure fw01
1. Set LAN and WAN adapters
* Set em0 adapter to be the WAN adapter
* Set em1 adapter to be the LAN adapter
2. Configure the IP Addresses accordingly
3. Ping google to test connectivity

### Setup wks01
1. Basic wks01 setup
* Hostname
* Addresses
* New named admin account
2. Then configure fw01 from https://_fw01.IP.Address_

### Configure ad01
1. Basic ad01 setup using sconfig
* Addresses
* Change password
* Hostname
2. Use Powershell commands to install AD services and install the forest
* Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
* Install-ADDSForest -DomainName nathan.local
3. Make sure you are the domain admin now
* whoami

### Configure mgmt01
1. Basic configuration
* Addresses
* Hostname
* Join to domain  
2. Reboot and sign in via domain  
3. Install Remote Server Administration Tools on mgmt01  
Role Administration Tools
* AD DS and AD LDS Tools
* DHCP Server Tools
* DNS Server Tools
* File Services Tools  
4. Create domain users
* Named User
* Named Admin  
5. DNS Records
* A Records
* PTR Records

### Join wks01 to the domain
1. Change DNS address
2. Change wks01 from being in a workgroup to the nathan.local domain


## Useful Commands
### sconfig
System configuration for Windows Server Core (AD)

### Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install AD on Windows server core (AD)

### Install-ADDSForest -DomainName nathan.local
Install the forest on the AD (AD).

### GET-ADComputer -Filter *
Displays the hosts connected to AD.

### Get-ADUser -filter 'Name -like "nath*"' -Properties MemberOf
Useful for searching for AD users to see who has what accounts and access.

### Get-DnsClientServerAddress
Displays that the DNS server is on the 10.0.5.5 host.

### Get-DnsServerResourceRecord -ZoneName nathan.local -ComputerName ad01-nathan -RRType A
Displays all the A records on a host.

### Get-DnsServerResourceRecord -ZoneName "5.0.10.in-addr.arpa" -ComputerName ad01-nathan -RRType PTR
Displays all the PTR records on a host.

### Test-NetConnection champlain.edu -TraceRoute -Hops 3
Traceroute for powershell with 3 hops.

### tracert -h3 champlain.edu
Traceroute for cmd with 3 hops.
