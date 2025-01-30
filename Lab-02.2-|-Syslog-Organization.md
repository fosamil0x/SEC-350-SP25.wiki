# Lab 02.2 | Syslog Organization
## VYOS Password, SSH Keys, Authpriv and VYOS Authentication Logs, rsyslog Changes, Lessons Learned
### Work Summary
This lab involved editing the config file for rsyslog to make better logs on log01. This took quite a bit of work, and I had plenty of things go wrong. Fortunately, I was able to figure things out and make it happen. I was able to set up my mgmt01 box, organize logs on log01, see login authorization events, and install tree on log01.

### Work Details

### VYOS Password
* This was probably the easiest part of the lab and only involved a few commands. This is how I changed the password for my vyos user:
     1. `configure`
     2. `set system login user [username] authentication plaintext-password [password]`
     3. `commit`
     4. `save`

### SSH Keys
* This was not an issue that I encountered in this lab, but there are a few ways to use SSH Keys. The way that I have done it in the past has been through running the command `ssh USERNAME@HOSTNAME_OR_IP_ADDR`. For new connections, this asks if you want to trust a fingerprint, which I answer yes to if it's the correct host and username. I then input the password for the user I am trying to login as and that typically works for me.

### Authpriv and VYOS Authentication Logs
* Authpriv is an authorization message that can be sent to the log server under the folder for a given hostname. I was able to configure this by editing a config file (/etc/rsyslog.d/sec350-client.conf) on web01 to include the line `authpriv.* @LOG_SERVER_IP`. This allows authentication logs to be sent to log01, which helps keep things more organized.

* We can do the same thing for our authentication logs on our VYOS server by changing a configuration. The following commands will adjust the VYOS configuration to send authentication logs to log01:
     1. `configure`
     2. `set system syslog host 172.16.50.5 facility authpriv level info`
     3. `commmit`
     4. `save`

### rsyslog Changes
* This lab involved two large changes for rsyslog. The first was editing the config file /etc/rsyslog.conf to comment out changes we made in a previous lab. The screenshot below highlights this update:
<img width="484" alt="image" src="https://github.com/user-attachments/assets/7b3b6195-4e20-4555-9478-0bb10d108fcb" />

* The second change made was to allow for improved logging from web01. This was done by adding a new config file into the /etc/rsyslog.d directory and then restarting rsyslog. The file can be found [here](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf), but the content of file is in the screenshot below:
<img width="752" alt="image" src="https://github.com/user-attachments/assets/fe5643c0-46bb-4b28-865b-52ea1b4a6f4f" />


### Lessons Learned / Difficulties
* Restart VMs after configuring networking information. I spent a long time troubleshooting why mgmt01 had no connectivity, and the only way I was able to fix it was restarting the VM. In retrospect, restarting the network adapter should have the same effect. 

* Check ALL config files that you have made when errors occur. I had an extra character in the /etc/rsyslog.d/sec350-client.conf file on web01. This prevented UDP traffic from reaching log01 and made the new file on log01 in /etc/rsyslog.d useless. After updating the config file on web01 and restarting rsyslog, things worked properly.

* Using yum may not work on some servers/OS's that are older. log01 did not have tree installed by default, and the heart of the issue was in the config file for yum. If you have to update the config file for yum in order to install a service or command, start [here](https://www.tecmint.com/fix-cannot-find-a-valid-baseurl-for-repo/) from the section that covers Internet and DNS working properly, but yum still failing.

* Be patient. Things are likely