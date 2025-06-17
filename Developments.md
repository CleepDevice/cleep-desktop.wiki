This page describes how to develop on cleep-desktop.




# Prepare environment

## Linux Debian

### Install tools
* install tools
```
apt-get install git curl vim
```
* install npm (official instructions [here](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions))
```
curl -sL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### Get sources
Open a command prompt and clone repository
```
git clone https://github.com/CleepDevice/cleep-desktop.git
```

### Install packages
* install npm packages
```
cd cleep-desktop
npm ci
```

## Windows

### Install tools
* install git from https://git-scm.com/download/win
* install Windows Build Tools for Visual Studio 2017 (and Visual Studio C++ redistributable) needed to build python packages from [https://www.visualstudio.com/downloads/](https://www.visualstudio.com/downloads/#build-tools-for-visual-studio-2017) (see dedicated page [here](https://wiki.python.org/moin/WindowsCompilers))
* install npm from https://nodejs.org/en (choose nodejs>=22)

### Get sources
Open a command prompt (win+R then cmd.exe) and clone repository
```
git clone https://github.com/CleepDevice/cleep-desktop.git
```

### Install packages
* install npm packages
```
cd cleep-desktop
npm ci
```

## Mac

### Install tools
* install git using graphical installer https://sourceforge.net/projects/git-osx-installer/
* install npm from https://nodejs.org/en/download/ (choose nodejs>=22)
* install XCode

### Get sources
Open a terminal and clone repository:
```
git clone https://github.com/CleepDevice/cleep-desktop.git
```

### Install packages
* install npm packages
```
cd cleep-desktop
npm ci
```





# Commands
Here are available commands to launch, build and publish cleep-desktop

## Developements commands
* To run application locally. By default application runs on debug mode
```
npm run start
```
When launched in development, thrid parties (cleep-desktop-cleepbus and cleep-desktop-flashtool) are not installed by default. To install latest version, go to "updates" and click on update button.

## Build commands
* This command builds cleep-desktop under dist/ folder for specified target
```
npm run build-[linux|macos|win]
```
After build is completed successfully, you'll find bundled cleep-desktop application on root/dist directory (AppImage for linux, dmg for MacOs and NSIS windows installer)

* This command build and publish cleep-desktop and publish packages on Github repository (you must have rights to do that). Make sure global variable GH_TOKEN_CLEEPDESKTOP is defined before.
```
npm run publish-[linux|macos|win]
```
