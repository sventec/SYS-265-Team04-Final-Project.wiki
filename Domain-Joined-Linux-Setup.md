## Initial Configuration

### Network Configuration

The following should be set using `nmtui` and other standard programs, as done many times previously in SYS-265:

- Hostname: `util-fosc`
- IP/CIDR: `172.16.1.15/24`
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

## Adding Security Group to Sudoers

To allow the `linux-admins` security group to sudo on this box, as detailed in the project requirements, we must edit `/etc/sudoers` (using `visudo`), appending the following line to the bottom of the file:

```
%fosc.local\\linux-admins      ALL=(ALL) ALL
```

As done previously in SYS-265, use Active Directory Users and Computers to ensure that the linux-admins group has been created, and assign it to the named admin user.
