# Lab 01 | VYOS Setup
## Basic Routing on FW01
***
### Work Summary
This portion of the lab involved getting a firewall configured with three interfaces / network adapters. The point of this section of the lab was to join FW01’s three network interfaces to the appropriate networks and provide routing and NAT service to clients residing on those networks. This VM is running vyOS, which is a debian based open source network OS that can be used for things like routing, a firewall, and VPN. 

### Work Details

* First, I configured network adapters in vCenter to reflect what I would want in the VM. This involved adding a network adapter in the VMs settings and setting them to the correct networks. Network Adapter 1 is WAN, Network Adapter 2 is DMZ, and Network Adapter 3 is LAN.

<img width="672" alt="image" src="https://github.com/user-attachments/assets/87f0eb84-4291-48e3-a801-649eed56fc6a" />

* Next step was to set the VM's Hostname, in order, these are the commands I used:
     1. `configure`
     2. `set system host-name HOSTNAME_HERE`
     3. `commit`
     4. `save`
     5. `exit`

* After setting my hostname, I was able to assign interfaces with a description in order to better understand what interface is what in the VM. The following commands are what I used for this:
     1. `configure`
     2. `set interfaces ethernet ethX description DESCRIPTION_HERE`
     3. `commit`
     4. `save`
     5. `exit`
* Next up was setting the interfaces with proper addresses. The command for this is `set interfaces ethernet ethX address IPADDRESS/SUB_MASK`

* From there, my next step was to setup the Gateway and DNS for the SEC350 WAN. I used `set protocols static route 0.0.0.0/0 next-hop DEFAULT.GATEWAY.IP.ADDRESS` and `set system name-server DOMAIN.NAME.SERVER.ADDRESS` to configure those two items.

* At this point, I setup my web server VM in my DMZ. At this point, pings will not work from web01 because FW01 is not configured to translate IP address from the DMZ network. It also does not forward DNS from the DMZ subnet. The way to fix this is by using NAT and DNS forwarding on FW01. The following commands are how I did that:
     1. `configure`
     2. `set nat source rule 10 description "NAT FROM DMZ to WAN"`
     3. `set nat source rule 10 outbound-interface eth0`
     4. `set nat source rule 10 source address 172.16.50.0/29`
     5. `set nat source rule 10 translation address masquerade`
     6. `commit`
     7. `save`
* The above commands are specifically for NAT. In order to set up DNS forwarding, we need to tell FW01 to forward DNS requests from teh DMZ interface. See below for DNS forwarding:
     1. `configure`
     2. `set service dns forwarding listen-address 172.16.50.2`
     3. `set service dns forwarding allow-from 172.16.50.2`
     4. `set service dns forwarding system`
     5. `commit`
     6. `save`

### Lessons Learned
* configure, commit, save is what I need. This is the main way to start literally anything on the VYOS VM. As long as I can keep that in mind, it shouldn't be too bad :)