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

We need to create and link our firewall zones to interfaces. To do this, we run the ```set zone-policy zone [zone name] interface [interface]``` command. The commands in specific I ran were:
```
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2
```