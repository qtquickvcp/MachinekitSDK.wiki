This getting started will introduce you to Qt Creator and the Machinekit SDK.

Installing the Machinekit SDK
=============================
The easiest way to install the Machinekit SDK on Debian Wheezy is to use this install script:
[QtQuickVcp Gist](https://gist.github.com/strahlex/e4b9137710e23723ab7a)

For other distros:

- Install the Qt SDK
- Download the Qt-Creator source code [(Qt Creator releases)](https://download.qt-project.org/official_releases/qtcreator/), the version must match the version of Qt Cretor from the Qt SDK
- clone the [MachinekitSDK Git repository](https://github.com/strahlex/MachinekitSDK)
- Build and install the cloned project

Using the Machinetalk Preview VirtualBox Image
==============================================
First you need [VirtualBox](https://www.virtualbox.org/) installed on your computer. If you want to use the VM for Android development (which I would not recommend) you may want to use VirtualBox and the Extension packs version from Oracle else you can use the open-source version of VirtualBox from you distro.

Download the VirtualBox appliance from here: [Machinekit QtQuickVcp and Machinetalk Preview](https://drive.google.com/file/d/0B-P7NDJ6kj3pZEh3bURPUHQ2R0U/edit?usp=sharing)

The downloaded appliance is in the ova file format. Just click on it and it should automatically open in VirtualBox. When importing the appliance is finished please check the if the network adapter of the appliance is configured to "Bridged" mode. This is necessary for mDNS to work correctly.

Using the Machinekit SDK
=======================
Please take a look at "Hello World in QtQuickVcp" tutorial on YouTube. 

[![HelloWorld in QtQuickVcp](http://img.youtube.com/vi/hyY1DoJ3mOA/0.jpg)](http://www.youtube.com/watch?v=hyY1DoJ3mOA)

More detailed video to specific areas will follow.






