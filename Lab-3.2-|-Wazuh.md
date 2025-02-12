# Lab 3.2 | Wazuh
## Installing Wazuh and adding an agent
### Work Summary
This lab involved running Wazuh on jump01 and adding web01 as an agent. I had a few issues with this lab, namely with installing the correct .rpm file, but otherwise things went well. "Wazuh delivers robust security monitoring and protection for your IT assets using its Security Information and Event Management (SIEM) and Extended Detection and Response (XDR) capabilities. Wazuh use cases are designed to safeguard your digital assets and enhance your organization's cybersecurity posture." 

### Wazuh Install
* Installing Wazuh was simple but slow. I used the following commands to install Wazuh version 4.7 on jump01
1. `wget https://packages.wazuh.com/4.x/yum/wazuh-agent-4.7.5-1.x86_64.rpm`
2. `sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' WAZUH_AGENT_NAME='web01-luc' rpm -ihv wazuh-agent-4.7.5-1.x86_64.rpm`
* This may require you to install wget, but that should not be too big of an issue. 
* Once this install process is complete, it will tell you the username, password, and where to go to access the dashboard.

### Adding a Wazuh Agent
1. Find the groups screen in Wazuh, create a new group called linux
2. Find the agents screen in Wazuh, Deploy a new agent with the following configuration.
3. Fill out the requirements based on the OS and IP address for the device you are trying to add. In the case of Web01, I used these instructions from the lab:
     * Redhat/CentoS
     * CentOS 6 or higher (Note, it will work on rocky 8)
     * x86_64
     * 172.16.200.10
     * Linux
* This will give you the syntax for a command that you can run on Web01 to install the agent
* Then use the systemctl commands provided by Wazuh to Start the Wazuh agent on web01

### Finding Wazuh Agent Logs
* Based on [Wazuh documentation](https://documentation.wazuh.com/current/user-manual/manager/event-logging.html), logs appear to be in the /var/ossec/logs directory of the Wazuh server. This means that I can access agent logs from this directory on the Wazuh server.