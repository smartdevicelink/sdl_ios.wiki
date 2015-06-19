#### TODO
  - [ ] Add cocoapods distribution instructions
  - [ ] Convert API to SDL specific
  - [ ] Insert photos

## Getting Started on iOS
If you're familiar with iOS development and Xcode please skip to [Enabling Background Capabilities](#enabling-background-capabilities)

### Download Necessary Software

You should have the following software prior to starting this tutorial

  * [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?mt=12)

### Other requires
You may want to build the [sdl_core project](https://github.com/smartdevicelink/sdl_core) to be able to see your application connecting if you don't have an iAP enabled head unit to test.

### Configuring Xcode
To run an application on an iOS device, you'll have to first set up your certificates, devices, and provisioning profiles. This requires a subscription to [Apple's Developer Program](https://developer.apple.com/programs/). If you do not have a subscription to the Developer Program, you can still run apps in the iOS simulator included with Xcode. If you do have a subscription, you can find more information on setting up your account on [Apple's developer site](https://developer.apple.com/app-store/)

### Creating a new project
If you already have a project, you can skip to the next section.

Open Xcode, select File > New Project and choose the Single View Application template. Enter your application's metadata. Click Next, and Create.

[TODO: insert picture]

### Enabling Background Capabilities
iOS 5 introduced the capability for an iOS application to maintain a connection to an external accessory while the application is in the background. This capability must be explicitly enabled for your application.

To enable the feature for your application, select your application's build target, go to Capabilities, enable Background Modes, and select the External accessory communication mode.

![Enable External Accessory Background Mode](http://i.imgur.com/zxn4lsb.png)

### Adding the SDL Framework to your project

[TODO: insert cocoapods distribution instructions]

### SDL protocol strings
Your application must support a set of smartdevicelink protocol strings in order to be connected to smartdevicelink enabled head units. Go to your application's .plist, add a row titled "Supported external accessory protocols" and adding the following strings to the array. Note: This is not required if you're only testing by connected to a wifi enabled head unit, but is required for USB and Bluetooth enabled head units.

```
com.smartdevicelink.prot0
com.smartdevicelink.prot1
com.smartdevicelink.prot2
com.smartdevicelink.prot3
com.smartdevicelink.prot4
com.smartdevicelink.prot5
com.smartdevicelink.prot6
com.smartdevicelink.prot7
com.smartdevicelink.prot8
com.smartdevicelink.prot9
com.smartdevicelink.prot10
com.smartdevicelink.prot11
com.smartdevicelink.prot12
com.smartdevicelink.prot13
com.smartdevicelink.prot14
com.smartdevicelink.prot15
com.smartdevicelink.prot16
com.smartdevicelink.prot17
com.smartdevicelink.prot18
com.smartdevicelink.prot19
com.smartdevicelink.prot20
com.smartdevicelink.prot21
com.smartdevicelink.prot22
com.smartdevicelink.prot23
com.smartdevicelink.prot24
com.smartdevicelink.prot25
com.smartdevicelink.prot26
com.smartdevicelink.prot27
com.smartdevicelink.prot28
com.smartdevicelink.prot29
```

#### Bonus: support Ford's AppLink system
You can support an AppLink enabled head by adding the protocol string `com.ford.sync.prot0`

[todo: insert picture]

### SDL Sample Code

#### SDLProxyListener

#### Creating the SDLProxy

#### Implement -[SDLProxyListenter:onProxyOpened] and other delegate methods

#### -[SDLProxyListener:onOnHMIStatus]

#### WiFi vs. iAP

When your app receives `onOnHMIStatus` it has changed HMI states on the head unit. For example, your application can be put into `HMI_FULL` meaning that it has full access to the vehicle screen.

#### -[SDLProxyListener:tearDownProxy]

#### Setting up the proxy

### Building your application
