# Port Forwarding and Firewall Adjustments
These are all of the Port Forwarding and Firewall Adjustments I made.

## Deleting Static Routes
To delete a static route, I ran the command 
`sudo ip route del 172.16.50.0/29`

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