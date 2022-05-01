# MGMT02 Setup

## Initial Setup

Before we do anything, lets set the computer hostname to our liking 

- Using **vim**, edit the hostname file in _/etc/hostname_ and change it 

`sudo vi /etc/hostname`

- Using **vim**, edit the hosts file in _/etc/hosts_ and replace any and instances of your old hostname with the new one

`sudo vi /etc/hosts`

**run a reboot for the new hostname to take affect**

`sudo reboot`

run `hostname` to confirm the changed hostname

### Netplan Configuration

Locate the **00-installer-config** file in the **/etc/netplan** folder 

Using **vim and root privileges**, configure the following in the _netplan configuration file_ (sudo vi filename)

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

_Save and quit the file_ 

Escape* `;wq`

### Test the Network Configuration

    i. Use the command `netplan try` you should get a warning saying system.md is stopping (_may need to use root access!_) 

    ii. Press **Enter** to accept the new configuration

    iii. Lets confirm the configuration is saved. Run `netplan apply`

    iv. Assuming your netplan configuration file uses a valid information, you should be able to ping IP's and hostnames **in and out** of your local network

## Installing Ansible

Install Ansible with the following command 

`sudo apt install ansible sshpass python3-paramiko`

Check the succesful Ansible installation

`ansible --version`

- Output should include a similar version number as below **similar to below**

![image](https://user-images.githubusercontent.com/71137013/163702730-09ca7e9a-14db-427c-bffa-326d6fe6d519.png)

Create an **SSH authentication key** with the following command

`ssh-keygen`

Using the created key and ssh **copy id command**, _send the key_ to the deployment computers/users you want

`ssh-copy-id user@hostname-of-deployer`

## Cloning Playbooks

If it hasn't already been completed via another build doc, clone the Ansible playbooks used in this setup as follows:

```
git clone https://github.com/sventec/SYS-265-Team04-Final-Project.git
cd SYS-265-Team04-Final-Project
```

## Bootstrapping Windows Machines

Finally, after OpenSSH has been configured on all target machines (build docs for other machines are fully complete), a bootstrapping playbook must be run to install Python on all the Windows targets. This allows Ansible to interact with the targets, as Python is a prerequisite for all modules other than the `raw` and `script` modules. Perform the following:

```
cd other-reqs-playbook/
ansible-playbook -i hosts bootstrap-python.yml -k windows
```
