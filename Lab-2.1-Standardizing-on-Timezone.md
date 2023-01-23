# Lab 2.1 Standardizing on Timezone

## Increasing Fidelity for Time on RW01

First, we should check how the time normally is is before we make our change. The commands ```logger -t test whattimeisit``` and ```sudo cat /var/log/syslog | grep whattimeisit``` will do that. The time for my computer is set to EST, but we have no other information. 

![image](https://user-images.githubusercontent.com/71364527/214089671-d5a7896d-3cee-47c2-aa91-71d1386192f4.png)

Getting more information is really simple to do. The first thing we need to do is vim/nano in to /etc/rsyslog.conf and comment out the line that says 

![image](https://user-images.githubusercontent.com/71364527/214088400-9fa7382e-d6a6-4911-b35b-f56fae96ece6.png)

Once you save it and restart the rsyslog service, rerun the logger and cat commands. Now you should have much more information. 

![image](https://user-images.githubusercontent.com/71364527/214088968-54583784-e6e7-4251-a248-eb7b6238154e.png)

## Increasing Fidelity for Time on Web01 and Log01

The process for changing the time on Web01 is basically the same for RW01, except the format within /etc/rsyslog is very different. The line you have to comment out is:

![image](https://user-images.githubusercontent.com/71364527/214091632-2fa7e78f-e8b0-477b-b530-a72d9ba20e1c.png)

Once you restart the service and rerun your logger and cat commands, you should get the proper timestamp. 

![image](https://user-images.githubusercontent.com/71364527/214091916-8d8bb68f-1f26-4bf8-ae45-468508e810a2.png)


## Log01 Issues

Configuring Log01 is identical as Web01, except my Log01 was significantly more temperamental. My syslog logs being sent to Log01 were stuck in a loop and ate up my storage space. Even after clearing up my storage space, Log01 kept getting stuck on any commands I'd enter. After a bunch of troubleshooting, everything works properly, and the final screenshot looks like this:

![image](https://user-images.githubusercontent.com/71364527/214098005-c4d89931-0716-4c31-bf17-274bf0498e11.png)


