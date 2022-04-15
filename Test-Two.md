# Test Two

Test two is a test of the redundant DHCP capabilities of DHCP1 + DHCP2.

## Test Procedure

1. Either DHCP1 or DHCP2 is either powered off completely, or has their network adapter disconnected in vCenter. Either choice would completely disconnect the DHCP server from the network, thus causing DHCP to rely entirely on the remaining server.
    - As DHCP1 is set as the primary DHCP server, it can be disconnected to test the secondary server's capability to begin responding to requests.
2. On W1 or W2, as both machines obtain their IP address via DHCP, open a command prompt or PowerShell window.
3. Within the command prompt or PowerShell window, enter the following commands:
    1. `ipconfig /release`
    2. `ipconfig /renew`
4. Test internet connectivity by performing a `ping` to an external address or domain, such as `ping champlain.edu`
5. If the machine was able to successfully request and obtain a new DHCP lease, and is able to access the internet at this stage, redundant DHCP has been properly configured.
6. As a final step, remember to reconnect the network adapter or restore power to the disconnected DHCP server from Step 1.