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

1. 

## 7.3: Test Procedure

1. 