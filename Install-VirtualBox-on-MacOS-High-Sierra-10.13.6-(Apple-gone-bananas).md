1. Download and extract latest VirtualBox for Mac - [link](https://www.virtualbox.org/wiki/Downloads)
2. Start installation and follow instruction - [link](https://github.com/tekezo/Karabiner-Elements/issues/1017#issuecomment-377672459) . Basically run following code in "Script Editor" app. To get correct coordinates press CMD+SHIFT+4 keys combination while cursor is over "Allow" button in System Preferences / Security & Privacy / General for "Oracle...". This is a new feature of Apple to block 3rd party "kext" - kerlen extensions - [Apple Official Note](https://developer.apple.com/library/archive/technotes/tn2459/_index.html)
   ```bash
   tell application "System Events" to click at {880, 511}
   ```
3. Once allow button disappeared being clicked by the script not your cursor(that is ridiculous!) try to install VirtualBox again and it should succeed
4. Also to Allow Apps to run from Anywhere in macOS Gatekeeper you need to run following terminal command and you will see selection removed by Apple in System Preferences / Security & Privacy / General
   ```bash
   #to enable "Anywhere" selection
   sudo spctl --master-enable
   #to disable "Anywhere" selection
   sudo spctl --master-disable
   ```

