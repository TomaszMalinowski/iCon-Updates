# iCon 2017 Updates

[Download iCon Updater for Windows x64](https://github.com/TomaszMalinowski/iCon-Updates/releases/latest/download/iConUpdaterSetup.exe)

This channel distributes the updater and signed, encrypted iCon 2017 updates. It supports an existing iConstructor OEM 2017 installation or the ABC add-in for Inventor 2017 with ETO. It does not install Autodesk products or support iConstructor 2.

Close the target application. Install the updater and select the installation. Check the DLL, registration and project paths. For the first update, select the activation file supplied separately by the administrator. Never upload activation files here.

Subsequent updates can run from an elevated prompt using `iConUpdater.exe --quiet --target=oem` or `iConUpdater.exe --quiet --target=inventor`. No GitHub account is required. Logs and backups are kept in `%LOCALAPPDATA%\ABC Solutions AB\iCon Updater`.
