Scripts:
* [Win10-Initial-Setup-Script](https://github.com/Disassembler0/Win10-Initial-Setup-Script)
* [Windows 10 Debloater](https://github.com/Sycnex/Windows10Debloater)

Essentials:
* [7-Zip](https://www.7-zip.org/)
* [EarTrumpet](https://apps.microsoft.com/store/detail/eartrumpet/9NBLGGH516XP)
* [Notepad++](https://notepad-plus-plus.org/downloads/)
* [VLC](https://www.videolan.org/vlc/)
* [Fan Control](https://getfancontrol.com/)
* [HiDrive](https://my.hidrive.com/#login)
* [Bvckup2](https://bvckup2.com/)
* [Adobe Reader](https://get.adobe.com/de/reader/)
* [IrfanView](https://www.irfanview.com/64bit.htm)
* [f.lux](https://justgetflux.com/)
* [Little Big Mouse](https://github.com/mgth/LittleBigMouse)
* [MediaInfo](https://mediaarea.net/de/MediaInfo)
* [Media Info Lite](http://www.codecguide.com/download_other.htm)
* [Python](https://www.python.org/downloads/)
* [PyCharm](https://www.jetbrains.com/pycharm/download/#section=windows)
* [LibreOffice](https://de.libreoffice.org/download/download/)
* [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
* [WinSCP](https://winscp.net/eng/download.php)
* [Git-SCM](https://git-scm.com/downloads)
* [Tortoise Git](https://tortoisegit.org/download/)
* [Agent Ransack](https://www.mythicsoft.com/agentransack/)
* [Steam](https://store.steampowered.com/about/)
* [Spotify](https://www.spotify.com/de/download/windows/)
* [Scanner](http://www.steffengerlach.de/freeware/)

Winget:
```winget install --id=7zip.7zip -e && winget install --id=Mozilla.Firefox -e  && winget install --id=File-New-Project.EarTrumpet -e  && winget install --id=Notepad++.Notepad++ -e  && winget install --id=VideoLAN.VLC -e  && winget install --id=IrfanSkiljan.IrfanView -e  && winget install --id=IrfanSkiljan.IrfanView.PlugIns -e  && winget install --id=flux.flux -e  && winget install --id=mgth.LittleBigMouse -e  && winget install --id=MediaArea.MediaInfo.GUI -e  && winget install --id=TheDocumentFoundation.LibreOffice -e  && winget install --id=PuTTY.PuTTY -e  && winget install --id=WinSCP.WinSCP -e  && winget install --id=Git.Git -e  && winget install --id=TortoiseGit.TortoiseGit -e  && winget install --id=Mythicsoft.AgentRansack -e  && winget install --id=Valve.Steam -e  && winget install --id=Spotify.Spotify -v "1.2.24.756.g7a7fc7f0" -e  && winget install --id=Cyanfish.NAPS2 -e  && winget install --id=VSCodium.VSCodium -e ```

Quicklaunch Bar: `%USERPROFILE%\AppData\Roaming\Microsoft\Internet Explorer\Quick Launch`

Kontext Menü anpassen:
1. Key `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Classes\IrfanView.jpg\shell\[Name]` anlegen.
2. Darin String `icon` mit Wert `"C:\\Program Files\\....exe"` anlegen.
2. Darunter Key `command` anlegen mit String `(Standard)` mit Wert `"C:\\Program Files\\....exe" "%1"`

[Open cmd in right-click-menu](https://www.windowscentral.com/add-open-command-window-here-back-context-menu-windows-10)

[Taskbar item width](https://github.com/Mechatronikus/Tipps-und-Tricks/blob/master/taskbar-item-width.reg)

[Realtek Audio Treiber](https://www.techpowerup.com/forums/threads/realtek-audio-console-cant-connect-to-rpc-service.254937/post-4258516):
1. Mit [DDU](https://www.wagnardsoft.com/) alten Treiber deinstallieren.
2. [Generic-UAD-Driver](https://github.com/pal1000/Realtek-UAD-generic/releases) installieren.
3. Sicherstellen, dass RPC Dienst aktiviert ist.
4. Sicherstellen, dass Audio-Treiber-Dienst im Autostart aktiviert ist.
5. Realtek Audio Console sollte jetzt funktionieren.

[FrSky Taranis in Win 10](https://www.youtube.com/watch?v=SDnRSL3rDwM)
Geräte-Manager -> libusb devices -> better usb hs (oder so ähnlich) -> Eigenschaften -> Vorheriger Treiber