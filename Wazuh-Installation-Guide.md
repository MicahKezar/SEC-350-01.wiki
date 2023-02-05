## Installing Wazuh

To install a single node: curl this address
```
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

## Installing a Wazuh Agent

To install an agent for Wazuh, head over to the Agent tab on the newly created Web GUI created with the previous command. For our lab, we needed to create an agent that was CentOS 6 or higher, and is X86_64. Assign our new agent the group "linux" (if you dont have this, go to the Groups tab and create it.) It will then give you a command to run on the device you want as your agent.

![image](https://user-images.githubusercontent.com/71364527/216797116-efa70c36-ed9d-4cea-ad65-6f6fbff0e1ee.png)

Next, we can run `systemctl daemon-reload`, `systemctl enable wazuh-agent`, and `systemctl start wazuh-agent`. 

![image](https://user-images.githubusercontent.com/71364527/216797142-efec9d19-1c0e-44dd-9b68-0a4126d7127a.png)

If everything works as it should, then you'll notice your agent will populate on the agents panel in Wazuh.

![image](https://user-images.githubusercontent.com/71364527/216797182-7aeeace9-7bec-487d-9afb-bd87c0b48c32.png)
