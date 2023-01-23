# Lab 2.1 Standardizing on Time

## Increasing Fidelity for Time on RW01

First, we should check how the time normally is is before we make our change. The commands ```logger -t test whattimeisit``` and ```sudo cat /var/log/syslog | grep whattimeisit``` will do that. The time for my computer is set to EST, but we have no other information. 

![image](https://user-images.githubusercontent.com/71364527/214089671-d5a7896d-3cee-47c2-aa91-71d1386192f4.png)

Getting more information is really simple to do. The first thing we need to do is vim/nano in to /etc/rsyslog.conf and comment out the line that says 

![image](https://user-images.githubusercontent.com/71364527/214088400-9fa7382e-d6a6-4911-b35b-f56fae96ece6.png)

Once you save it and restart the rsyslog service, rerun the logger and cat commands. Now you should have much more information. 

![image](https://user-images.githubusercontent.com/71364527/214088968-54583784-e6e7-4251-a248-eb7b6238154e.png)

## Increasing Fidelity for Time on WEB01