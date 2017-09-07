# Bugs

| Description | Priority | Solution | 
| --- | --- | --- |
| Searching for HstWB in Windows 10 using Windows Key and typing doesn't show HstWB Installer Setup, which results in an error, if running eg. HstWB Installer Run after first time install. | High | Running HstWB Installer Setup creates default setting files and other menu entries like HstWB Installer Run will return an error, if started without setting files exist. Menu entries should be changed to always start HstWB Installer Setup, if setting files doesn't exist. |
| Cloanto Amiga Kickstart roms doesn't work using blizkick part of HstWB Package | Low | Not exactly a HstWB Installer issue as blizkick doesn't support encrypted Kickstart roms. It could be solved adding a decrypt rom functionality to HstWB Installer, but legal issues might prevent this from being implemented. |

# Feature requests

| Description | Priority | Solution | 
| --- | --- | --- |
| Add support for adding directories for installation of extra content, eg. add directory containing EAB WHDLoad Games. | High | Adding directories with extra content for installation during install or self install mode could be seen as a package by HstWB Installer. An "hstwb_assigns.ini" file in root of the added directory would be the minimum requirement since this is needed to tell HstWB Installer where to install the extra content. |
| Add check for both WinUAE x86 and x64 versions | Low | WinUAE x86 is detected and used by default and will be updated to detect both x86 and x64 versions. Configure WinUAE allows changing WinUAE path to select a different WinUAE path like WinUAE x64. | 

