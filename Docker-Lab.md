# Description
This is an Ubuntu machine.

# Steps
## Setup
### Create new named user
1. sudo -i
2. useradd [username]
3. passwd [username]
4. usermod -aG sudo [username]

### Change IP addresses
1. sudo vi /etc/netplan/00-installer-config.yaml
* change dhcp4 to 'false'
* add 'addresses: [addresses]'
* add 'gateway4: [default gateway]
* add 'nameservers:
* *      addresses: [nameservers]'
2. sudo netplan try 
3. ip a   (check network config)


### Change hostname
1. hostnamectl set-hostname [hostname]

