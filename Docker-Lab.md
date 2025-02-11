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

### Update
* sudo apt update

## Install docker
1. sudo apt install apt-transport-https ca-certificates curl software-properties-common
2. curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
3. sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
4. apt-cache policy docker-ce
5. sudo apt install docker-ce
6. sudo systemctl status docker

## Set user able to execute docker
1. sudo usermod -aG docker ${USER}
2. su - ${USER}
3. groups


## Install docker compose
1. sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
2. sudo chmod +x /usr/local/bin/docker-compose
3. docker-compose --version

## Create a yaml file for docker
1. Go to github
2. Find what you want
3. Copy the raw
4. paste it into a docker-compose.yml file