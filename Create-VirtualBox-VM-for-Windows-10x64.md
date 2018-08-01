1. Get Official image from Microsoft[[link](https://gist.github.com/zmwangx/e728c56f428bc703c6f6)]. [Used download link for virtual box](https://az792536.vo.msecnd.net/vms/VMBuild_20180425/VirtualBox/MSEdge/MSEdge.Win10.VirtualBox.zip) from [official page](https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/) 
2. Extracted zip
3. Started *.OVA file and imported vmdk and vbox with 2+ GB RAM and 2+ CPUs (About 10Min on SSDs)
4. Created snapshot
5. Started VM (10min) and 90 day trial will start as well
6. Username: IEUser ; Password: Passw0rd!

# Clean Windows 10 RAM and CPU #
1. Turn Off Cortana - The second option is by launching the Settings app and on Privacy, go to Speech, inking, & typing, and click Stop getting to know me.
2. If you want to stop Microsoft from collecting personal information, you can go to the **Settings / Privacy / Diagnostics & Feedback** page and disable Sending most of the data to Microsoft
3. Type the word “performance” in the search bar and select the option “Adjust Appearance vs. Performance in Windows.” Set paging file to same amount of RAM used for VM.
4. Follow all tweaks - [here](https://github.com/Zacorich/omegacoin/wiki/Windows-10-Host-System-Tweaks)