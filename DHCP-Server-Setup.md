## Initial Configuration

### Network Configuration

The following should be set using `nmtui` and other standard programs, as done many times previously in SYS-265:

- Hostname: `dhcp1-fosc` and `dhcp2-fosc`, respectively
- IP: `172.16.1.10`, `172.16.1.11`
- Gateway: `172.16.1.2`
- DNS: Primary `172.16.1.12`, Secondary `172.16.1.13`

### Deployer User Creation

Then, create a `deployer` user and add it to the whell/sudo group.

Finally, create the file `/etc/sudoers.d/deployer` and add the following line to the file, on each machine:

```
deployer    ALL=(ALL)    NOPASSWD: ALL
```

### SSH Key Setup

From the [previously configured](Ubuntu-Server-Setup) MGMT2 machine/Ansible controller, execute `ssh-keygen` and use default values to create an SSH key for Ansible deployment purposes. Once this has been completed, copy the SSH key to each DHCP server with the command:

```
ssh-copy-id deployer@dhcp{1,2}-fosc
```

## Redundant DHCP Configuration

... Ansible ...
