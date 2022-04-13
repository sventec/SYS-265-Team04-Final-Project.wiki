## Initial Configuration

### Network Configuration

The following should be set using `nmtui` and other standard programs, as done many times previously in SYS-265:

- Hostname: `dhcp01-fosc` and `dhcp02-fosc`, respectively
- IP: `172.16.1.10`, `172.16.1.11`
- Gateway: `172.16.1.2`
- DNS: Primary `172.16.1.12`, Secondary `172.16.1.13`

Then, ensure the DNS entries for both machines are up to date on our DNS server(s).

### Deployer User Creation

Then, create a `deployer` user and add it to the wheel/sudo group.

Finally, create the file `/etc/sudoers.d/deployer` and add the following line to the file, on each machine:

```
deployer    ALL=(ALL)    NOPASSWD: ALL
```

### SSH Key Setup

From the [previously configured](Ubuntu-Server-Setup) MGMT2 machine/Ansible controller, execute `ssh-keygen` and use default values to create an SSH key for Ansible deployment purposes. Once this has been completed, copy the SSH key to each DHCP server with the command:

```
ssh-copy-id deployer@dhcp0{1,2}-fosc
```

Make sure to enter the deployer account's password when prompted, and to accept any fingerprint warnings.

## Redundant DHCP Configuration

On MGMT2, our Ansible controller, clone the git config for this project that contains the Ansible playbook used to setup DHCP. Then, `cd` into the directory from which we can run our playbook:

```
git clone https://github.com/sventec/SYS-265-Team04-Final-Project.git
cd SYS-265-Team04-Final-Project/dhcp-playbook
ansible-playbook -i hosts dhcp-playbook.yml
```

At this point, DHCP services should be working, and the Windows workstations W1 & W2 can be converted over to obtaining IP addresses via DHCP.
