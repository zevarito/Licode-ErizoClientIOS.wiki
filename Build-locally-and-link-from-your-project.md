#### Before start

This project link against `WebRTC` with [CocoaPods](https://cocoapods.org), if you don't have Pods installed, please follow this guide before start: [Getting started with CocoaPods](https://guides.cocoapods.org/using/getting-started.html).

#### Clone this repo
```bash
git clone git@github.com:zevarito/ErizoClientIOS.git
```

#### Install pods
```bash
pod install
```

#### Open XCode Workspace
```bash
open ErizoClientIOS.xcworkspace/
```

#### Build the project in XCode and link result library into your project

Drag the compiled library here:

```
XCode > Project Properties > Build Phases > Link Binary With Libraries
```

#### Add search path into your project

If you are working on a workspace with ErizoClient inside, you might use something
like this:

```
${SRCROOT}/../Vendor
${SRCROOT}/../ErizoClient
${SRCROOT}/../ErizoClient/rtc
```

If not, just point to the directory where ErizoClient is.

## Troubleshoot

* ErizoClient not compiling.
Select `ErizoClient` target and press Run, if it fails, go to Settings -> Build Phases -> Link Binary With Libraries and ensure there are not items there, just leave the list empty.
Press compile again and it should succeed.

* ECIExampleLicode not compiling.
Select `ECIExampleLicode` target and press Run, if it fails, go to Settings -> Build Phases -> Link Binary With Libraries and ensure there is only `libErizoClient.a` and `libcucore.dylib` listed there.
Press compile again and it should succeed.