Treiber:
* [Mainboard Asus Z97 Pro-Gamer](https://www.asus.com/de/Motherboards/Z97PRO_GAMER/HelpDesk_Download/)
* [Grafikkarte Zotac GTX1080](https://www.nvidia.de/Download/index.aspx?lang=de)
* [Wacom PTK-640](https://www.wacom.com/de-de/support/product-support/drivers)
* [Scarlett 2i2 2nd Gen](https://customer.focusrite.com/en/support/downloads?brand=Focusrite&product_by_type=551&download_type=all)

Scripts:
* [Win10-Initial-Setup-Script](https://github.com/Disassembler0/Win10-Initial-Setup-Script)
* [Windows 10 Debloater](https://github.com/Sycnex/Windows10Debloater)

Essentials:
* [7-Zip](https://www.7-zip.org/)
* [Notepad++](https://notepad-plus-plus.org/downloads/)
* [VLC](https://www.videolan.org/vlc/)
* [HiDrive](https://my.hidrive.com/#login)
* [Bvckup2](https://bvckup2.com/)
* [Adobe Reader](https://get.adobe.com/de/reader/)
* [IrfanView](https://www.irfanview.com/64bit.htm)
* [f.lux](https://justgetflux.com/)
* [Little Big Mouse](https://github.com/mgth/LittleBigMouse)
* [MediaInfo](https://mediaarea.net/de/MediaInfo)
* [Media Info Lite](http://www.codecguide.com/download_other.htm)
* [Python](https://www.python.org/downloads/)
* [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
* [WinSCP](https://winscp.net/eng/download.php)
* [Tortoise SVN](https://tortoisesvn.net/downloads.de.html)
* [Steam](https://store.steampowered.com/about/)
* [Spotify](https://www.spotify.com/de/download/windows/)
* [Scanner](http://www.steffengerlach.de/freeware/)

Quicklaunch Bar: `%USERPROFILE%\AppData\Roaming\Microsoft\Internet Explorer\Quick Launch`

Kontext Menü anpassen:
1. Key `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Classes\IrfanView.jpg\shell\[Name]` anlegen.
2. Darin String `icon` mit Wert `"C:\\Program Files\\....exe"` anlegen.
2. Darunter Key `command` anlegen mit String `(Standard)` mit Wert `"C:\\Program Files\\....exe" "%1"`

[Taskbar item width](https://github.com/Mechatronikus/Tipps-und-Tricks/blob/master/taskbar-item-width.reg)

[Realtek Audio Treiber](https://www.techpowerup.com/forums/threads/realtek-audio-console-cant-connect-to-rpc-service.254937/post-4258516):
1. Mit [DDU](https://www.wagnardsoft.com/) alten Treiber deinstallieren.
2. [Generic-UAD-Driver](https://github.com/pal1000/Realtek-UAD-generic/releases) installieren.
3. Sicherstellen, dass RPC Dienst aktiviert ist.
4. Sicherstellen, dass Audio-Treiber-Dienst im Autostart aktiviert ist.
5. Realtek Audio Console sollte jetzt funktionieren.

[FrSky Taranis in Win 10](https://www.youtube.com/watch?v=SDnRSL3rDwM)
Geräte-Manager -> libusb devices -> better usb hs (oder so ähnlich) -> Eigenschaften -> Vorheriger Treiber