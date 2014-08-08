This getting started will introduce you to Qt Creator and the Machinekit SDK.

# Installing the Machinekit SDK
The easiest way to install the Machinekit SDK on Debian Wheezy is to use this install script:
[QtQuickVcp Gist](https://gist.github.com/strahlex/e4b9137710e23723ab7a)

For other distros follow these instructions:

- Install the Qt SDK
- Install QtQuickVcp

Download the Qt Creator sources. Replace the **version** with the Qt Creator version you have installed **e.g. v3.1.0**

    cd ~/bin
    git clone https://git.gitorious.org/qt-creator/qt-creator.git
    cd qt-creator
    git checkout <version>
    
Clone the [MachinekitSDK Git repository](https://github.com/strahlex/MachinekitSDK)

    git clone https://github.com/strahlex/MachinekitSDK.git

Next you have to modify the two paths concerning Qt Creator in the file *paths.pri* inside the QtQuickVcp directory:

    QTCREATOR_SOURCE_DIR=<path to Qt Creator source>
    QTCREATOR_INSTALL_DIR=<path to Qt SDK>/Tools/QtCreator/


Build and install the project: 

Open the `MachinekitSDK.pro` file in Qt Creator, select the Desktop version of Qt you have installed. Then go the Projects register and add a custom make command `install`. Now you are ready to build the project in Release mode.

After you have built the MachinekitSDK you need to do the following steps (after a restart of QtCreator) in order to enable all the features:

- Enable the Qbs QtCreator plugin
- Enable the BBIOConfig QtCreator plugin
- Add a remote Linux Target

Watch this video for a tutorial:

[![MachinekitSDK after installing](http://img.youtube.com/vi/L-nyk7UUEUU/0.jpg)](http://www.youtube.com/watch?v=L-nyk7UUEUU)

# Using the Machinetalk Preview VirtualBox Image
First you need [VirtualBox](https://www.virtualbox.org/) installed on your computer. If you want to use the VM for Android development (which I would not recommend) you may want to use VirtualBox and the Extension packs version from Oracle else you can use the open-source version of VirtualBox from you distro.

Download the VirtualBox appliance from here: [Machinekit QtQuickVcp and Machinetalk Preview](https://drive.google.com/folderview?id=0B-P7NDJ6kj3pYzUwMmJ1dVMwME0)

**Username: machinekit**

**Password: machinekit**

The downloaded appliance is in the ova file format. Just click on it and it should automatically open in VirtualBox. When importing the appliance is finished please check the if the network adapter of the appliance is configured to "Bridged" mode. This is necessary for mDNS to work correctly.

# Using the Machinekit SDK
Please take a look at "Hello World in QtQuickVcp" tutorial on YouTube. 

[![HelloWorld in QtQuickVcp](http://img.youtube.com/vi/hyY1DoJ3mOA/0.jpg)](http://www.youtube.com/watch?v=hyY1DoJ3mOA)

More detailed videos for specific areas will follow.






