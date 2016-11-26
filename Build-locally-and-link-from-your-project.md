## Build locally and link from your project

#### Before start

This project link against `libjingle_peerconnection` with [CocoaPods](https://cocoapods.org), if you don't have Pods installed, please follow this guide before start: [Getting started with CocoaPods](https://guides.cocoapods.org/using/getting-started.html).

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