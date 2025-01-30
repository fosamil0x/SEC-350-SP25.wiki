# Lab 02.1 | Standardizing on Timezone
## Fixing Timezones on Web01, Log01, and RW01
### Work Summary
This short lab involved editing the config file for rsyslog to make better timestamps on logs. The process was fairly simple, but it did vary slightly between operating systems. 

### Work Details

* First, I logged in on RW01 and navigated to the config file /etc/rsyslog.conf using VI or Nano (I prefer VI). 

* Next step was to edit the config file by commenting out one line that changes the format of the timestamp. The screenshot below shows what it should look like:
     
<img width="562" alt="image" src="https://github.com/user-attachments/assets/df3630b9-1411-47e1-80a5-85d45f1a4e3a" />

* After this change, restart rsyslog using `systemctl restart rsyslog` or `sudo systemctl restart rsyslog`, I did the same thing on Web01 and Log01. Since those servers are running a different OS, the line that gets commented out is slightly different. However, we are still commenting out the global directive for using default timestamp format. See below for details:
<img width="900" alt="image" src="https://github.com/user-attachments/assets/31544171-7248-4c42-aa81-1aae7cb0cf43" />
<img width="1021" alt="image" src="https://github.com/user-attachments/assets/700fa2fb-9e80-426e-ac94-ec2cd324dd7b" />

* Lastly, we can test that this works by running a log message by running the command `logger -t test timeonXXXXX`, where XXXXX is whatever machine you want to test. Following that, we can run `sudo cat /var/log/messages | grep timeonXXXXX` or `sudo cat /var/log/syslog | grep timeonXXXXX`. The file being concatenated depends on what OS you are on, as that will affect the default location for logs. After configuration changes, you should see a message with a full timestamp from your logger test. Making these configuration changes will enhance your logs by including full timestamps and providing further insight into what is happening in your environment.

### Lessons Learned
* Restart services! Changes will not go into affect without restarting a service.

* Don't forget to send the test message! Otherwise you won't find anything by using grep.

* Pay attention to default locations! /var/log/messages is the default location on Rocky, and /var/log/syslog is the default location for Ubuntu.