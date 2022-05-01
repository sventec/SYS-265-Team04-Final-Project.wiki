# DC1 & DC2 Setup

Each of the commands & steps specified below should be repeated on both DC1 **and** DC2, unless otherwise specified in that section.

## Initial Setup

### Connectivity

Use the `sconfig` utility to set the following:

- Hostname: dc01-fosc and dc02-fosc, respectively
- IP: Static IPs as specified in the build specification
- DNS & Gateway: Pointed to FW1's IP address, DNS pointed to DC1 on DC2 with the alternate as FW1
- Windows Updates: Manual

Following this, restart each DC to apply the hostname changes.

### ADDS Installation

On each DC, start Powershell by executing `powershell`.

Within Powershell, execute the following:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

Then, on **DC1 only**, execute the following Powershell command to create a new domain:

```powershell
Install-ADDSForest -DomainName fosc.local
```

This will restart DC1 once the installation process has completed.

### User Creation

After this restart, execute the following commands on **DC1 only** to create a named admin user for the domain:

```powershell
New-ADUser fosc-adm -AccountPassword(Read-Host -AsSecureString "Passwd") -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members fosc-adm
```

### Redundant DC Creation

Now, execute the following Powershell command on **DC2 only** to add it as a secondary ADDS and DNS server to the domain:

```powershell
Install-ADDSDomainController -InstallDns -Credential (Get-Credential "FOSC\fosc-adm") -DomainName "fosc.local"
```

At this point initial setup of DC1 and DC2 is complete. Proceed with the installation and configuration of services on MGMT1.

## Final Configuration

After MGMT1 is configured and DC1 & DC2 have been added to Server Manager, promote DC2 to a domain controller within Server Manager if prompted. The default settings can be used, but be sure to set a secure DSRM password.

## SSH Server Installation

For management via Ansible, an SSH server must be installed and configured on both DC1 and DC2. Enter the following PowerShell commands on each machine to install and start OpenSSH Server:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```
