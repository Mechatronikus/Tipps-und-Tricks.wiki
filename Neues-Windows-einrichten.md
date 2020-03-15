Treiber:
* [Mainboard Asus Z97 Pro-Gamer](https://www.asus.com/de/Motherboards/Z97PRO_GAMER/HelpDesk_Download/)
* [Grafikkarte Zotac GTX1080](https://www.nvidia.de/Download/index.aspx?lang=de)

Essentials:
* [7-Zip](https://www.7-zip.org/)
* [Notepad++](https://notepad-plus-plus.org/downloads/)

Kontext Menü anpassen:
1. Key `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Classes\IrfanView.jpg\shell\Mit Photoshop öffnen` anlegen.
2. Darin String `icon` mit Wert `"C:\\Program Files\\Adobe\\Adobe Photoshop CC 2019\\Photoshop.exe"` anlegen.
2. Darunter Key `command` anlegen mit String `(Standard)` mit Wert `"C:\\Program Files\\Adobe\\Adobe Photoshop CC 2019\\Photoshop.exe" "%1"`