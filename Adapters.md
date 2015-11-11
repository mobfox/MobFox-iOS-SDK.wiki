Adapters enable you to use the MobFox SDK inside another ad networks SDK you are using. This way you can display MobFox ads in addition to ads from the host SDK.

# AdMob

1. Install the [MobFox iOS SDK](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib#prerequisites) in your project.
1. Add the files in [/Adapters/AdMob](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/Adapters/AdMob) to your project.
1. See the docs in AdMob for implementing [custom events](https://developers.google.com/admob/android/custom-events).
1. For banner ads use the Class Name ```GADMAdapterMobFox```.
1. For interstitial ads use the Class Name ```GADInterstitialAdapterMobFox```. 

# MoPub

1. Install the [MobFox iOS SDK](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib#prerequisites) in your project.
1. Add the files in [/Adapters/MoPub](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/Adapters/MoPub) to your project.
1. See the docs in MoPub for implementing [custom networks](https://dev.twitter.com/mopub/ui-setup/network-setup-custom-native).
1. For banner ads use the CUSTOM EVENT CLASS ```MoPubAdapterMobFox``` and in CUSTOM EVENT CLASS DATA input:
 ```
{"invh":"<your-publication-hash>"}
 ```
1. For interstitial (fullscreen) ads use the CUSTOM EVENT CLASS ```MoPubInterstitialAdapterMobFox``` and in CUSTOM EVENT CLASS DATA input:
 ```
{"invh":"<your-publication-hash>"}
 ```