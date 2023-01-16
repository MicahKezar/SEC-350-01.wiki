# Configuring VyOS

VyOS has very similar configuration to Cisco, just a slightly different way to do it.

## Changing your hostname
To change your hostname, simply enter `configure` to enter Configuration Mode.

Next, we can start entering commands. To set the hostname, you would enter `set system host-name fw01-name`. 
Once we do this, we actually have to save and push the newly edited configuration. You would do this by entering `commit`, and `save`.

To get out of configuration mode, you type `exit`.

This is a perfect example of how simple it is to set up VyOs. 

## Configuring interfaces

Before we configure interfaces, first we should view the interfaces. You can do this with `show interfaces`.

Now that we have our nice little list, we can now start making changes. 

Enter configuration mode, and run `set interfaces ethernet ethX address IP/MASK`. You can make descriptions for each of these interfaces with `set interfaces ethX description ABCD`.

Make sure to commit and save!

## Defining the Gateway and DNS Server

To define the Gateway and DNS, first make sure you're in configuration mode. Next, you can run the command `set protocols status route 0.0.0.0/0 next-hop 10.0.17.x` to set the Gateway. 

You can define the DNS sever with `set system name-server 10.0.17.x`.

Just like every other command, `commit` and `save`.

## Configuring NAT and DNS Forwarding

In class, we created a new NAT rule that would set the outbound interface, the source address, and the translation address. This was done with these commands:
```
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```

To configure DNS Forwarding, we used these commands:
```
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
```