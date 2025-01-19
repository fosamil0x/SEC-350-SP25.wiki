# Lab 01 | syslog Setup
## Log server on LOG01 and log client on WEB01
***
### Work Summary
This portion of the lab involved setting up a logging server on LOG01 and a logging client on WEB01. This involved adding firewall rules, configuring a service, editing a config file, and testing the log service.  

### Work Details

* First, I configured network adapters in vCenter to reflect what I would want in the VM. Currently, both the log server and web server are in the DMZ. This means that both devices only need one network adapter set to the DMZ network in vCenter. 

* Next step was to set the log server to have port 514 (the default port for rsyslog) open for both UDP and TCP traffic. This only requires two commands; one for TCP and one for UDP. This needs to be done either as a sudo user or using `sudo` at the beginning of the command.
     1. `firewall-cmd --permanent --add-port=514/tcp`
     2. `firewall-cmd --permanent --add-port=514/udp`
     3. `firewall-cmd --reload`

* After setting firewall rules, the next step was to edit the config file. The default location for the rsyslog.conf file is /etc/rsyslog.conf. The screenshot below shows the updated version of the config file that I have. Everything outside of the two rectangles is completely unchanged.

<img width="866" alt="image" src="https://github.com/user-attachments/assets/3da4db9e-a2f4-4a9b-a35b-93428b43acd5" />
To check if this worked, run `netstat -tupan | grep 514`. This command will display information about open ports. It should show up with both tcp and udp on 0.0.0.0.0:514. Just to be safe, it won't hurt to reload the firewall again and reload rsyslog using `systemctl restart rsyslog`.

* Next up is setting up the rsyslog client on web01. First, install rsyslog using `yum install rsyslog`. Then create a file called /etc/rsyslog.d/sec350.conf. In that file, type `user.notice @172.16.50.5`. In this line, user=syslog facility, notice=syslog priority, @=UDP, @@ means TCP (so we are only going to send UDP), and 172.16.50.5=Remote Syslog Server. Again, it is a good idea to restart rsyslog after making any changes.

* Lastly, we can test if this worked by running `tail -f /var/log/messages` on LOG01 and then running `logger -t test TESTFROMWEB01TOLOG01` on WEB01. At this point, the test message should be visible on the log server.

### Lessons Learned
* Be sure that network adapters are configured properly and activated using `nmtui`. If for some reason your adapter disappears while you are actively configuring things, you can find the MAC address of the VMs NIC in vCenter by checking the network adapters details in the VMs settings. This happened to myself and multiple other students, so be on the lookout for it.

* Restart services and firewall after making changes! If you don't, changes often will not go into effect.