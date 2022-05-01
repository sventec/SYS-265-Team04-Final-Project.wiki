# RVTM - Matrix

| Requirement | Description | Test |
| ----------- | ----------- | ---- |
| 1 | Redundant AD infrastructure using [DC1 + DC2](Domain-Controller-Setup). One should be able to turn off DC1 or DC2, and still be able to manage AD and login via [W1 + W2](Windows-Workstation-Setup) + [MGMT1](Windows-Server-Setup). | [1](./test-one) |
| 1.1 | Derived - Connectivity Testing for Milestone 1. W1, W2, and MGMT1 should be able to get to internet resources via FW2 by Name and IP Address. | [1](./test-one) |
| 2 | [DHCP1 and DHCP2](DHCP-Server-Setup) should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. | [2](Test-Two) |
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. | [3](Test-Three) |
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook. | [5.2](Test-Five#52-test-procedure) |
| 5 | [MGMT1](Windows-Server-Setup), [DC1, DC2](Domain-Controller-Setup), [DFS1, DFS2](DFS-Server-Setup) and your [workstations](Windows-Workstation-Setup) represent your Active Directory Infrastructure.  The domain name is `fosc.local`.  Join all Windows systems to the domain and at least one of your Linux systems. | [6](Test-Six) |
| 6 | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). | [1](./test-one) |
| 7 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!) | [5.1](Test-Five#51-test-procedure) |
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. | [7.1](Test-Seven#71-test-procedure) |
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. | [7.2](Test-Seven#72-test-procedure) |
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. | [7.3](Test-Seven#73-test-procedure) |
| 11 | Use Ansible to install an apt-package. | [4](Test-Four) |
| 12 | Use Ansible to install a yum package. | [2](Test-Two) |
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. | [4](Test-Four) |
| 14 | Use Ansible to add a new Windows domain user. | [4](Test-Four) |
