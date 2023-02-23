# Port Forwarding and Firewall Adjustments
These are all of the Port Forwarding and Firewall Adjustments I made.

## Deleting Static Routes
To delete a static route, I ran the command 
```sudo ip route del 172.16.50.0/29```

## Port Forwarding
To port forward, we need to create a new nat destination rule. This first rule we create will send any port 80 traffic the firewall gets forwarded to web01 on port 80. This can be done with these commands:
```
set nat destination rule 10
set nat destination rule 10 description HTTP->WEB01
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
```

Later on in the lab, we had to make a port forwarding rule for all SSH traffic to be forwarded to Jump01. We created an almost identical rule to the one above, but replaced the destination port with 22, and the translation address with 172.16.50.4 and the translation port with 22.

## Firewall Rules
We had to create a firewall rule on LAN-TO-DMZ to allow mgmt01 to SSH into any server on the DMZ. 

### LAN-to-DMZ
<img width="335" alt="image" src="https://user-images.githubusercontent.com/71364527/220996197-2ffee5ed-f48d-415e-8f91-9f7df49d766a.png">

### WAN-to-DMZ
<img width="297" alt="image" src="https://user-images.githubusercontent.com/71364527/220996388-72b7be1f-ad46-4f1b-a94b-336a8709234b.png">

# Creation of Passwordless user on Jump01
To create a passwordless user, we must first create a generic user. We can remove the password later. I ran ```adduser micah-jump``` and went through all the steps. After, I ran ```pwd -d micah-jump``` to remove the password.

# Key Based SSH to Jump01
Now that we have our passwordless user, we can create our RSA keypair on rw01. Name the keypair something different than default. The command is ```ssh-keygen```

Now we need to move the public key over to our Jump passwordless user. I used scp to move it over to a basic user, then ran root to copy over the public key from the basic user to the jump user. Put it in `.ssh/authorized_keys`. If it doesn't exist, create it and make sure the file permissions are set for your jump user. (chmod and chown).
<img width="572" alt="image" src="https://user-images.githubusercontent.com/71364527/220998793-4bcb8f11-91d1-4c61-a332-4f32028a8831.png">


# Agent Installation on Jump

To install the Wazuh agent on Jump, we need to first go to our Wazuh webpage. On the bottom of the Agents page, there is a button that says "Deploy new agent." While in there, we must make sure to plug in these settings to have Wazuh properly working on Jump.
```
1. Debian / Ubuntu 
2. x86_64
3. 172.16.200.10
4. linux
```
For step 5, these commands are meant to be ran on Jump01, not MGMT01. Because Jump doesn't have direct internet access, we need to curl the .deb to our MGMT01, scp it over to Jump, and then run the rest of the commands.

### On MGMT01
```
sudo apt install curl    #This guy might need to be installed if you don't have it already

curl -so wazuh-agent-4.3.10.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.10-1_amd64.deb

scp wazuh-agent-4.3.10.deb micah@172.16.50.4:
```

### On Jump01
```
sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' dpkg -i ./wazuh-agent-4.3.10.deb
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

Now that this is all done, Jump01 should show up on your Wazuh webpage. 

# Reflection
The part that gave me the most issues was getting the public keypair working on the jump user. Specifically making sure I changed the permissions of the authorized_keys file on the jump user. I eventually had to scrap what I did, delete the other keypairs, and generate a new pair and put in on Jump. Starting from scratch again and doing the steps a second time helped me closely monitor that I was doing everything right. Besides that though, the rest of the lab was rather straightforward. I ran into very slight trouble with the firewall configurations, but that's only because it's starting to get pretty complicated with how every firewall is interlinked.