# Windows Logging

## Creating an Active Directory Domain with MGMT02
First things first, open Server Manager. Click Add Roles and Features. Install Active Directory Domain Services.

Now that that's done, you have to configure the ADDS server. In the Deployment Configuration Wizard, Add a new forest. I called mine Micah.local. Create a DSRM password. Skip through the rest of the settings, and finish the install.

## Create Administrative Domain User
In Active Directory Users and Computers, click the domain name and expand it. Right click users, and create a new user. Once you're done creating it, you can right click the user, click properties, and select Member Of. In there, add Administrators.

## Firewall settings

This seems terrifying at first, but luckily Microsoft has extremely detailed documentation and what ports are needed.
![image](https://user-images.githubusercontent.com/71364527/230800731-e284f541-9c82-4f43-85d3-4b51e7748e33.png)

Within VyOS, you just need to create two new Firewall rules for MGMT-to-LAN and LAN-to-MGMT. 
Client Ports = MGMT-to-LAN
Server Ports = LAN-to-MGMT

![image](https://user-images.githubusercontent.com/71364527/230800894-4afcd219-9a52-47f4-86ed-69218d5e5497.png)
![image](https://user-images.githubusercontent.com/71364527/230800903-69cbc4f7-fb58-45c4-a885-4ea962a6feab.png)

## Add WKS01 to Domain

Go to System Properties, Computer Name / Domain Changes. There, you can add yourname.local to Member of: Domain. You should get a beautiful message like this:
![image](https://user-images.githubusercontent.com/71364527/230800958-46b29b65-c262-457d-af27-e963b8ef1790.png)

## Add WKS01 to Wazuh
In Wazuh, create a new group called "windows". Next, add a new agent. Define the proper settings in the Wizard, and it will give you the Powershell commands to deploy the Wazuh service on Windows. 

```
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.10-1.msi -OutFile ${env:tmp}\wazuh-agent-4.3.10.msi; msiexec.exe /i ${env:tmp}\wazuh-agent-4.3.10.msi /q WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='windows'

NET START WazuhSvc
```

## Add MGMT02 to Wazuh
This is slightly more difficult, as MGMT02 doesn't have internet access. In order to do this, create a new 999 firewall rule on fw-mgmt to give mgmt02 permission to reach the internet. Next, just run the commands above.
![image](https://user-images.githubusercontent.com/71364527/230801207-74103cb6-2d93-498e-8744-441026fe3c48.png)

</br> once you're done installing, don't forget to remove the 999 rule.

**DO NOT** attempt to just rdp into mgmt02 with traveller and move the Wazuh install over. This is just a world of headache and it is not worth it to go down this rabbit hole. 

![image](https://user-images.githubusercontent.com/71364527/230801184-49effcda-cd17-4919-98f2-89b4e8edae82.png)
