# Supported Operating Systems
For the Pep9Suite, we support builds on the following platforms:
* [Windows](#Windows-Development), using Microsoft Visual Studio 2015+.
* [Mac OS](#Mac-OS-Development), using GCC or Clang.
* [Linux](#Linux-Development), using Ubuntu 16.04+ or other distributions shipping [glibc 2.23](https://www.gnu.org/software/libc/).

In addition to building, we also provide methods to [automate deployment](#Deployment) for these platforms.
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
In order to integrate best with Qt Creator, our deployment may be triggered by passing additional command line parameters to qmake. 
1. First, we must open the projects tab. ![](https://github.com/StanWarford/pep9suite/blob/master/docs/installer-help/projects-tab.png)

2. From the projects tab, we want to create a new build configuration based on Release.![](https://github.com/StanWarford/pep9suite/blob/master/docs/installer-help/add-config.png)

3. A dialog will pop up and request a name for the new build configuration. A good name for this would be `Installer`. ![](https://github.com/StanWarford/pep9suite/blob/master/docs/installer-help/name-config.png)
4. After creating this build configuration, Qt Creator will switch to it. ![](https://github.com/StanWarford/pep9suite/blob/master/docs/installer-help/show-config.png)

5. In the new build configuration, we want to expand the details of the QMake build step. ![](https://github.com/StanWarford/pep9suite/blob/master/docs/installer-help/open-details.png)

6. From here, we may add various deploy options via the `DEPLOY_OPT` parameter. We currently support several [kinds of deployments](#Deployment-Options), which are described in detail below. For most instances, `DEPLOY_OPT+=qtifw_installer` will suffice. Ensure that there are no spaces on either side of the `+=`. ![](https://github.com/StanWarford/pep9suite/blob/master/docs/installer-help/modified-config.png)

7. Now you may switch back to the "Edit" or "Debug" tabs and resume normal programming. If you want to change which build configuration is active, you may click on the laptop/computer in the bottom left of Qt Creator, and you will be able to switch the active application and active build kit. ![](https://github.com/StanWarford/pep9suite/blob/master/docs/installer-help/change-kit.png)

Please note that that these steps must be repeated for every version of Qt you intend to deploy with.

**NOTE** If you intend to re-create an installer, the `clean` feature is not currently supported, please delete the entire build directory and build again.

## Deployment Options
`DEPLOY_OPT` can be assigned several values
* `qtifw_installer`: Works Windows and Mac OS. This will generate an installer like the one used to install Qt. It installs the application, and will install a maintenance tool to uninstall the application. This is well suited for **Windows**.
* `dmg_installer`: Only works on Mac OS. This will bundle an an app's dependencies internally, and package the app in a compressed DMG. This follows the standard Mac OS methodology for installing applications.
* `appimg_installer`: Only works on Linux. This will bundle an an app's dependencies internally, and package the app as an AppImage. This is currently the only way we have for shipping working applications in Linux.

## Windows Deployment
As part of the deployment & installation process on Windows, we include & install a current MSVC C++ redistributable. This feature is provided on a per-package basis, meaning [Pep9](https://github.com/StanWarford/pep9suite/blob/master/installer/packages/pep9/install.js), [Pep9CPU](https://github.com/StanWarford/pep9suite/blob/master/installer/packages/pep9cpu/install.js), [Pep9Micro](https://github.com/StanWarford/pep9suite/blob/master/installer/packages/pep9micro/install.js), and [Pep9Term](https://github.com/StanWarford/pep9suite/blob/master/installer/packages/pep9term/install.js) each install their own redistributable. If the installer finds a newer or current MSVC version, it will not install the C++ redistributable.

Occasionally, the name of the redistributable executable changes (notably when changing between version of Microsoft Visual Studio). When this occurs, each of the files linked above must be updated.

## Mac Deployment
While building and deploying a DMG installer, Qt Creator might create multiple warnings similar to `checkpoint search: largest xid 6, best xid 6 @ 3`. The error may be safely ignored, and will not occur when attempting to build a QT IFW installer.

Additionally, code signing may be automated on Macs by adding an additional `SIGN_KEY` parameter to QMake. The value of SIGN_KEY should be the name of the certificate you would like to sign your application with. For example, given a certificate named Mac Developer, the parameter passed to QMake would be `SIGN_KEY += "Mac Developer"`
![](https://github.com/StanWarford/pep9suite/blob/master/docs/installer-help/mac-keychain-image.png)

At this time, notarization is not automated. This step must be performed manually from command line on the DMG files created by the build process.

See [Apple's website](https://developer.apple.com/documentation/xcode/notarizing_macos_software_before_distribution/customizing_the_notarization_workflow) for more details.

## Linux Deployment
Qt does not ship with a default deploy tool for Linux. For this reason, we rely on [linuxdeployqt](https://github.com/probonopd/linuxdeployqt/releases).

Linuxdeployqt carries multiple dependencies. So, we provide a script, [config.sh](https://github.com/StanWarford/pep9suite/blob/master/config.sh), to assist in the build process. This script will build [AppImageTools](https://appimage.github.io/appimagetool/), which is used to convert directories into executable files. It also builds [PatchELF](https://nixos.org/patchelf.html), which helps link dependent libraries into an application image.

To take advantage of this script, one should `cd` to the `Pep9Suite` directory, and execute `bash config.sh`.

Now that all dependencies have been collected, one must open up the `linuxdeployqt` project, which is placed under the same parent as `Pep9Suite`. For each Qt kit that you would like to deploy, build the project. Then, open the build directory in a terminal, and execute `sudo make install`. This will copy `linuxdeployqt` into the associated Qt kit, making it available to Qt Creator.

Alternatively, you may use the `linux_fhs` flag to create the correct directory structure without running the deployment tool.
This will allow you to perform greater control over the deployment process.

From here, deployment [follows as normal on other platforms](#Deploying-on-all-platforms).