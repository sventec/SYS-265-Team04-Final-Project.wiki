# Test Seven - Group Policy Configurations

Test Seven is a test of Group Policy applying a corporate wallpaper to WKS1, WKS2, and MGMT1

## 7.1: Test Procedure

1. Open **File Explorer**, and navigate to the _shared folder_ with the .jpg wallpaper in it. Our folder is named _GPOWallpaper_.

2. Keep track of the name of the .jpg file, we are going to _grab another image_ to test with.  

3. **Find and save a new .jpg image**, and replace the current image in the shared folder with the new image. _All domain computers should now have access to this image via the network drive._ You can test this by trying to access the image on wks1 or wks2.

4. Open a **command prompt**, and issue a `gpupdate /force`, then type `logoff` to sign out

Sign back in, and all domain computers and users wallpapers should be changed to the image you chose. 

`gpupdate /force` may need to be issued on every computer, but if the wallpaper changes afterwards, then **GPO is supplying a corporate wallpaper.**

## 7.2: Test Procedure

1. Navigate to **Group Policy Management** in the **tools** dropdown bar on the **Server Manager**. Ensure the _Remote Desktop Users_ GPO is present in your _domain menu_, is **enabled**, and the is activated for **WKS1 and WKS2.**

2. Attempt an RDP Session between **WKS1 and WKS2 using hostname**, and domain admin**** credentials. 

3. If the RDP session is successful then the RDP GPO is performing its policy duty.

## 7.3: Test Procedure

1. In **Server Manager on MGMT01**, under the **tools** dropdown menu click **Active Directory users and Computers**. 

2. Under **Users**, right click, and **create a new user**. Give that User and _username and password, and save._

3. On a _workstation_, open a command prompt, and type `gpupdate /force`. Once that completes, type `logoff`.

4. Log on as the **new user account** just created, and navigate to **File Explorer -> Shared DFS folder in the Network Drive.** 

5. Inside this folder should be all _User Profiles_, including an entry folder with your new username and account. 

_You should be able to access your account and your user account folder only. If this works, then the Group Policy redirecting user profiles inside the DFS shared folder is working!_