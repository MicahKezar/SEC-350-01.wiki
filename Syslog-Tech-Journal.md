# Setting up Syslog

## Allowing TCP/UDP Traffic

First things first, we should install rsyslog with `sudo yum install rsyslog`.

Next, we have to allow TCP/UDP Traffic on Port 514 for both fw01 and web01 with firewall-cmd. This can be done with `firewall-cmd --zone=public --permanent --add-port=XXX/tcp_or_udp`

In log01, go into /etc/rsyslog.conf and uncomment the lines to allow ports 514 tcp and udp. Then restart rsyslog. 

On web01, create a conf file under /etc/rsyslog.d/ and call it sec350.conf. In the file, include `user.notice @172.16.50.5`.

Back on log01, tail -f the /var/log/messages file.

While still on web, use the logger command to send a syslog message. You'll see it populate on the tail on log.
