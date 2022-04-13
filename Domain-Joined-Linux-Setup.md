## Initial Configuration

### Network Configuration

The following should be set using `nmtui` and other standard programs, as done many times previously in SYS-265:

- Hostname: `dhcp1-fosc` and `dhcp2-fosc`, respectively
- IP: `172.16.1.10`, `172.16.1.11`
- Gateway: `172.16.1.2`
- DNS: Primary `172.16.1.12`, Secondary `172.16.1.13`

### User Creation

Then, create a user and add it to the wheel/sudo group.

### Domain Join

Run the below command to install the necessary packages.

```
sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd
```

The command below joins the domain.

```
realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
```

To check that it was domained join run the below command

```
realm list
```
