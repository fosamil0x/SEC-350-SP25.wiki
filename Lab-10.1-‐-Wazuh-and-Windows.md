# Lab 10.1 | Wazuh and Windows
## Active Directory Firewall Rules, Windows Wazuh Agents, and Wazuh RDP Logs
### Work Summary
This lab involved creating a domain and joining a machine from a different network to it. It also involved adding Wazuh to Windows machines and viewing logs from the two agents.  

### Firewall Changes - fw-mgmt rules for Active Directory.
* I had to open up ports between my LAN and my MGMT networks in order to join my LAN workstation to the domain hosted in my MGMT network. The following rules were added in order to make this lab possible:
<img width="1186" alt="image" src="https://github.com/user-attachments/assets/0294de8f-5cbf-4bcc-ac47-72cb788f9867" />


### Windows Wazuh Agents
* Adding an agent to my Windows machines was pretty simple. In the Wazuh Dashboard, you can navigate to Agents and then Deploy a new agent. This will bring you to a page with options that will provide you with instructions based on you configuration requirements like operating system, agent name, wazuh manager IP address, and more.
* This was different for my mgmt02 box, which does not typically have access to my WAN in order to keep it more secure. One way to get around this is to TEMPORARILY allow traffic to the WAN via fw-mgmt. After installing the agent, it is best to disable that rule in order to keep it unavailable to the internet.

### Wazuh RDP Logs
* Part of this lab involved getting RDP logs in Wazuh when successful or failed login attempts occur. I had tried a few different things, like changes to my agents configs, restarting my agents, changes to my local_rules.xml file on my Wazuh manager, and restarting my Wazuh manager. In the end, I believe the solution was restarting my Wazuh manager enough times. After these changes, I was able to see the proper logs for the remote connections made to my MGMT02 box. 