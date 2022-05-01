# MGMT1 Setup

Prior to completing the below installation and setup steps, it's possible that a Windows Server 2019 GUI installation must be completed. If this is the case, use all default settings/Accept all prompts, and set a strong default Administrator password. Then, proceed with the remainder of this guide.

## Initial setup

### IP address, DNS address, and Hostname Configuration
Open the **command prompt** using the search bar on the desktop

Enter the command `sconfig`. A blue or black screen with numbered options should appear

Using the navigation menu prompted:
1. Set the IP address using the **Network Settings** option (`option 8`)

        i. Select the network adapter to configure

        ii. Set the **IP address** along with its **subnet address** as prompted

        iii. Set the primary **DNS address** as prompted

        iv. Return to Main Menu (`option 4`)

2. If not set by default, set **Windows Update Settings** to Manual (`option 5`)
    
        i. Enter "M" in the prompt to specify Manual Updates
    
        ii. A pop-up should appear confirming Manual Updates


3. Set the **system hostname** using the **Computer Name** option (`option 2`)

        i. A domain Administrator's credentials will be required to change the hostname if that computer is already Domain joined.


***


_Once the hostname is set, an automatic restart should be prompted_

_After Reboot, **re-enter into sconfig** through the command prompt. Your Computer name should be changed, and IP configurations should be saved._


***


4. Join the computer to the **Domain** with the **Domain/Workgroup** option (`option 1`)

        i. Enter "D" to specify Domain joining
    
        ii. Enter the name and suffix of the domain (domainname.com)
   
        iii. Enter the username and password of a **Domain Administrator account**

   _A pop-up should appear welcoming you to the domain_

_The computer should now be able to ping other devices on your network by IP and hostname_ 



## DNS Records

**Note: Forward DNS Records for Both Domain Controllers, and MGMT should automatically be created**
 
1. Create a forward lookup for each machine active on your network.
2. Before you are able to create reverse lookups for these machines we need to create a zone. To do so enter the appropriate Zone IP.
3. Then you can simply create the reverse lookups by going into each forward lookup and unchecking (applying) and rechecking (applying) the "Update the Associated PTR Record". If this does not work you will have to manually create them in the reverse lookup folder.

## SSH Server Installation

For management via Ansible, an SSH server must be installed and configured on MGMT1. Enter the following PowerShell commands on the machine to install and start OpenSSH Server:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

## Group Policy Setup/Configuration

### Desktop background GPO Deployment 

**1. Create a domain shared folder with the .jpg wallpaper embedded**

    i. If not already created, create a new folder inside of the **C:\** drive called **WallpaperGPO**

    ii. Place your .jpg image that you want as the background inside of the **C:\\WallpaperGPO** folder

    iii. Right click the WallpaperGPO folder and navigate to the **sharing menu** inside of the folder properties

    iv. Click **advanced settings**, and check off the box labeled share this folder. Enter a share name and create the share.

2. Back inside the folder properties, click **share**. In the drop down menu type these _three groups_:

  - _Domain Computers_ 
  - _Domain Users_
  - _Administrators_

3. Hit check names box, the text should become underlined, then click add. Your table or selected objects should look similar to below:

<img src="https://user-images.githubusercontent.com/71137013/166125610-6e5db38a-8358-45ba-a081-8483a8282638.png" width=450 height=150>

### Enable and Configure the Group Policy

**_i._** Open the Server Manager

**_ii._** Under the **tools** menu, select **Group Policy Management** 

**_iii._** Navigate to the following directory: Domains,yourdomainname

**_iv._** Right click your domain, and click **Create new GPO in this domain and link it here**; name it and save 

<img src="https://user-images.githubusercontent.com/71137013/166126996-83df8884-4c0a-4a71-8252-0da8ac9e946a.png" width=200 height=200>

Your directory should now look similar to above

Right click the new **Wallpaper GPO - edit - and open** the following directory:

    User configuration - policies - admin templates - desktop - desktop - Desktop Wallpaper, then click edit policy setting 

_**Turn on the Wallpaper Policy Setting**_

_**i.** Check the box to enable the policy setting and enter the shared path of the wallpaper .jpg from earlier_

<img src="https://user-images.githubusercontent.com/71137013/166127099-11a89e67-f774-4a6c-ad07-3d1684397ce5.png" width=200 height=200>

_**ii.** Click apply and okay_



A corporate wallpaper should now be applied to all domain users, computers and admins!

### Remote Desktop GPO Deployment  

Open the Local Group Policy Editor, and expand into _Computer Configuration >> Administrative Templates >> Windows Components >> Remote Desktop Services >> Remote Desktop Session Host >> Connections_. 

    i. In the menu on the right, click Allow users to connect remotely using Remote Desktop Services. 

    ii. Select Enabled and click Apply if you want to enable Remote Desktop.

    iii. Click on your new GPO , and under the Security Filtering, add any computers or users to include in the Group Policy 

<img src="https://user-images.githubusercontent.com/71137013/166159052-9056e451-e406-48ba-a01b-0c323d54bad3.png" width=300 height=150>

    iv. Go into a command prompt and issue a "gpupdate /force - logout - re-login 

Remote Desktop is now enabled on the specified computers!















 