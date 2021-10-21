# Steps on how to install docker on windows

https://docs.docker.com/desktop/windows/install/

**Click big blue button**

### Follow along with this guide
https://docs.docker.com/desktop/windows/install/#install-docker-desktop-on-windows

**Yay! Congrats!** 

### Troubleshooting
Noticed docker didn't start with an error that it was missing the WSL update package

* Started from Step 4 of this guide
> https://docs.microsoft.com/en-us/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package
> Click the hyperlink 'WSL2 Linux kernel update package for x64 machines'
> Install the update

* Do step 5 as administrator
> (right click powershell to run as administrator)

* Do Step 6
> Click on the hyperlink 'Ubuntu 18.04 LTS'
> It will take you to your windows store on your PC. It sucks. Say you don't have an account, if they ask. Click 'Get' and then I think that above the icon logo there will be a popup with a link to download, if not I guess mine just started automatically.

Open Windows search and open 'Ubuntu 18.04 LTS'

Then follow this to add your user name and password.
https://docs.microsoft.com/en-us/windows/wsl/setup/environment#set-up-your-linux-user-info

Reboot your machine

Try to start docker again

