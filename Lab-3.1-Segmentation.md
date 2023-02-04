## Setting Up WKS01

First things first, we just had to set our static ip, gateway, dns, etc.

Then we had to create a new Administrative User on the machine. To do this, open up PowerShell. 

For a new user, the command is ```New-LocalUser -Name "Name"```

To make a user an Administrator, the command is ```Add-LocalGroupMember -Group "Administrators" -Member "Name"```

## Configuring RIP on FW01 and FW-MGMT

This is very easy to do. First we need to set the RIP interface, and then the route to the specific network. For FW01, this would be:
```
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
```

For FW-MGMT, this can be done with:
```
set protocols rip interface eth0
set protocols rip network '172.16.200.2/28'
```


## FW-01 Configuration Export

```
set interfaces ethernet eth0 address '10.0.17.121/24'
set interfaces ethernet eth0 description 'SEC-350-01-WAN'
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'MICAH-DMZ'
set interfaces ethernet eth1 address '172.16.150.2/24'
set interfaces ethernet eth1 description 'MICAH-LAN'
set nat source rule 10 description 'NAT FROM DMZ TO WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'
set nat source rule 20 description 'NAT FROM LAN TO WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '172.16.150.0/24'
set nat source rule 20 translation address 'masquerade'
set nat source rule 30 description 'NAT FROM MGMT TO WAN'
set nat source rule 30 outbound-interface 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'
set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'fw01-micah'
set system name-server '10.0.17.2'
set system syslog host 172.16.50.5 facility authpriv
```

## FW-MGMT Configuration Export
```
set interfaces ethernet eth0 address '172.16.150.3/24'
set interfaces ethernet eth0 description 'SEC350-LAN'
set interfaces ethernet eth1 address '172.16.200.2/28'
set interfaces ethernet eth1 description 'SEC350-MGMT'
set protocols rip interface eth0
set protocols rip network '172.16.200.0/28'
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.200.2'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'vyos'
set system name-server '172.16.150.2'
```