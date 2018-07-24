# STEP 1[skip to Step 3] - Install and configure OpenBox + ObConf + Gnome terminal + VirtualBox Guest to get ubuntu_16.04_x64-openbox-v1
```bash
-- install xord + openbox - 385MB of aditional space - 5 minutes
sudo apt-get update && sudo apt-get upgrade
sudo apt-get install -y xorg openbox obconf feh lxappearance compton tint2 clipit lxpolkit
-- install gnome terminal & htop - +200MB - 2min
sudo apt-get install -y gnome-terminal htop
ubuntu
nano ~/.xinitrc
#!/bin/bash
exec openbox-session

startx

-- install VirtualBox Guest Addirions for Linux 5.2.8 - 30 minutes
sudo apt-get install -y dkms build-essential linux-headers-generic linux-headers-$(uname -r) gcc make perl
sudo mount /dev/cdrom /media/cdrom
cd /media/cdrom
sudo su
./VBoxLinuxAdditions.run
reboot
--Reboot your machine, and the Guest Additions will be working. You should see a 
--bit of a performance increase, as well as the extra features (shared clipboard, 
--shared folders, and more) awarded by this installation.

-- set gnome-terminal / Edit / Preferences / Shortcuts / Copy (Ctrl+C), Paste(Ctrl+V)
-- set host VirtualBox / Devices / Shared Clipboard / Bidirectional
-- test how copy-paste seamlessly works

--finish openbox installation
mkdir ~/.config
mkdir ~/.config/openbox
cp /etc/xdg/openbox/autostart.sh ~/.config/openbox/
cp /etc/xdg/openbox/menu.xml ~/.config/openbox/
cp /etc/xdg/openbox/rc.xml ~/.config/openbox/

nano ~/.config/openbox/autostart
lxpolkit &
#clipit & #a tray clipboard manager
compton & #the compositor
tint2 & #the panel

-- make sure when we login with ubuntu user it runs startx once if no display
nano ~/.bashrc
if [[ ! $DISPLAY && $XDG_VTNR -eq 1 ]]; then
  exec startx
fi

--install some file manager - 60M
sudo apt-get install -y pcmanfm

--remove some useless packages
sudo apt remove snapd

```

# STEP 2 - Publish snapshot for public use. Create ubuntu_16.04_x64-openbox-v1 from Step 1 VirtualBox snapshot

1. Open Oracle VM VirtualBox Manager GUI app
2. select the image we worked on and make sure "Current State(changed)" is selected
3. Press "Clone" button; give it a name; Clone type: Full Clone ; Snapshots: Current machine state; press "Clone"
4. Upload C:\Users\<Username>\VirtualBox VMs\<Created clone> to some public place

# STEP 3 - Get VirtualBox image where vanilla Ubuntu 16.04x64 server is installed
Download folder and run **ubuntu_16.04_x64-openbox-v1.vbox** file : [ubuntu_16.04_x64-openbox-v1](https://drive.google.com/open?id=1trf4lPNWNThcRes-7-q9hNyUd72_Gnvc)

**Sudo username:** ubuntu
**Sudo password:** ubuntu
**Root password:** ubuntu

# STEP 4[skip to Step 5] - Install clion with dependencies and compile wallet code starting from ubuntu_16.04_x64-openbox-v1 image as a base

