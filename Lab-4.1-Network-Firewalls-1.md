# Prerequisites

### rw01 can ping web01
<img src="https://user-images.githubusercontent.com/71364527/217012746-88ef4737-7451-4d01-9e98-2ed201fc1d51.png" width="450">

### wks01 can browse web01
<img src="https://user-images.githubusercontent.com/71364527/217012884-de290a09-1d10-47a1-a21d-618ead07e68f.png" width="450">


### wks01 can browse wazuh
<img src="https://user-images.githubusercontent.com/71364527/217014438-f5586a22-c086-4f6b-b329-a26e7e2d456e.png" width="450">

### web01 can ping wazuh
<img src="https://user-images.githubusercontent.com/71364527/217014645-3b1d16f7-e29a-4aa7-845e-ef98e56ad23d.png" width="450">

# Configuring fw01

## Create and Link Zones
We need to create and link our firewall zones to interfaces. To do this, we run the ```set zone-policy zone``` command. The commands in specific I ran were:
```
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2
```

## Creating Firewalls for WAN-to-DMZ and DMZ-to-WAN

Next we need to actually create our firewalls for these zones, and disallow all traffic that isn't defined. To create the firewalls, we can run:
```
set firewall name WAN-to-DMZ default-action drop
set firewall name DMZ-to-WAN default-action drop
set firewall name WAN-to-DMZ enable-default-log 
set firewall name DMZ-to-WAN enable-default-log
```

To assign these firewalls to zones, we can run:
```
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN 
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ 
```

Once this is done, your ping between rw01 and web01 should fail. If we monitor the fw01 logs, we can see this failure documented.

<img src="https://user-images.githubusercontent.com/71364527/217024060-1865601d-d3b8-4457-aaec-ba0a606ce2b2.png" width="500">

## Allow HTTP Traffic

To allow HTTP traffic, we need to create a new rule for our WAN-to-DMZ firewall. We can do this with the following commands:
```
set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp
```

Your ping will still fail, and that's because we still have to allow outbound traffic on the other firewall. 

## Allow Outbound Traffic

To allow outbound traffic, we need to create another rule for our DMZ-to-WAN firewall. This rule will be much more simple than the last. 
```
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 state established enable
```

Now your ping should work. Make sure to delete the _welcome.conf_ file from _/etc/httpd/conf.d/_, and create an _index.html_ file with a basic header in _/var/www/html/_

Once that is all done, when you try to access the website on rw01, you should see something like this:

<img src="https://user-images.githubusercontent.com/71364527/217030482-1e6d93d4-3031-4b0e-99a7-f61f861362f7.png" width="500">

# Point-to-Point LAN and DMZ configurations
Here is my full configurations for everything related to LAN & DMZ. These configurations utilize a majority of the commands used above.

## LAN-to-DMZ
<img src="https://user-images.githubusercontent.com/71364527/217091824-3a577d7d-ac5f-4b87-8ee8-bf8cf4b03e46.png" width="500">
<img src="https://user-images.githubusercontent.com/71364527/217091886-bec0a417-69d0-4f27-b71b-ec6966acd96b.png" width="500">

## DMZ-to-LAN
<img src="https://user-images.githubusercontent.com/71364527/217092015-a950697f-718f-4fb9-9d2b-8a6d9ebfcd02.png" width="500">

# Point-to-Point WAN and LAN configurations
Here are my configurations for WAN and LAN

## LAN-to-WAN
<img src="https://user-images.githubusercontent.com/71364527/217092184-49fcb41f-2ba0-4899-be4a-40b5cc2f85ec.png" width="500">

## WAN-to-LAN
<img src="https://user-images.githubusercontent.com/71364527/217092375-a5c4733b-0620-4b3f-a59f-470058451877.png" width="500">

# Point-to-Point LAN and MGMT configurations
Here are my full configurations done on fw-mgmt

## LAN-to-MGMT
<img width="500" alt="image" src="https://user-images.githubusercontent.com/71364527/217111637-8d2f4d2a-92e4-4903-8e7c-8b399b4ac05f.png">

<img width="500" alt="image" src="https://user-images.githubusercontent.com/71364527/217111786-606830b4-a0c5-4cc2-877b-41f033717071.png">

## MGMT-to-LAN
<img width="355" alt="image" src="https://user-images.githubusercontent.com/71364527/217111925-4ceb2c25-1f12-409c-81a7-a81a00193193.png">

# Policy Zones
Policy Zones is how we segment which interface gets pointed to which firewall. We have 3 Zones: LAN, WAN, and DMZ.
## LAN
<img src="https://user-images.githubusercontent.com/71364527/217093347-2229d922-7352-45c6-affe-1449cf4b6ddc.png" width="500">

## WAN
<img src="https://user-images.githubusercontent.com/71364527/217093450-19e14aaf-7697-4a93-9484-74898b964f24.png" width="500">

## DMZ
<img src="https://user-images.githubusercontent.com/71364527/217093517-eb50c984-7320-46b3-8851-8255fe669a7a.png" width="500">

## MGMT
<img width="500" alt="image" src="https://user-images.githubusercontent.com/71364527/217112007-bec983a6-9eef-4550-b094-2d9b8030a3fc.png">





