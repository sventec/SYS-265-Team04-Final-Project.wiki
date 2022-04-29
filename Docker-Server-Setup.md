# Initial Setup

Before doing anything Docker-related the box needs to be configured.

`Don't forget to hardwire the box properly before continuing with the below. (Change network adapter to LAN adapter)`

1. Create a new user using adduser and add this user to the sudo group. (make sure to set the password)
2. On the new Sudo account set the network configurations. To do so edit **/etc/netplan/00-installer-config.yaml** to look like the below:


       network:                                                     
         ethernets:
           <INTERFACE>:
             addresses:
               - <IP>/<CIDR>
             gateway4: <GATEWAY IP>
             nameservers:
                 search: [<SEARCH DOMAIN>]
                 addresses: [<DNS IP 1>,<DNS IP 2>]
          version: 2

3. After saving the above file run, "netplany try", and hit **ENTER** to accept the new configuration. Then enter, "netplan apply", to apply the changes.
4. Confirm the changes worked by entering, "ip a"
5. Now set the hostname by editing **"/etc/hostname"**, and check if the old hostname appears in **"/etc/hosts"**. If it does change this to the new hostname. To be safe run, **sudo hostnamectl set-hostname** _new-hostname_.
6. Now that this has been set restart the machine to apply the hostname change. To do so run, **sudo systemctl reboot**