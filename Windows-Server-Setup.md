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




 