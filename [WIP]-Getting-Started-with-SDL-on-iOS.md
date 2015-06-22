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

#### Creating the SDLProxy
When creating a proxy, you will likely want a class to manage the Proxy and related functions for you. The example project located in this repository has a class called "ProxyManager" to serve this function. One important, somewhat odd note, is that when the proxy is created, it will immediately start. This means that you should only build the Proxy object when you are ready to search for connections. For production apps using iAP, this is early, since it ought to be ready for an iAP connection the entire time your app is available. However, when debugging using Wi-Fi, you may want to tie this to a button press, since the search can timeout.

Another odd note is that if a connection disconnects for any reason, you will receive an `onProxyClosed` callback through the `SDLListener` delegate (see below), and you will have to completely discard and rebuild the proxy object.

The example app's `startProxyWithTransportType` handles starting up the proxy when necessary. The proxy object should be stored as a property of it's parent class.

```objc
switch (transportType) {
    case ProxyTransportTypeTCP: {
        self.proxy = [SDLProxyFactory buildSDLProxyWithListener:self tcpIPAddress:@"192.168.1.1" tcpPort:@"1234"];
    } break;
    case ProxyTransportTypeIAP: {
        self.proxy = [SDLProxyFactory buildSDLProxyWithListener:self];
    } break;
    default: NSAssert(NO, @"Unknown transport setup: %@", @(transportType));
}
```

#### SDLProxyListener

Note in the following lines, that there is a call to pass a `listener` into the build method.

```objc
self.proxy = [SDLProxyFactory buildSDLProxyWithListener:self tcpIPAddress:[Preferences sharedPreferences].ipAddress tcpPort:[Preferences sharedPreferences].port]
self.proxy = [SDLProxyFactory buildSDLProxyWithListener:self];
```

This is an object that conforms to the `SDLProxyListener` protocol. This could be the object holding the reference to the proxy, as it is here.

#### Implement -[SDLProxyListenter:onProxyOpened] and other delegate methods
The `SDLProxyListener` protocol has four required methods:

```objc
-(void) onOnDriverDistraction:(SDLOnDriverDistraction*) notification;
-(void) onOnHMIStatus:(SDLOnHMIStatus*) notification;
-(void) onProxyClosed;
-(void) onProxyOpened;
```

`onProxyOpened` is called when a connection is established between the head unit and your application. This is the place to set whatever state you need to, to know that your application is connected. It is also where you must send a register request with your app's information to the vehicle. The example app uses the following basic code:

```objc
self.state = ProxyStateConnected;
    
SDLRegisterAppInterface *registerRequest = [SDLRPCRequestFactory buildRegisterAppInterfaceWithAppName:SDLAppName languageDesired:[SDLLanguage EN_US] appID:SDLAppId];
[self.proxy sendRPC:registerRequest];
```

When the proxy is closed, you will receive a call to `onProxyClosed`. This is where you will reset the state of the proxy, because remember, when a connection is closed, it is assumed that you will destroy the current proxy. The example app runs a method called `resetProxyWithTransportType:` that runs the following:

```objc
[self stopProxy];
[self startProxyWithTransportType:transportType];
```

`stopProxy` does the following:

```objc
self.state = ProxyStateStopped;

if (self.proxy != nil) {
    [self.proxy dispose];
    self.proxy = nil;
}
```

#### -[SDLProxyListener:onOnHMIStatus]
When your app receives `onOnHMIStatus` it has changed HMI states on the head unit. For example, your application can be put into `HMI_FULL` meaning that it has full access to the vehicle screen. For more info on HMI Levels, [see the Cocoadoc documentation on the enum](http://cocoadocs.org/docsets/SmartDeviceLink-iOS/4.0.0-alpha.2/Classes/SDLHMILevel.html)

You will want to track your first HMI FULL, for instance with a boolean value. The example application has extremely basic tracking of this type in the `onOnHMIStatus` callback.

```objc
if ((notification.hmiLevel == [SDLHMILevel FULL]) && self.isFirstHMIFull) {
    [self showInitialData];
    self.isFirstHMIFull = NO;
}
```

#### WiFi vs. iAP

As described in the section "Creating the SDLProxy", you need will have separate setup for either WiFi (debugging) and iAP (production) code.

```objc
switch (transportType) {
    case ProxyTransportTypeTCP: {
        self.proxy = [SDLProxyFactory buildSDLProxyWithListener:self tcpIPAddress:@"192.168.1.1" tcpPort:@"1234"];
    } break;
    case ProxyTransportTypeIAP: {
        self.proxy = [SDLProxyFactory buildSDLProxyWithListener:self];
    } break;
    default: NSAssert(NO, @"Unknown transport setup: %@", @(transportType));
}
```

When creating for WiFi, you will want to know the IP address and port of the Core system you are testing with. With IAP connections, you will use the "build" method without setting an IP and Port, and IAP will automatically be activated.

### Building your application