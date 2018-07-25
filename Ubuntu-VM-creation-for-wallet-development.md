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

-- install VirtualBox Guest Additions for Linux 5.2.8 - 30 minutes
sudo apt-get install -y dkms build-essential linux-headers-generic linux-headers-$(uname -r) 
sudo apt-get install -y gcc make perl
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
sudo apt-get install -y pcmanfm gparted

--remove some useless packages
sudo apt remove snapd

```

# STEP 2 - Publish snapshot for public use. Create ubuntu_16.04_x64-openbox-v1 from Step 1 VirtualBox snapshot

1. Open Oracle VM VirtualBox Manager GUI app
2. select the image we worked on and make sure "Current State(changed)" is selected
3. Press "Clone" button; give it a name; Clone type: Full Clone ; Snapshots: Current machine state; press "Clone"
4. Open [CloneVDI](https://forums.virtualbox.org/download/file.php?id=29467&sid=7181b10b910928e5e3430c58f0e35162) and by keeping old UUID and enabling "Compact drive while copying" clone huge source *.vdi after VirtualBox(doens't do compacting) to destination packed *-clone.vdi ; once done switch those places 
5. Upload C:\Users\<Username>\VirtualBox VMs\<Created clone> to some public place

# STEP 3[skip to Step 4] - Get VirtualBox image where vanilla Ubuntu 16.04x64 server is installed
Download folder and run **ubuntu_16.04_x64-openbox-v1.vbox** file : [ubuntu_16.04_x64-openbox-v1](https://drive.google.com/open?id=1trf4lPNWNThcRes-7-q9hNyUd72_Gnvc)

**Sudo username:** ubuntu
**Sudo password:** ubuntu
**Root password:** ubuntu

# STEP 4[skip to Step 5] - Install omegacoin dependencies using ubuntu_16.04_x64-openbox-v1 image as a base

1. [OPTIONAL]set host VirtualBox \ Devices \ Shared Folders \ Shared Folders Settings \ Add Share - Folder path: E:\ ; Auto-mount; Make Permanent ; Do this on both virtual machines and reboot them; to copy omegacoin precompiled project to save time run #sudo cp -R ~/CLionProjects/omegacoin/ /media/sf_E_DRIVE/omegacoin on vm containing it and run #mkdir -p ~/CLionProjects/omegacoin/ #sudo cp -R /media/sf_E_DRIVE/omegacoin ~/omegacoin/ ; sudo chown -R ubuntu:ubuntu ~/omegacoin/ ; chmod 777 -R ~/omegacoin/

2. Give 2 Cores and 3GB of RAM to vm with VirtualBox

3. Install following dependencies for Ubuntu 16.04x64
```bash
#!/bin/sh
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install -y libdb4.8-dev libdb4.8++-dev
sudo apt-get install -y git autoconf build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils
sudo apt-get install -y libboost-all-dev
sudo apt-get install -y libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler
```

# STEP 5[skip to Step 6] - Compile latest wallet linux version using ubuntu_16.04_x64-omega-deps as a base image [**Official compilation instruction for Ubuntu 16.04x64 quick compilation**]
1. Download image with pre-installed dependencies and run ubuntu_16.04_x64-omega-deps.vbox : [link](https://drive.google.com/drive/u/5/folders/1DLuX17fT7vf10b4uc6T8FkWq6Av9sTfk) ; 

2. Login as ubuntu user and open terminal from openbox toolbar
**Sudo username:** ubuntu
**Sudo password:** ubuntu
**Root password:** ubuntu

3. Clone(1 minute) and compile(1 hour on 2 core 3 GB RAM) latest version of the wallet
```bash
-- image already contain some previous release version of the code with omegacoin official master branch remote configured
cd ~ ; rm -Rf ~/omegacoin
git clone https://github.com/omegacoinnetwork/omegacoin.git
cd ~/omegacoin
-- list available tag names and find the latest release tag name in https://github.com/omegacoinnetwork/omegacoin/releases
git tag -l
-- checkout by tag name. example for 0.12.5.1 version: git checkout tags/0.12.5.1
git checkout tags/<tag name>

-- autogen(30 sec), configure(1 min), make(42m53s), install(30 sec) and make binary light
./autogen.sh
./configure
make
sudo make install
sudo strip /usr/local/bin/omegacoind
-- feel free to use /usr/local/bin/omegacoind on x64 linux systems
```

# Step 6[Skip to Step 7] - Install clion using ubuntu_16.04_x64-omega-deps as a base image
1. install clion
```bash
cd ~
sudo apt-get install -y wget
wget https://download.jetbrains.com/cpp/CLion-2018.2-RC3.tar.gz
tar -xzf CLion-2018.2-RC3.tar.gz
--http://tipsonubuntu.com/2016/07/31/install-oracle-java-8-9-ubuntu-16-04-linux-mint-18/
sudo add-apt-repository ppa:webupd8team/java
sudo apt update; sudo apt install -y oracle-java8-installer
--start your 30 day clion trial
~/clion-2018.2/bin/clion.sh
nano ~/.local/share/applications/clion.desktop
[Desktop Entry]  
Version=1.0  
Exec=/home/ubuntu/clion-2018.2/bin/clion.sh 
Name=Clion 2018.2  
GenericName=Clion 2018.2   
Comment=Clion 2018.2   
Encoding=UTF-8  
Terminal=true  
Type=Application  
Categories=Application;Network;
-- make sure clion.desktop is executable
chmod +x ~/clion-2018.2/bin/clion.desktop
--in tint2 / Properties / Launcher and clion to toolbar
```
2. open terminal and build omega wallet for the first time from official branch
```bash
cd ~ ; rm -Rf ~/omegacoin
git clone https://github.com/omegacoinnetwork/omegacoin.git
cd ~/omegacoin
-- list available tag names and find the latest release tag name in https://github.com/omegacoinnetwork/omegacoin/releases
git tag -l
-- checkout by tag name. example for 0.12.5.1 version: git checkout tags/0.12.5.1
git checkout tags/<tag name>
-- autogen(30 sec), configure(1 min), make(42m53s), install(30 sec) and make binary light
./autogen.sh
./configure
make
sudo make install
sudo strip /usr/local/bin/omegacoind
```

3. start 30 day clion trial: ~/clion-2018.2/bin/clion.sh and create omegacoin project from source. Open clion terminal and run 
```bash
--compile code after change
make
--optional install
sudo make install
sudo strip /usr/local/bin/omegacoind
```
4. Start omegacoind with debug configuration to check how it works.

6. close clion and then in terminal run(to enable clion licensing window for someone who will use this image): rm -Rf ~/.CLion2018.2/

7. create snapshot clone with VirtualBox, pack it with CloneVDI tool and upload image into [ubuntu-16.04x64-omega-clion](https://drive.google.com/drive/u/5/folders/1BXNYzbzJdyiDQt3ECDVJ7BM7zcrHxcdm)


# Step 7- Developer loop from clion using [ubuntu-16.04-x64-omega-clion] as a base image
1. Download image with pre-installed dependencies and pre-compiled source code and
run/start ubuntu_16.04_x64-omega-clion.vbox : [link](https://drive.google.com/drive/u/5/folders/1BXNYzbzJdyiDQt3ECDVJ7BM7zcrHxcdm) ; 
**This will save your time significantly. Otherwise you would have to complete Steps 1-6 of this wiki by yourself!**

2. Login as ubuntu user
**Sudo username:** ubuntu
**Sudo password:** ubuntu
**Root password:** ubuntu

3. On github go to https://github.com/omegacoinnetwork/omegacoin and press "Fork" in to right corner
so your own fork will appear here: https://github.com/omegacoinnetwork/omegacoin/network/members.
Your objective is to create/close as many useful pull request as possible here: https://github.com/omegacoinnetwork/omegacoin/pulls

4. start 30 day clion trial: ~/clion-2018.2/bin/clion.sh and open existing omegacoin project in clion.

5. Update code with latest changes from offical branch and wait for project to re-index

6. Configure remote url of your forked branch:  

7. Start omegacoind with debug configuration. Here you can start to play with code brake points and latest released version of the wallet. Introduce some code change that solve one of the issues or cards described here: https://trello.com/b/ZoeSmaeh/omega-governance , https://github.com/omegacoinnetwork/omegacoin/issues, https://github.com/omegacoinnetwork/omegacoin/pulls

8. Commit and push to your github forked repo: 

9. Create/Update pull request: 

10. Wait for code review to pass: 

11. If code review didn't pass you should repeat steps 7, 8 and 9(update you pull request with newer commits):
https://github.com/omegacoinnetwork/omegacoin/pulls

12. Once code review passed your commits will be merged into main omega wallet codebase and you can continue development from step 7

# Step 8 - Developer loop from command line using ubuntu_16.04_x64-omega-deps as a base image
```bash
-- on github go to https://github.com/omegacoinnetwork/omegacoin and press "Fork" in to right corner
-- so your own fork will appear here: https://github.com/omegacoinnetwork/omegacoin/network/members
-- !!! so you can commit and push to your own fork and finally create pull requests here: 
-- https://github.com/omegacoinnetwork/omegacoin/pulls
cd ~
git clone <Your github fork https link(example: https://github.com/Zacorich/omegacoin.git)>
cd ~/omegacoin
git remote remove origin
git remote add origin <Your github fork https link(example: https://github.com/Zacorich/omegacoin.git)>
git remote remove upstream
git remote add upstream https://github.com/omegacoinnetwork/omegacoin.git
git remote -v
-- pull from your fork
git pull origin master
-- change code by implementing on of the feature here - https://trello.com/b/ZoeSmaeh/omega-governance
-- commit changes to your local branch with detailed comment message
-- push to your forked github repo origin 
-- finally create pull request from here https://github.com/omegacoinnetwork/omegacoin/pulls and explain what was changed
-- in details for further code review
-- wait for code review 
-- correct your code to pass code review and update your pull request
-- your code is pulled into https://github.com/omegacoinnetwork/omegacoin main repository and will be included in next
-- wallet release version
```