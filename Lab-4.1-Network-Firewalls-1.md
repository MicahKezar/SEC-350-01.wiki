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

