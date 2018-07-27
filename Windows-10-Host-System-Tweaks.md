1. Disable Windows Defender to get extra 140MB of ram and less CPU usage - [HOW TO](https://www.windowscentral.com/how-permanently-disable-windows-defender-windows-10). If you're running Windows 10 Pro, Enterprise, or Education, you can use the Local Group Policy Editor to disable Windows Defender Antivirus on your computer permanently using these steps:
    1. Use the Windows key + R keyboard shortcut to open the Run command.
    2. Type gpedit.msc and click OK to open the Local Group Policy Editor.
    3. Browse the following path: Computer Configuration > Administrative Templates > Windows Components > Windows Defender Antivirus
    4. On the right, double-click the Turn off Windows Defender Antivirus policy.