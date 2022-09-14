## Steps
### Essential
- install drivers
  - restart
- disable privacy checkboxes
- disable telemetry
``` powershell
Set-Service dmwappushservice -StartupType Disabled
Set-Service dmwappushservice -Status Stopped
Set-Service DiagTrack -StartupType Disabled
#Usually errors out, not a big deal since after reboot it will be disabled
Set-Service DiagTrack -Status Stopped -ErrorAction Ignore
```
- disable sticky keys
- set comms attenuation
- set time zone
``` powershell 
Set-TimeZone -Name "Central Standard Time"
```
- [install essential 3rd party apps](https://github.com/aesser11/windows-reimage-script/wiki/Manual-Steps#essential-manual)
- run windows updates
  - restart
- uninstall trash apps (appx package commands)
  - restart & validate

***

### Personal
- disable mouse acceleration
- [install 3rd party apps](https://github.com/aesser11/windows-reimage-script/wiki/Manual-Steps#3rd-party-app-list)
- configure 3rd party apps
  - teamviewer: whitelist my account, disable random password generation, assign to my account, anything else? 
  - disable GeForce Experience game optimization & in-game overlay (install bundled w/ nvidia drivers)
- set default apps
  - default browser (fix edge links >.<)
- modify windows features
  - install windows sandbox & subsystem for linux && uninstall psv2 & smbv1
``` powershell
Enable-WindowsOptionalFeature -Online -FeatureName "Microsoft-Windows-Subsystem-Linux" -NoRestart
Enable-WindowsOptionalFeature -Online -FeatureName "Containers-DisposableClientVM" -All -NoRestart
Disable-WindowsOptionalFeature -Online -FeatureName "MicrosoftWindowsPowerShellV2" -NoRestart
Disable-WindowsOptionalFeature -Online -FeatureName "MicrosoftWindowsPowerShellV2Root" -NoRestart
Disable-WindowsOptionalFeature -Online -FeatureName "SMB1Protocol" -NoRestart
Disable-WindowsOptionalFeature -Online -FeatureName "SMB1Protocol-Client" -NoRestart
Disable-WindowsOptionalFeature -Online -FeatureName "SMB1Protocol-Server" -NoRestart
```
- set power profile (high performance) 
``` powershell 
#9935e61f-1661-40c5-ae2f-8495027d5d5d (amd ryzen high performance)
#8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c (windows high performance)

powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
powercfg -h off
```
- disable local intranet file warnings
- set launch new folder windows to this pc
- show hidden files/folders
- show file extensions
- disable show sync provider notifications
- configure task manager
- disable xbox in-game overlay
- set background, lock screen, and login photo
- map network drives
- pin %username% github and watch to quick access

script only?
 - enableGuestSMBShares

win11 specific?
- move taskbar to left

***

### 3rd party app list
#### Essential Manual
| app | url | notes |
|----------|----------|-------|
| `hwinfo` | https://www.hwinfo.com/download/ | |
| `windirstat` | https://windirstat.net/download.html | |
| `7zip` | https://www.7-zip.org/download.html change file type associations, set context menus to: extract files, add to archive, check hash | steps |

| app | url | notes |
|----------|----------|-------|
| `chrome` | https://dl.google.com/tag/s/dl/chrome/install/googlechromestandaloneenterprise64.msi | |
| `discord` | https://discord.com/api/downloads/distributions/app/installers/latest?channel=stable&platform=win&arch=x86 | |
| `steam` | https://cdn.cloudflare.steamstatic.com/client/installer/SteamSetup.exe | |
| `battle.net` | https://www.blizzard.com/en-us/download/confirmation?platform=windows&locale=en_US&product=bnetdesk | |
| `ea origin` | https://download.dm.origin.com/origin/live/OriginSetup.exe | |
| `minecraft java` | https://launcher.mojang.com/download/MinecraftInstaller.msi | |
| `github-desktop` | https://central.github.com/deployments/desktop/desktop/latest/win32 | |
| `spotify` | https://download.scdn.co/SpotifySetup.exe | |
| `teamviewer` | https://download.teamviewer.com/download/TeamViewer_Setup_x64.exe whitelist my account, disable random password generation, assign to my account, anything else? | steps |
| manual download | manual download | manual download | 
| `vlc` | https://www.videolan.org/vlc/download-windows.html | |
| `goggalaxy` | https://www.gog.com/galaxy | |
| `sublimetext` | https://www.sublimetext.com/download | |
| `notepad++` | https://notepad-plus-plus.org/downloads/ | |
| `pia client` | https://www.privateinternetaccess.com/download/windows-vpn#download-windows | |
| `electrum` | https://electrum.org/#download | |
| `rufus` | https://github.com/pbatard/rufus/releases/latest/ | |
| `mkvtoolnix` | https://www.fosshub.com/MKVToolNix.html | |
| `qmk msys` | https://github.com/qmk/qmk_distro_msys/releases/latest | |
| `qmk toolbox` | https://github.com/qmk/qmk_toolbox/releases/latest | |
| `ninite` | https://ninite.com | |
