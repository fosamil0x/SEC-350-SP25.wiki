# Lab 4.1 | Network Firewalls 1
## Further configs fw-mgmt and fw01
### Work Summary
This lab involved creating firewall zones and rules on both fw01 and fw-mgmt. We also configured RIP to allow for easier routing and used debugging techniques to figure out what we needed. Additionally, we exported firewall configs for VYOS to our githubs. 

### Firewall Zones
* Creating firewall zones was easy in VYOS. We can do this by creating a zone policy that has a name and an interface. The command I used for this was `set zone-policy zone ZONE-NAME interface ethX`, where ZONE-NAME was the name of the zone and ethX is the interface for that zone. For example, we have LAN on eth2. I used `set zone-policy zone LAN interface eth2` to create the zone for LAN.

### Firewall Rules
* Creating firewall rules was slightly more work, but still not bad. The main thing to remember is that firewall rules need to go both ways. For more info, look at the rules that we created for the WAN-to-DMZ and DMZ-to-WAN firewalls. 
1. `set firewall name WAN-to-DMZ default-action drop`
2. `set firewall name DMZ-to-WAN default-action drop`
3. `set firewall name WAN-to-DMZ enable-default-log`
4. `set firewall name DMZ-to-WAN enable-default-log`
* Rules here go both ways. This doesn't mean that all of our firewalls should be the same, but it does mean that we need a firewall for both directions of traffic (Network A to B and Network B to A).

### Assigning Firewall Rules to Firewall Zones
* Combining rules and zones is how we are able to secure our environments. The way this works is by using the following command syntax: 
1. `set zone-policy zone B from A firewall name A-to-B`
2. `set zone-policy zone A from B firewall name B-to-A`
3. `commit`
4. `save`
* In these cases, zone A from B represents from one zone to another (B -> A) and vice versa. 
* The biggest thing here is making sure you are applying the right firewall to the right zones. Take a second here to carefully read what you have and be sure that it is correct. The trick that I've noticed works for me is to go ABBA or BAAB.

### Configuring RIP
* RIP is a routing protocol that can be helpful for quickly sharing information. In a previous lab, we configured RIP to share the DMZ network on fw01 and we configured RIP to share the MGMT network. The commands below are how we did this:
* On fw01, enable RIP on eth2(LAN) and advertise the DMZ Network
1. `set protocols rip interface eth2`
2. #share routes to the DMZ
3. `set protocols rip network 172.16.50.0/29`
* On fw-mgmt, enable RIP on eth0(LAN) and advertise the MGMT network
1. `set protocols rip interface eth0`
2. `#share routes to the management network`
3. `set protocols rip network '172.16.200.0/28'`

### Debugging in VYOS
* One way to troubleshoot traffic issues is through debugging on VYOS. For example, after some of our configs, Wazuh could not get traffic from web01. A command that I used to examine this was `cat /var/log/messages | grep 1514 | head -1`. This command searched a log file for anything with 1514, a port that Wazuh attempts to connect with clients on. This helped me figure out what an issue was because it showed that it was dropping traffic because of DMZ-to-LAN-default-D, which is our default drop rule from earlier. This just means I needed to create rules to allow traffic to flow between DMZ and Wazuh.

### Exporting vyos configs
* Before exporting, I needed to get the config files. I did this by ssh-ing into my firewalls and copying the output of this command to a file titled with the name of the fw that I was on:
`show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"`. Again, I copied the output of that command into a file for fw01 and fw-mgmt. 
* I installed GIT on mgmt01 in order to export files from vyos to my github. Before installing git, I ran `sudo apt-get update` and `sudo apt upgrade` in order to allow GIT to install.
* Next, I installed GIT using `sudo apt install git`
* I then cloned my repo, set my user.name, set my user.email, created a classic personal access token, and added the token to my mgmt01 box.
* I then added my config files (fw01-week7.txt and fw-mgmt-week7.txt) to my SEC-350-SP25 repo.
* Lastly I added those files with `git add .` in terminal in my SEC-350 repo, committed the changes, and pushed them. The config files for [fw-mgmt-week7.txt](https://github.com/fosamil0x/SEC-350-SP25/blob/main/fw-mgmt-week7.txt) and [fw01-week7.txt](https://github.com/fosamil0x/SEC-350-SP25/blob/main/fw01-week7.txt) can be found by clicking those links. 