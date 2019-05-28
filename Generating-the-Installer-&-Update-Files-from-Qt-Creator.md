# Supported Operating Systems
* [Windows](#Windows)
* [Mac OS](#Mac-OS)
* [Linux](#Linux)
# All platforms
Install an up-to-date version of the open-source licensed [Qt Framework](https://www.qt.io/download).
* We require a version of Qt above 5.11.0. We are not backwards compatible with versions equal to or below 5.10.x
* We require the Qt Web Engine package be installed.
* We utilize the [Qt Installer Framework (version 3.1)](https://doc.qt.io/qtinstallerframework/index.html) to build installers for Pep applications. It is installed via the same installer tool as the Qt framework.
# Windows
# Mac OS
# Linux
Newer versions of Ubuntu (18.04 and higher) require additional configuration after installing. Follow the directions on [the Qt wiki](https://wiki.qt.io/Install_Qt_5_on_Ubuntu) for step-by-step instructions. This sequence of instructions amounts to `sudo apt-get install build-essential libfontconfig1 mesa-common-dev libglu1-mesa-dev`
Qt does not ship with a default deploy tool for Linux. For this reason, we rely on LinuxdeployQt.
To install these deploy tools, download the latest release from [Github](https://github.com/probonopd/linuxdeployqt/releases).