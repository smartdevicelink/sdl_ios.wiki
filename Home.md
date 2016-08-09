### Welcome to the SmartDeviceLink-iOS Wiki!

## General
See the sidebar to go to the iOS Wiki Pages!

## Spec
* The most recent API spec can currently be [found here](https://github.com/smartdevicelink/sdl_core/blob/master/src/components/interfaces/MOBILE_API.xml).

## Roadmap

This document will include an up-to-date representation of what major features and architecture changes are happened and are planned for the near and long-term future.


### SDL iOS v4.2
The goal of this release is the addition of minor features primarily for navigation.

#### Features
* Add support for external transport encryption libraries (#400).
* Add support for custom video encoder settings, improved defaults, and automatic video size based on RAIR display capabilities (#406, #383, #411, #400, #384).
* Add a touch manager as boilerplate for turning touch callbacks during video into gesture recognizers (#423).
* Add limited support for automatic IAP app launching (#431).

### SDL iOS v4.3
The goal of this release is to create a wholly new developer API. This creates a new way of reasoning about and interacting with SDL iOS.

#### Features
* Automated lifecycle management
* "Manager" concept of independent managers that provide a specific set of functionality centered around specific RPCs. Build a foundation for future managers.
  * File Manager - automate the listing, upload, and deletion of remote files.
  * Permissions Manager - automate keeping an up to date list of permitted RPCs.
  * Lock Screen Manager - automate locking and unlocking the phone while showing appropriate artwork.

### SDL iOS v5.0
The goal of this release is to rebuild and restructure the lower-level components of SDL iOS. Many of the lower-level protocol components are not only poorly designed, but dangerously so. Many are unfortunately public classes, these must be made private. RPCs, RPC Structs, and Enums are all difficult to update and add to, and unfortunately poorly designed (for example, enums are largely global, RPC properties are largely atomic, no nullability or generics). Code generation will be leveraged to make these easier to update in the future and for better compatibility with Swift.
  * Do not destroy all transport and protocol objects on disconnection, and properly handle these states instead.
  * Use code generation for RPCs, Structs, and Enums, and redesign these objects with proper atomicity, mutability, nullability, and generics in mind.
  * Delete unneeded abstraction classes and protocols.
  * Make all non-dev facing APIs private.
  * Rewrite low-level classes to be fully testable.
  * Rewrite logging classes to remove "Siphon", take advantage of queueing best practices, and take advantage of iOS 10's new logging system. Perhaps integrate a 3rd party solution.
  * Move minimum version to iOS 7.0.

### SDL iOS v5.1
New managers will be added on top of the v4.3 manager concept. The largest and most difficult to design will be a "view manager" which will provide a whole new way to reason about building and interacting with UI for SDL iOS. Others could be localization managers, TBT managers, etc.
  * View Manager - Write a manager framework for declaring UI and allow the manager to properly handle building the UI, handling RPCs, etc.
  * Localization framework - Provide developers a manager framework for automating many localization issues in a similar manner to how iOS does natively.