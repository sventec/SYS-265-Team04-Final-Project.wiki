## Initial Setup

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

## Installing Docker

On the docker machine, execute the following commands to add the Docker repository and package to the system:

```bash
sudo apt update
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
sudo apt install docker-ce
```

## Installing Application Using Docker

Once Docker has been installed, we can install and start an application that runs from within a docker container on the machine. In this instance the service is Cockpit, but this can be substituted if desired.

```bash
docker run -d --name cockpit -p 8080:80 agentejo/cockpit
```

Cockpit can then be accessed from a web browser at `http://docker01-fosc:8080/`. The default credentials are: `admin:admin`, be sure to change them on first login.
