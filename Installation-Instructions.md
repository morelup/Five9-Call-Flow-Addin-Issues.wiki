# File Location
The latest version of the application should be pinned in the #ps-five9callflows slack channel

# Instructions
## New Install
1. Make sure Visio is closed.
2. Run Five9CallFlow_Installer.msi

## Updates
1. Make sure Visio is closed
2. From the start menu go to "Control Panel"
3. Programs and Features
4. Uninstall Five9CallFlow and Five9CallFlow_InstallationProgram
5. Run Five9CallFlow_Installer.msi

## Application doesn't install
If when you run the application, the application does not install and the .msi file disappears.  That means Symantec is quarantining your installer (this application is not digitally signed).  I've seen 1 version affect a person and another not.  The steps to resolve this are
1) go to the Symantec Task View button in the lower right hand corner and "open symantec endpoint console"
2) navigate to "Change Settings" tab
3) Exceptions -> Change Settings
4) unpack the installation .zip file to a location
5) Add an Application Exception

If this is greyed out:
6) Run the .msi file
7) In symantec go to view quarntine and "Restore" the msi file
8) run the .msi file again.