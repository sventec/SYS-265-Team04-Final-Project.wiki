Network Configuration

Locate the 00-installer-config file in the /etc/netplan folder 

Use root privileges to configure the following in the netplan configuration file: 

`network:
  version: 2
  renderer: networkd
  ethernets:
    <INTERFACE>:
      addresses:
        - <IP>/<CIDR>
      gateway4: <GATEWAY IP>
      nameservers:
          search: [<SEARCH DOMAIN>]
          addresses: [<DNS IP 1>]`


