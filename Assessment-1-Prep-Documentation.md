# Assessment 1 Documentation
## Assessment Description
For the assessment, you will be given a 3 zone network to configure that consists of:
* traveler.  A WAN based road warrior user running Windows 10. (this replaces the linux rw01)
* edge01.  A vyOS Firewall with three interfaces (WAN, DMZ, LAN).  You will need to add an interface using vCenter. (this replaces fw01)
* nginx01.  A DMZ based nginx web server running Ubuntu (this replaces web01 and apache)
* dhcp01.  A LAN based dhcp server running Ubuntu
## Requirements
* All systems should have an accurate hostname.
* All Linux systems should have a named sudo or administrator user.
* The two new ubuntu systems do not have a firewall enabled, this is ok (for now)
* wks1, mgmt01 should be able to surf the internet.
* wks1, mgmt1 should be able to navigate to nginx01
* mgmt01 should be able to ssh to nginx01
* nginx01 should be able to ping log01
* nginx01 and dhcp01 should have wazuh agents installed
* nginx01 should have a custom web page (practice this on jump)
* traveler should be able to get to nginx01's custom test page by navigating to edge01's WAN IP address.
* traveler should be able to perform ssh keybased authentication with jump.  Traveler is a Windows box, but ssh on powershell is nearly exactly the same as linux to include key generation.  You will need to add a new public key to authorized_keys.
* dhcp01 should serve a pool of dhcp addresses to the LAN from .100 to .150.
* WKS1 should use dhcp addressing

# Notes

Traveler replaces RW01, and is Windows 10 instead of Ubuntu. 

Edge01 replaces FW01. Both are VyOS. (Add another interface in vCenter to fit WAN, DMZ, LAN).

Nginx01 replaces Web01 and Apache. Uses Ubuntu instead of CentOS.

DHCP01 is a new one that is running Ubuntu. 

 
# Network Addresses
| fw01, edge01 (unique IP) | fw01, edge01 | fw01, edge01 | web01, nginx | log01 | jump | rw01, traveler (unique IP) | wks01 | fw-mgmt | fw-mgmt | mgmt01 | wazuh | mgmt02 | ca |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| WAN/24 | DMZ/29 | LAN/24 | DMZ/29 | DMZ/29 | DMZ/29 | WAN/24 | LAN/24 | LAN/24 | MGMT/28 | LAN/24 | MGMT/28 | MGMT/28 | MGMT/28 |
| 10.0.17.121 | 172.16.50.2 | 172.16.150.2 | 172.16.50.3 | 172.16.50.5 | 172.16.50.4 | 10.0.17.21 | 172.16.150.50 | 172.16.150.3 | 172.16.200.2 | 172.16.150.10 | 172.16.200.10 | 172.16.200.11 | 172.16.200.12 |


# FW01 Documentation

## Basics
```
set system host-name 'fw01-micah'
set system name-server '10.0.17.2'
```

## Interfaces
```
set interfaces ethernet eth0 address 10.0.17.121/24
set interfaces ethernet eth0 description "SEC-350-01-WAN"

set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth1 description "MICAH-DMZ"

set interfaces ethernet eth2 address 172.16.150.2/24
set interfaces ethernet eth2 description "MICAH-LAN"
```

## Zone Policies
```
set zone DMZ from LAN firewall name LAN-to-DMZ
set zone DMZ from WAN firewall name WAN-to-DMZ
set zone DMZ interface eth1
set zone LAN from DMZ firewall name DMZ-to-LAN
set zone LAN from WAN firewall name WAN-to-LAN
set zone LAN interface eth2
set zone WAN from DMZ firewall name DMZ-to-WAN
set zone WAN from LAN firewall name LAN-to-WAN
set zone WAN interface eth0
```

## Protocols
```
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
```

## Services
```
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding listen address 172.16.150.2
set service dns forwarding system

set service ssh listen-address 172.16.150.2
```

## DMZ-to-LAN
```
set firewall name DMZ-to-LAN
set firewall name DMZ-to-LAN default-action drop
set firewall name DMZ-to-LAN enable-default-log
set firewall name DMZ-to-LAN rule 1 action accept
set firewall name DMZ-to-LAN rule 1 state established enable
set firewall name DMZ-to-LAN rule 10 action accept
set firewall name DMZ-to-LAN rule 10 description "Wazuh Agent communications with Wazuh server"
set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall name DMZ-to-LAN rule 10 protocol tcp
```

## DMZ-to-WAN
```
set firewall name DMZ-to-WAN
set firewall name DMZ-to-WAN default-action drop
set firewall name DMZ-to-WAN enable-default-log
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 state established enable
set firewall name DMZ-to-WAN rule 999 action accept
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.3
```

## LAN-to-DMZ
```
set firewall name LAN-to-DMZ
set firewall name LAN-to-DMZ default-action drop
set firewall name LAN-to-DMZ enable-default-log
set firewall name LAN-to-DMZ rule 1 action accept
set firewall name LAN-to-DMZ rule 1 state established enable
set firewall name LAN-to-DMZ rule 10 action accept
set firewall name LAN-to-DMZ rule 10 description "allow from web01 / nginx"
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name LAN-to-DMZ rule 10 destination port 80
set firewall name LAN-to-DMZ rule 10 protocol tcp
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 description "allow from mgmt"
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.0/29
set firewall name LAN-to-DMZ rule 20 destination port 22
set firewall name LAN-to-DMZ rule 20 protocol tcp
set firewall name LAN-to-DMZ rule 20 source address 172.16.150.10
```

## LAN-to-WAN
```
set firewall name LAN-to-WAN
set firewall name LAN-to-WAN default-action drop
set firewall name LAN-to-WAN enable-default-log
set firewall name LAN-to-WAN rule 1 action accept
```

## WAN-to-DMZ
```
set firewall name WAN-to-DMZ
set firewall name WAN-to-DMZ default-action drop
set firewall name WAN-to-DMZ enable-default-log
set firewall name WAN-to-DMZ rule 1 action accept
set firewall name WAN-to-DMZ rule 1 state established enable
set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 description "allow HTTP from WAN to DMZ"
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp
set firewall name WAN-to-DMZ rule 20 action accept
set firewall name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 20 destination port 22
set firewall name WAN-to-DMZ rule 20 protocol tcp
```

## WAN-to-LAN
```
set firewall name WAN-to-LAN
set firewall name WAN-to-LAN default-action drop
set firewall name WAN-to-LAN enable-default-log
set firewall name WAN-to-LAN rule 1 action accept
set firewall name WAN-to-LAN rule 1 state established enable
```

## NAT Destination
```
set nat destination rule 10 description "HTTP->WEB01"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
set nat destination rule 20 description "SSH->JUMP"
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
```

## NAT Source
```
set nat source rule 10 description "NAT from DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
set nat source rule 20 description "NAT from LAN to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade
set nat source rule 30 description "NAT from MGMT to WAN"
set nat source rule 30 outbound-interface eth0 
set nat rule source 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
```




# NGINX Setup & Documentation

## Configure Basics

Make sure the Network Adapter is set to SEC350-01-DMZ-micah.kezar

Change the IP: `sudo vim /etc/netplan/00-installer-config.yaml`

<img width="341" alt="image" src="https://user-images.githubusercontent.com/71364527/222918134-c1f880af-6b5c-4063-84e4-6a650d203510.png">

Apply Changes: `sudo netplan apply`

Change the hostname: `sudo vim /etc/hosts`

Create User: `adduser micah`

Make User Sudo: `usermod -aG sudo micah`

## Install NGINX

==========Allow [Rule 999](#DMZ-to-WAN) before continuing==========

Update first: `sudo apt update`

Install NGINX: `sudo apt install nginx`

NGINX HTML File Location: `sudo vim /var/www/html/index.nginx-debian.html`

NGINX Config File Location: `sudo vim /etc/nginx/sites-enabled/default`

Enable / Start NGINX:
```
sudo systemctl enable nginx
sudo systemctl start nginx
```

Now try to access the NGINX server from mgmt01.

## Create / Change Firewall Rules
### DMZ-to-WAN

(From [DMZ-to-WAN](#DMZ-to-WAN) page in [FW01 Documentation](#fw01-documentation)) Add Rule 999: 
```
set firewall name DMZ-to-WAN rule 999 action accept
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.3
```

### LAN-to-DMZ

(From [LAN-to-DMZ](#LAN-to-DMZ) page in [FW01 Documentation](#fw01-documentation)) Allow Port 80:
```
set firewall name LAN-to-DMZ rule 10 action accept
set firewall name LAN-to-DMZ rule 10 description "allow from web01 / nginx"
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name LAN-to-DMZ rule 10 destination port 80
set firewall name LAN-to-DMZ rule 10 protocol tcp
```

# SSH Keypairs Windows -> Linux

## On Windows
Download PuTTY / PuTTYgen

SSH normally to verify connectivity

Go to PuTTYgen, and click Generate. Drag your mouse around.

Create a new file on your Desktop. I called mine "Keys".

Export your Public and Private Keys (and make sure to add a passphrase).

## On Linux
In your Linux Box, run these commands.
If ~/.ssh doesn't exist already: `sudo mkdir ~/.ssh`

```
sudo chmod 700 ~/.ssh
sudo vim ~/.ssh/authorized_keys
```

Paste the key in from the top of the PuTTYgen window to the authorized_keys file

```
sudo chown user:user ~/.ssh -R
sudo chmod 600 ~/.ssh/authorized_keys
sudo service sshd restart
```

## Back To Windows
In PuTTY, go to SSH -> Auth -> Credentials, and add the Private Key. 

SSH should work now!

<img width="429" alt="image" src="https://user-images.githubusercontent.com/71364527/222973501-dface3e7-f8b6-4442-a060-18c843250e93.png">








