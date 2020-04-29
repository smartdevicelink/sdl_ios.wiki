When working on a new release, there are a few steps that need to be taken. This should eventually be wrapped up in a script, but for now it's manual. [See this example commit](https://github.com/smartdevicelink/sdl_ios/commit/f038a72665a3dd8efc0eff9e2e4f5db8e5105ede).

1. Run [clang-format](http://clang.llvm.org/docs/ClangFormat.html) using the [style file in the github repository](https://github.com/smartdevicelink/sdl_ios/blob/master/.clang-format). In terminal, run the script like this: `clang-format -i -style=file ./SmartDeviceLink/*`.

1. The project file's version should be bumped to the new version number according to [semantic versioning 2.0.0](http://semver.org). The example project should also be bumped.
![Change the version in the xcode project version field](https://www.evernote.com/l/APrEY9AhYeJLfKNt0qBm4oQRBOKl_NC7K5QB/image.png)

1. Change the version in [SDLProxy.m](https://github.com/smartdevicelink/sdl_ios/blob/b9c3d9f2ba9b3283505eb1ecf14449d667a08e79/SmartDeviceLink-iOS/SmartDeviceLink/SDLProxy.m#L45).

1. Change the version number [in the podspec](https://github.com/smartdevicelink/sdl_ios/blob/f038a72665a3dd8efc0eff9e2e4f5db8e5105ede/SmartDeviceLink-iOS.podspec).

1. [Change the SyncMsgVersion](https://github.com/smartdevicelink/sdl_ios/blob/570d60b3d3a102477cde9d3038c50b2fd8fe23eb/SmartDeviceLink/SDLRegisterAppInterface.m#L52) to match the implemented RPC spec.

1. Change the README to reference the most current version.

1. Add the exhaustive changes to the CHANGELOG file.

1. Ensure that you have Jazzy installed on your system (`sudo gem install jazzy`). Generate Jazzy Documentation using (from the script directory) `bash generate-documentation.sh`. The changes will be committed.

1. Ensure that the RPC_SPEC has released to the `master` branch and update the submodule to point to the new release tag (or to the HEAD of `master`, if no release of the RPC_SPEC is occurring).

1. Commit the release to `develop`, merge it to `master` and tag it there (e.g. `4.3.0`, `4.3.0-alpha.1`, `4.3.0-rc.2`), then merge master back to develop.

---
After committing the new release and tagging it:

1. Create a [new release](https://github.com/smartdevicelink/sdl_ios/releases) for the tag and add the highlights of the changes. For example, if there are breaking changes, any new features, or major changes / bugfixes.

1. Push the new release to the primary cocoapod using command line: `pod trunk push SmartDeviceLink.podspec --allow-warnings`.

1. Push the new release to the secondary cocoapod using command line: `pod trunk push SmartDeviceLink-iOS.podspec --allow-warnings`.

1. Add a binary archive to the release for Carthage using [this guide](https://github.com/Carthage/Carthage#archive-prebuilt-frameworks-into-one-zip-file). Specifically, build a new version using `carthage build --no-skip-current --platform ios`, then run: `carthage archive --project-directory ./`

1. Add the docset to the release found in `docs/docsets/`.