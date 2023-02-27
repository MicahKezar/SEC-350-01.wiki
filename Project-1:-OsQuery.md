# Introduction
OsQuery allows the Operating System to be presented as a high-performance SQL database. You are able to use SQL to return detailed OS data. This is very beneficial for providing deep security analyses. You are allowed to fine tune what exactly you want to look for, and allow for Wazuh to automate and monitor OsQuery for you. 

## Example
Here is a very basic example of an OsQuery command running manually on a workstation. Here, we are selecting the CPU type, brand, vendor, and model variables from the system_info table.

``` select cpu_type, cpu_brand, hardware_vendor, hardware_model from system_info; ```
![image](https://user-images.githubusercontent.com/71364527/221616627-53a41302-529b-4857-8dc8-2c729a76b4e3.png)
As you can see, we are provided the data requested in a very clear table format. This is super good for searching for specific hardware and software examinations. 
