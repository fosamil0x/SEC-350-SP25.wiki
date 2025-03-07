# Lab 6.1 | Port Forwarding
## Using Port Forwarding in VYOS, Passwordless/Key Based SSH User, and adding a Wazuh Agent
### Work Summary
This lab involved enabling port forwarding on VYOS using NAT, creating a passwordless ssh user on a jump box, and adding a wazuh agent to that jump box.  

### Port Forwarding
* Port forwarding in VYOS is pretty simple. I set up two NAT rules, one for SSH and one for HTTP, that would automatically route anything in WAN to either the jump box or the web server in the DMZ based on the destination port. The screenshot below shows the output of running `show nat` on fw01-luc.
<img width="749" alt="image" src="https://github.com/user-attachments/assets/2daf3fa6-8fe7-4f74-a8be-263060a1f00f" />
* This means that any WAN traffic with a destination port of 80 is directed to my web server without using static routes. This also means that WAN traffic with a destination port of 22 is directed to my jump box, which is currently the decommissioned log server from earlier this semester.

### Passwordless SSH user
* Creating a passwordless SSH user was pretty simple, but it's important to follow the steps closely. In order, here's what I did:
1. On fw01 in configure mode, `set service ssh listen-address 172.16.150.2` and `delete service ssh listen-address 0.0.0.0`. This disables SSH from anything outside of LAN because it only listens for SSH traffic on LAN. Then `commit` and `exit`
2. Create the following firewall rule on WAN-to-DMZ
<img width="659" alt="image" src="https://github.com/user-attachments/assets/5522fe45-f8ae-4335-899f-283416d03646" />

3. Create the NAT rule related to SSH (rule 11) as shown in the Port Forwarding section of this tech journal.

4. On rw01, create the directory `/home/username/keys` and create a key pair using `ssh-keygen -t rsa -b 4096 -C "Key for SSH access to jump"`. Then CD to the directory /home/username/keys.
5. Enter file in which to save the key (/home/username/.ssh/id_rsa): jump-username

6. On jump-username, create a user as root using `adduser username-jump` and add a password using `passwd username-jump`.
7. Log in as the new user and use `mkdir ~/.ssh` to create a directory for the key you generated before.

8. On rw01, copy the public key (jump-username.pub) to jump using `ssh-copy-id -i /home/username/keys/jump-username.pub yourname-jump@jumpIPAddress`
9. Finally, test to see if ssh works using `ssh -i /home/username/keys/jump-username yourname-jump@jump`. This should ask for a passphrase for your key, not the password of the user.
10. To make it passwordless, start the ssh agent using `eval $(ssh-agent)`. Then add your ssh key using `ssh-add /home/username/keys/jump-username`.
11. Finally finally, use `ssh -i /home/username/keys/jump-username yourname-jump@jump`. It should not prompt for a passphrase or a password.


### Adding a Wazuh Agent
* I used log01 for my jump box for this lab, as we were told to figure out a solution to a package conflict within the lab. After configuring log01 with the correct IP address information and hostname, I navigated to the Wazuh dashboard from mgmt01 and clicked on Agents. From there, I selected the necessary options to configure a Wazuh agent on a CentOS 7 box. The following command is what the Wazuh dashboard provided to me. This command was used to install the Wazuh agent and configure it with a manager IP address and a name for the wazuh dashboard to recognize. 
1. `curl -o wazuh-agent-4.7.5-1.x86_64.rpm https://packages.wazuh.com/4.x/yum/wazuh-agent-4.7.5-1.x86_64.rpm && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='default' WAZUH_AGENT_NAME='jump-luc' rpm -ihv wazuh-agent-4.7.5-1.x86_64.rpm`
* This may look different for other users, but this worked for me. Again, I switched things up by using the log01 machine as my jump box, rather than moving my Wazuh manager to a different machine. This means that Wazuh is still being hosted on the jump box in vcenter. In my environment, that box has a hostname of wazuh-luc.