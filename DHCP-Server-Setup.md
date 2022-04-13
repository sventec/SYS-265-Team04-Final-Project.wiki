# Initial Configuration

The following should be set using `nmtui` and other standard programs, as done many times previously in SYS-265:

- Hostname: `dhcp1-fosc` and `dhcp2-fosc`, respectively
- IP: `172.16.1.10`, `172.16.1.11`
- Gateway: `172.16.1.2`
- DNS: Primary `172.16.1.12`, Secondary `172.16.1.13`

Then, create a `deployer` user and add it to the sudoers group.

Finally, create the file `/etc/sudoers.d/deployer` and add the following line to the file, on each machine:

```
deployer    ALL=(ALL)    NOPASSWD: ALL
```

