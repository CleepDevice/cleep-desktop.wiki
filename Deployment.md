Electron applications have capabilities to build version for all os in different formats.

In cleep-desktop, core of the application is developed in Python 3.X for following reasons:
* it uses the same external bus source code than all devices (raspberry pis) that ensures perfect compatibility during communications
* Python language suits perfectly on all environments
* I started writing this application in pure Python with PyQT but packaging issues force me to find another better compatible way (PyQT5 wasn't fully packagable)

Cons using this solution is the application needs to be packaged twice to be completely stand-alone:
* frontend part in electron must be packaged using electron-builder
* backend in Python must be packaged using the great app PyInstaller

# Deploy application for Linux
TODO

# Deploy application for Windows
TODO

# Deploy application for MacOs
As my old MacBookPro is a old now (2009 running El Capitan), I can't sign cleep-desktop anymore (Sierra is the minimum @2020)
I found a great online CICD tool bitrise.io that allows application build.

## Configuration
* create a free account on bitrise.io
* create new application
* create new workflow adding those steps:
  * "Git Clone Repository"
  * "Node Version Manager"
  * "Script"
  * "Run npm command"
* add secrets
  * GH_TOKEN_CLEEPDESKTOP with your generated github token
  * APPLEID with your apple developer account name
  * APPLEIDPASSWORD with your apple developer account password
  * CSC_LINK that holds a link to a google drive (or dropbox) .p12 apple developer certificate
  * CSC_KEY_PASSWORD with password for your .p12 file