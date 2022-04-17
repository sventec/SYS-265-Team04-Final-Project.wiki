System/Network Configuration
Before we do anything, lets set the computer hostname to our liking

Using vim, edit the hostname file in /etc/hostname and change it
sudo vi /etc/hostname

Using vim, edit the hosts file in /etc/hosts and replace any and instances of your old hostname with the new one
sudo vi /etc/hosts

run a reboot for the new hostname to take affect

sudo reboot

run hostname to confirm the changed hostname

Netplan Configuration
Locate the 00-installer-config file in the /etc/netplan folder

Using vim and root privileges, configure the following in the netplan configuration file (sudo vi filename)

network:                                                     /etc/netplan/00-installer-config.yahml
  version: 2
  renderer: networkd
  ethernets:
    <INTERFACE>:
      addresses:
        - <IP>/<CIDR>
      gateway4: <GATEWAY IP>
      nameservers:
          search: [<SEARCH DOMAIN>]
          addresses: [<DNS IP 1>]
Save and quit the file

Escape* ;wq

Test the Network Configuration
i. Use the command `netplan try` you should get a warning saying system.md is stopping (_may need to use root access!_) 

ii. Press **Enter** to accept the new configuration

iii. Lets confirm the configuration is saved. Run `netplan apply`

iv. Assuming your netplan configuration file uses a valid information, you should be able to ping IP's and hostnames **in and out** of your local network
Installing Ansible
Install Ansible with the following command

sudo apt install ansible sshpass python3-paramiko

Check the succesful Ansible installation

ansible --version

Output should include a similar version number as below similar to below
image

Create an SSH authentication key with the following command

ssh-keygen

Using the created key and ssh copy id command, send the key to the deployment computers/users you want

ssh-copy-id user@hostname-of-deployer