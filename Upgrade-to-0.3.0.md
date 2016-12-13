The library has started to link with [PodRTC](https://cocoapods.org/pods/PodRTC) instead of [libjingle_peerconnection](https://cocoapods.org/pods/libjingle_peerconnection) for WebRTC.
Also the way WebRTC Headers are included changed from importing single ones to `@import WebRTC`, that means if you prefer to not link against `PodRTC` which is a dynamic Framework ensure that you are linking with other dynamic Framework distribution of WebRTC.

There are just a couple of things that you need to change to make it work:

* Add `pod "PodRTC", "56.15101.0.0"` to your Podfile and remove `libjingle_peerconnection` pod.
* To being able to submit to Apple Store you will need to get rid of non `armv7` and `arm64` archs, you can easily do it by adding a `Run script` to your XCode `Build phases` settings. See this post for more information:
[Stripping unwanted architectures from dynamic libraries in XCode](http://ikennd.ac/blog/2015/02/stripping-unwanted-architectures-from-dynamic-libraries-in-xcode/)