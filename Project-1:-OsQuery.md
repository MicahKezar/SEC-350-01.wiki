# Introduction
OsQuery allows the Operating System to be presented as a high-performance SQL database. You are able to use SQL to return detailed OS data. This is very beneficial for providing deep security analyses. You are allowed to fine tune what exactly you want to look for, and allow for Wazuh to automate and monitor OsQuery for you. 

## Example
Here is a very basic example of an OsQuery command running manually on a workstation. Here, we are selecting the CPU type, brand, vendor, and model variables from the system_info table.

``` select cpu_type, cpu_brand, hardware_vendor, hardware_model from system_info; ```
![image](https://user-images.githubusercontent.com/71364527/221616627-53a41302-529b-4857-8dc8-2c729a76b4e3.png)
As you can see, we are provided the data requested in a very clear table format. This is super good for searching for specific hardware and software examinations. 

# Installing OsQuery
Installing OsQuery on a computer is a very simple process. Once it's installed, it begins to work immediately. Configuring OsQuery to work with Wazuh will be documented later on. 

## Rocky Linux
Before we install OsQuery on Rocky, let's first check to make sure yum-utils is installed. This was a very minor mishap I ran into, but might affect some devices. 
```yum install yum-utils```
This will allow us to run yum-config-manager, which is required in the next few commands.

After this is done, we can:

Curl the OsQuery Key. 
```curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery```

Add the OsQuery repo:
```sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo```

Enable the OsQuery repo:
```sudo yum-config-manager --enable osquery-s3-rpm-repo```

Install OsQuery service:
```sudo yum install osquery```

### **========NOTICE========**

If you plan on using OsQuery to work with Wazuh, DO NOT start the osqueryd service! You will end up stuck in a PID error, as both Wazuh and your Systemctl will be fighting to enable OsQuery.

# Configure OsQuery with Wazuh
## Create a configuration file for OsQuery
Now that OsQuery is installed, create the file ```/etc/osquery/osquery.conf```. Inside the .conf file, we can use the custom configuration provided to us by Wazuh. What this will do is run system_info, high_load_average, and low_free_memory on the agent every hour.

```
{
    "options": {
        "config_plugin": "filesystem",
        "logger_plugin": "filesystem",
        "utc": "true"
    },

    "schedule": {
        "system_info": {
        "query": "SELECT hostname, cpu_brand, physical_memory FROM system_info;",
        "interval": 3600
        },
        "high_load_average": {
        "query": "SELECT period, average, '70%' AS 'threshold' FROM load_average WHERE period = '15m' AND average > '0.7';",
        "interval": 900,
        "description": "Report if load charge is over 70 percent."
        },
        "low_free_memory": {
        "query": "SELECT memory_total, memory_free, CAST(memory_free AS real) / memory_total AS memory_free_perc, '10%' AS threshold FROM memory_info WHERE memory_free_perc < 0.1;",
        "interval": 1800,
        "description": "Free RAM is under 10%."
        }
    },

    "packs": {
        "osquery-monitoring": "/opt/osquery/share/osquery/packs/osquery-monitoring.conf",
        "incident-response": "/opt/osquery/share/osquery/packs/incident-response.conf",
        "it-compliance": "/opt/osquery/share/osquery/packs/it-compliance.conf",
        "vuln-management": "/opt/osquery/share/osquery/packs/vuln-management.conf",
        "hardware-monitoring": "/opt/osquery/share/osquery/packs/hardware-monitoring.conf",
        "ossec-rootkit": "/opt/osquery/share/osquery/packs/ossec-rootkit.conf"
    }
}
```

## Enabling OsQuery on Wazuh
Log into the Wazuh webpage and navigate to Settings > Modules. Scroll down to Threat Detection and Response toggle OsQuery on. Next, go to Management > Groups. Edit the linux group agent.conf, and add this:

```
{
    "options": {
        "config_plugin": "filesystem",
        "logger_plugin": "filesystem",
        "utc": "true"
    },

    "schedule": {
        "system_info": {
        "query": "SELECT hostname, cpu_brand, physical_memory FROM system_info;",
        "interval": 3600
        },
        "high_load_average": {
        "query": "SELECT period, average, '70%' AS 'threshold' FROM load_average WHERE period = '15m' AND average > '0.7';",
        "interval": 900,
        "description": "Report if load charge is over 70 percent."
        },
        "low_free_memory": {
        "query": "SELECT memory_total, memory_free, CAST(memory_free AS real) / memory_total AS memory_free_perc, '10%' AS threshold FROM memory_info WHERE memory_free_perc < 0.1;",
        "interval": 1800,
        "description": "Free RAM is under 10%."
        }
    },

    "packs": {
        "osquery-monitoring": "/opt/osquery/share/osquery/packs/osquery-monitoring.conf",
        "incident-response": "/opt/osquery/share/osquery/packs/incident-response.conf",
        "it-compliance": "/opt/osquery/share/osquery/packs/it-compliance.conf",
        "vuln-management": "/opt/osquery/share/osquery/packs/vuln-management.conf",
        "hardware-monitoring": "/opt/osquery/share/osquery/packs/hardware-monitoring.conf",
        "ossec-rootkit": "/opt/osquery/share/osquery/packs/ossec-rootkit.conf"
    }
}
```

### **========NOTICE========**
It is very important to make sure run_daemon is set to yes, and disabled is set to no. 

From Wazuh: 

**run_daemon:** "Makes the module run osqueryd as a subprocess or lets the module monitor the results log without running Osquery."

**disabled:** "Disable the osquery wodle."

This poorly clarified section of the config documentation was brought to my attention by my classmate Oliver. This was such a tiny setting change that I never 

## Restart Wazuh service on the Host Device

Once you've added the configuration for the agent, reset Wazuh on the host. This is done with

```systemctl restart wazuh-agent.service```

# Video Documentation
<iframe src="https://drive.google.com/file/d/1JM7G_NfRTwe2_m_ESo5rFBYd1FlF_pzT/preview" width="640" height="480" allow="autoplay"></iframe>

# Conclusion and Thoughts
As we begin to wrap up, I believe now would be a perfect time to talk about my thoughts on OsQuery. Overall, I love OsQuery and think it is a very beneficial tool. The initial installation process (excluding Wazuh configuration) was very straightforward and was very easy to use. 

However, once we began to integrate OsQuery with Wazuh is when I difficulties. The documentation Wazuh provides is basically wrong. The documentation links to the [osquery configuration reference](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/wodle-osquery.html) in a note, but doesn't touch on the significance of it whatsoever. Within this configuration reference is where we learn about the **run_daemon** and **disabled** settings in the config. If they aren't included, there will be conflicting errors with the OsQuery Agent and the Wazuh integration of OsQuery.

Besides the poorly written documentation, Wazuh does a very good job implementing OsQuery with agent devices. Being able to run periodic scans of your choosing within a configuration file is super nice. It's essentially automating custom scans in a very straightforward and organized way.

Would I use OsQuery again? Absolutely. I'm actually thinking about installing it on my Linux devices from here on out to gather information and run my own security scans. ***cough*** `SELECT * FROM processes WHERE on_disk = 0;` ***cough***. This is an awesome command to check for processes running on your computer without associated binaries (deleted executables). 

Do I wish Wazuh had more detailed documentation? Also yes. If they had a clearer step-by-step approach to their documentation instead of embedding important information in separate articles just to reference them in notes, it would've taken me significantly less time to develop a solution for getting this to work. 
