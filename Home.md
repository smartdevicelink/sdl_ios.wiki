# Roadmap

This document will include an up-to-date representation of what major features and architecture changes are happened and are planned for the near and long-term future.

## SDL iOS v4.6 (June 2017)
The goal of this release is a major update to production IAP code and other various bug fixes. Additionally, a new Cocoapods spec will change the Cocoapods name to "SmartDeviceLink" for Swift compatibility reasons. The old spec will be deprecated.

## SDL iOS v5.0 (September 2017)
The goal of this release is to rebuild and restructure aspects of the library that have not been updated since its inception. RPCs, RPC Structs, and Enums are all difficult to update and add to, and unfortunately poorly designed (for example, enums are largely global, RPC properties are largely atomic, no nullability or generics). Several classes will be removed and replaced, for example the `SDLRPCRequestFactory` will be replaced with `init` methods on individual classes. Other higher-level features will be updated in ways that will break backward compatibility.

A goal that has been deferred is to remove non-developer facing APIs that are unfortunately public. This will occur in a 6.0 release later in the year. This API has been deprecated since SDL v4.3.

### Features
* Update RPC objects with proper atomicity, mutability, nullability, generics, typing, etc.
* Move minimum version to iOS 8.0.
* Update Streaming Media Manager to handle HMI states automatically and to provide greater flexibility.
* Make sure SDL works well translated as a Swift API.
* Replace or update the debug API to provide more advanced filtering and logging features.
* Update handlers to provide more direct types, provide additional handlers.

## SDL iOS v5.1 (December 2017)
Additional features will be added on top of the existing manager functionality. One goal is to provide a manager making `PerformInteractionChoiceSet`s easier.

### Features
* PerformInteraction / ChoiceSet Manager
* Updated Language Support - Provide automatic support for switching between supported languages and using localizations.

## SDL iOS 6.0
Hide deprecated classes awaiting removal, specifically, the Proxy, Protocol, and Transport layers.

### Features
* Privatize layers that should not be public.
* Restructure proxy, protocol, and transport layers to be unit testable and provide unit tests.

# Launched
## SDL iOS v4.3 (Launched 2016-11)
The goal of this release is to create a wholly new developer API. This creates a new way of reasoning about and interacting with SDL iOS.

### Features
* Automated lifecycle management
* "Manager" concept of independent managers that provide a specific set of functionality centered around specific RPCs. Build a foundation for future managers.
  * File Manager - automate the listing, upload, and deletion of remote files.
  * Permissions Manager - automate keeping an up to date list of permitted RPCs.
  * Lock Screen Manager - automate locking and unlocking the phone while showing appropriate artwork.

## SDL iOS v4.2 (Launched 2016-08)
The goal of this release is the addition of minor features primarily for navigation.

### Features
* Add support for external transport encryption libraries (#400).
* Add support for custom video encoder settings, improved defaults, and automatic video size based on RAIR display capabilities (#406, #383, #411, #400, #384).
* Add a touch manager as boilerplate for turning touch callbacks during video into gesture recognizers (#423).
* Add limited support for automatic IAP app launching (#431).