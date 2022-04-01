## Main Configuration
### Wiring
1. In your environment edit the firewall’s settings. Here you will need two network adapters, in our case we only had one so we added another to make a total of two.
2. Set the first network adapter to the WAN network and then set the second network adapter to the LAN network.
3. After the above has been saved you can turn the machine on. (the load up may take a while)
### Assign Interfaces
4. When prompted for an option select **1** (assign interfaces).
5. Say no to any prompt other than “WAN interface name” and “LAN interface name”.
6. Set “WAN interface name” to **em0** and setup “LAN interface name” to **em1**
### Set IP Addresses
7. Select 2 to Set interface IP Address
   1. Select 1 to pick the WAN interface
   2. Respond no (or hit <enter>) when prompted about IPv6 or DHCP or HTTP
   3. The WAN address used is custom for each group on the network. In our case, ours was 10.0.17.204
   4. You are using a 24-bit subnet mask
   5. For the WAN, your upstream gateway is 10.0.17.2
8. Select 2 again to configure the other Interface's IP Address
   1. Select 2 to pick the LAN interface
   2. Respond no (or hit <enter>) when prompted about IPv6 or DHCP or HTTP
   3. Your LAN IP Address is 172.16.1.2
   4. You are using a 24-bit subnet mask

***

## To continue with the following instruction you need to have a functioning workstation in your environment. If you do not follow the steps at the bottom of the page.


### PfSense GUI setup via Windows
9. Via a windows machine on the network open a web browser and go to the IP address of your firewall’s LAN (172.16.1.2). When prompted with a warning of the page being unsafe click advanced and continue to the page.
10. Here we will sign in with the default PfSense credentials, **username**: admin, & **password**: pfsense.
11. On the first setup page set the hostname to “**fw01**-groupname”, the domain to “groupname.**local**”, and the primary DNS to “**8.8.8.8**”.
12. Continue to the next page and at the very bottom UNCHECK "Block private networks from entering via WAN".
13. On the final page set the admin password to whatever you desire

***

## Workstation Setup (Only for PfSense Setup)
1. Login to the machine with the default password of champuser.
2. Change the hostname of the machine to, “**WKS01**-groupname”
3. After you restarted the machine setup the network configuration to contain the following information. IP address = **172.16.1.100**, Subnet mask = **255.255.255.0**, Default gateway = **172.16.1.2**, DNS sever = **172.16.1.2**.
