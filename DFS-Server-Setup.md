# DFS1 & DFS2 Setup

Each of the commands & steps specified below should be repeated on both DFS1 **and** DFS2, unless otherwise specified in that section.

## Initial Setup

### Connectivity

Use the `sconfig` utility to set the following:

- Hostname: dfs01-fosc and dfs02-fosc, respectively
- IP: Static IPs as specified in the build specification (or addresses that are not being used)
- Gateway: Pointed to FW1's IP address
- DNS: Primary pointed to DFS1 and alternative pointed to DFS2
- Windows Updates: Manual

Following this, restart each DFS to apply the hostname changes.

## Initial File Server and folder setup

1. On mgmt install the file server role on both DFS1 and DFS2.
2. Use computer management on each of these servers to create a new share named after them (on DFS1 name it dfs1). Make the folder path 'C:\dfs1'. Set the folders permissions to allow Domain Admins full access & others read-only access.
3. To test that these worked follow the below

  `On WKS using an ad admin account perform the following two commands with the proper substitution of dfs1 and dfs2. Command 1, 'dir \\dfs1-yourname\dfs1\', Command 2, 'echo "TESTFILE DFS1" > \\dfs1-yourname\dfs1\dfs1.txt'. After this, you should be able to cat the file and see the text appended.`

## Installing DFS

1. Install DFS Management Tools feature as a Remote Server Admin tool for file services on MGMT01.
2. Add the two server roles DFS Namespace and DFS Replication for file and storage services on MGMT01
3. Add DFS Replication server role to both DFS1 and DFS2. Open the DFS Management Console under file & storage services on MGMT01.

## Configure DFS Namespace

1. Through DFS manager on mgmt create a new namespace.
2. This namespace should be called, 'dfsshare', editing permissions should be set to 'allow all users read & write', and the local path should be, 'C:\DFSRoots\dfsshare'. Create this as a domain-based DFS namespace.


## Creating a folder in DFS Namespace

1. Inside the namespace to the right you want to click 'Create a new folder'.
2. Name this folder 'SYS265' and add the following to the folder targets, '\\dfs1-fosc\dfs1' & '\\dfs2-fosc\dfs2'.
3. Answer Yes to the prompt regarding Replication.
4. All the information should be accurate. When prompted with Primary member select 'DFS1-yourname'.
5. Leave 'Full Mesh' selected.
6. Everything should return green checks at the end.
7. These should now all be accessible via your workstation.

## SSH Server Installation

For management via Ansible, an SSH server must be installed and configured on both DFS1 and DFS2. Enter the following PowerShell commands on each machine to install and start OpenSSH Server:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```
