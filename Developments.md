This page describes how to develop on CleepDesktop.




# Prepare environment

## Linux Debian

### Install tools
* install tools
```
apt-get install git curl vim
```
* install npm (official instructions [here](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions))
```
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
sudo apt-get install -y nodejs
```
* install python3
```
apt-get install python3 python3-distutils python3-dev
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python3 get-pip.py
```

### Get sources
Open a command prompt (win+R then cmd.exe) and clone repository
```
git clone https://github.com/tangb/cleep-desktop.git
```

### Install packages
Inside CleepDesktop repository:
* install python packages
```
pip3 install -r requirements.txt
```
If during this command you encountered `ImportError: cannot import name IncompleteRead occured` error, please remove pip3 from your system and install it using easy_install, then retry previous command:
```
apt-get remove python3-pip
easy_install3 pip
pip3 install -r requirements.txt
```
(credits to [youngsoul](https://gist.github.com/youngsoul/d99173eff3570036c2bef9636120adf6)) 
* install npm packages
```
npm install
```

## Windows

### Install tools
* install git from https://git-scm.com/download/win
* install python from https://www.python.org/downloads/
* install Windows Build Tools for Visual Studio 2017 (and Visual Studio C++ redistributable) needed to build python packages from [https://www.visualstudio.com/downloads/](https://www.visualstudio.com/downloads/#build-tools-for-visual-studio-2017) (see dedicated page [here](https://wiki.python.org/moin/WindowsCompilers))
* install npm from https://nodejs.org/en (choose current or LTS)

### Get sources
Open a command prompt (win+R then cmd.exe) and clone repository
```
git clone https://github.com/tangb/cleep-desktop.git
```

### Install packages
Inside CleepDesktop repository:
* install python packages
```
pip install -r requirements.txt
```
* install npm packages
```
npm install
```

## Mac

### Install tools
* install git using graphical installer https://sourceforge.net/projects/git-osx-installer/
* install python >=3.5 from https://www.python.org/downloads/mac-osx/
* install npm from https://nodejs.org/en/download/
* install XCode

### Get sources
Open a terminal and clone repository:
```
git clone https://github.com/tangb/cleep-desktop.git
```

### Install packages
Inside CleepDesktop repository:
* install python packages
```
pip install -r requirements.txt
```
* install npm packages
```
npm install
```





# Commands
Here are available commands to launch, build and publish CleepDesktop

## Targets
A target is the name of an environment. List of available targets:
* win32
* win64
* linux32
* linux64
* mac32
* mac64

## Developements commands
* This command starts core (python cleepdesktopcore part) only
```
npm run core-[target]
```

* This command starts UI (electron front part) only. Please keep in mind core must runs at the same time.
```
npm run ui-[target]
```

* This command starts CleepDesktop application locally. Like in production release, ui launchs core but with debug enabled.
```
npm start
```


## Package commands
* This command builds CleepDesktop (python and electron) under dist/ folder for specified target
```
npm run build-[target]
```

* This builds and publishs CleepDesktop (python and electron) under dist/ folder and publish installers on Github repository (you must have rights to do that). Make sure global variable GH_TOKEN_CLEEPDESKTOP is defined before.
```
npm run publish-[target]
```
