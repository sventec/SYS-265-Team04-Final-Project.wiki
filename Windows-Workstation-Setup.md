## Follow the below steps for both WKS01 and WKS02

### Wiring
1. Hardwire the machine by editing the machine's settings and changing the Network Adapter to the custom LAN adapter.
### Remainder of Setup
2. Log in to Champuser using the default password and reset the password.
3. For now we will temporarily be using a static IP address (WKS01=172.16.1.100 & WKS02=172.16.1.101).
4. Netmask=255.255.255.0, Gateway=172.16.1.2, Primary DNS=172.16.1.12(DC01), Alternate DNS=172.16.1.13(DC02).
5. Set the hostname to WKS0#-groupname and set the Domain to groupname.local
6. After restarting the boxes the domain users should be accessible and connectivity should work appropriately.