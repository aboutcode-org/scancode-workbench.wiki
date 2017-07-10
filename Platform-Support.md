# AboutCode Manager Platform Support

This is the approach strategy for platform support. The current AboutCode Manager release candidates are displayed as generic "linux", "mac" or "windows", but there are issues logged related to the user desktop OS so there is a need to define the support priorities.

The Priority definitions are:
1. Primary - These are the primary platforms for build/test/release on an ongoing basis.  
1. Secondary - These are platforms where the primary AboutCode Manager release for the corresponding OS Group should be backward-compatible, e.g., Windows 7 build should work on Windows 10. Issues reported and traced to a Secondary platform may not be fixed.
1. Tertiary - These are platforms where we will help users help themselves, but we are likely not to fix Issues that only surface on a Tertiary platform.

| OS Group  | Desktop OS  Version | Arch | Priority | Notes |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Windows  | Windows 7 SP1  | x64  | 1  |   |
| Windows  | Windows 10 SP?  | x64  | 2  | Current primary Windows platform?  |
| Windows  | Windows XP  | na  | Not supported  |   |
| Windows  | Windows Vista  | na  | Not supported  |   |
| Windows  | Windows 8.x  | na  | Not supported  |   |
| MacOS  | 10.9 Mavericks  | x64  | 1  |   |
| MacOS  | 10.10 Yosemite  | x64  | 2  |   |
| MacOS  | 10.11 El Capitan  | x64  | 2  |   |
| MacOS  | 10.12 Sierra  | x64  | 2  |   |
| Linux Deb  | Ubuntu 12.04  | x64  | 1  | From Electron Docs: Whether the prebuilt binary can run on a distribution depends on whether the distribution includes the libraries that Electron is linked to on the building platform, so only Ubuntu 12.04 is guaranteed to work.  |
| Linux Deb  | Ubuntu 14.xx  | x64  | 2  | Verified to be able to run the prebuilt binaries of Electron  |
| Linux Deb  | Ubuntu 16.xx  | x64  | 2  | Verified to be able to run the prebuilt binaries of Electron  |
| Linux  | Fedora 21  | x64  | 2  | Verified to be able to run the prebuilt binaries of Electron  |
| Linux  | Debian 8  | x64  | 2  | Verified to be able to run the prebuilt binaries of Electron  |
| Linux RH  | CentOS 7.xx  | x64  | ?  | x  |
| Linux RH  | RHEL 7.xx  | x64  | ?  | x  |

## Electron Supported Platforms
https://electron.atom.io/docs/tutorial/supported-platforms/

The following platforms are supported by Electron:



[More to come . . . .]