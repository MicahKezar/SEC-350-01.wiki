## Setting up mgmt01

First things first, we changed our network interface to the LAN interface. 

Next, we change our Wired connection IPv4 to manual, set our address to 172.16.150.10/24, with a gateway of 172.16.150.2. The DNS server will also be 172.16.150.2.

Now we add a route. The address will be 172.16.150.0/24, and our gateway will be our unique LAN address (10.0.17.x).

## Configure NAT and DNS Forwarding for mgmt01 within VyOS fw01

Next we have to hop in to our VyOS box and add a new NAT Rule and DNS forwarding statement. 

```
configure
set nat source rule 20 description "NAT FROM LAN to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade
commit
save
```

To configure DNS Forwarding, we used these commands:
```
configure
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
commit
save
```

I excluded ```set service dns forwarding system``` from the DNS forwarding commands, because this was already ran in the previous lab. However, if this is your first time setting up DNS Forwarding, you will need to include this.

Disconnect and reconnect your wired connection on mgmt, and now we should be able to ping both 8.8.8.8 and google.com