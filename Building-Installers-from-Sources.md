# Supported Operating Systems
For the Pep9Suite, we support builds on the following platforms:
* [Windows](#Windows-Development)
* [Mac OS](#Mac-OS-Development)
* [Linux](#Linux-Development)

In addition to building, we also provide methods to [automate deployment](#Deployment) for these operating systems.
# Building
## General Build Instructions
Install an up-to-date version of the open-source licensed [Qt Framework](https://www.qt.io/download).
* We require a version of Qt above 5.11.0. We are not backwards compatible with versions equal to or below 5.10.x
* We require the Qt Web Engine package be installed.
* We utilize the [Qt Installer Framework (version 3.1)](https://doc.qt.io/qtinstallerframework/index.html) to build installers for Pep applications. It is installed via the same installer tool as the Qt framework.

After installing a Qt buildkit, one can open the `Pep9Suite/BUILD-ALL.PRO` in Qt Creator and begin navigating the source code.

With some configuration Qt Creator can be set up to [automate deployment](#Deployment) of successful release builds.

## Windows Development
On Windows, we support building projects with MinGW or MSVC build tools. However, due to limitations in our automated deployment process, we only support deployment with MSVC.
## Mac OS Development
On Mac OS, we place no restrictions on build configurations.
## Linux Development
Versions of Ubuntu newer than 16.04 (and other Debian derivatives) require additional configuration after installing the Qt framework. [The Qt wiki](https://wiki.qt.io/Install_Qt_5_on_Ubuntu) provides detailed instructions for how to configure a build environment. In summary, one must execute the following `sudo apt install build-essential libfontconfig1 mesa-common-dev libglu1-mesa-dev`.

# Deployment
## Deploying on all platforms
## Linux Deployment
Qt does not ship with a default deploy tool for Linux. For this reason, we rely on [linuxdeployqt](https://github.com/probonopd/linuxdeployqt/releases).

Linuxdeployqt carries multiple dependencies. So, we provide a script, [config.sh](https://github.com/StanWarford/pep9suite/blob/master/config.sh), to assist in the build process. This script will build [AppImageTools](https://appimage.github.io/appimagetool/), which is used to convert directories into executable files. It also builds [PatchELF](https://nixos.org/patchelf.html), which helps link dependent libraries into an application image.

To take advantage of this script, one should `cd` to the `Pep9Suite` directory, and execute `bash config.sh`.

Now that all dependencies have been collected, one must open up the `linuxdeployqt` project, which is placed under the same parent as `Pep9Suite`. For each Qt kit that you would like to deploy, build the project. Then, open the build directory in a terminal, and execute `sudo make install`. This will copy `linuxdeployqt` into the associated Qt kit, making it available to Qt Creator.

From here, follow 