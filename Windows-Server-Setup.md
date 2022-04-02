# MGMT1 Setup

Prior to completing the below installation and setup steps, it's possible that a Windows Server 2019 GUI installation must be completed. If this is the case, use all default settings/Accept all prompts, and set a strong default Administrator password. Then, proceed with the remainder of this guide.

## Initial setup

### IP address, DNS address, and Hostname Configuration
Open the **command prompt** using the search bar on the desktop

type the command `sconfig` and hit enter. A blue or black screen with numbered options should appear

Using the navigation menu prompted:
1. Set the IP address using the **Network Settings** option (`option 8`)

    _**i.**_ Select the network adapter to configure

   _**ii.**_ Set the **IP address** along with its **subnet address** as prompted

   _**iii.**_ Set the primary **DNS address** as prompted

   _**iv.**_ Return to Main Menu (`option 4`)

2. If not set by default, set **Windows Update Settings** to Manual (`option 5`)
    
    _**i.**_ Enter "M" in the prompt to specify Manual Updates
    
    _**ii.**_ A pop-up should appear confirming Manual Updates


3. Set the **system hostname** using the **Computer Name** option (`option 2`)

    _**i.**_ A domain Administrator's credentials will be required to change the hostname if that computer is already Domain joined.


***


_Once the hostname is set, an automatic restart should be prompted_

_After Reboot, **re-enter into sconfig** through the command prompt. Your Computer name should be changed, and IP configurations should be saved._


***


4. Join the computer to the **Domain** with the **Domain/Workgroup** option (`option 1`)

    _**i.**_ Enter "D" to specify Domain joining
    
    _**ii.**_ Enter the name and suffix of the domain (domainname.com)
   
    _**iii.**_ Enter the username and password of a **Domain Administrator account**

   _A pop-up should appear welcoming you to the domain_

_The computer should now be able to ping other devices on your network by IP and hostname_ 




 




 