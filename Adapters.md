Adapters enable you to use the MobFox SDK inside another ad networks SDK you are using. This way you can display MobFox ads in addition to ads from the host SDK.

# AdMob

# GAD Ad Type 

1. Install the [MobFox iOS SDK](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib#prerequisites) in your project.
1. Add the files in [/Adapters/AdMob](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/Adapters/AdMob) to your project.
1. In your AdMob control panel:
 *  Click the ```Monetize``` tab.
 *  Under ```All Apps``` select your app.
 *  On the relevant ```Ad Unit```, click the ```ad sources``` link.
 *  Click the ```+ New ad network``` button.
 * ***Do not*** select the MobFox network from the list but rather click the ```+ Custom event``` button.
 * In the form fill:
    * ```Class Name``` -```GADMAdapterMobFox``` or ```GADInterstitialAdapterMobFox``` for interstitial
    * ```Label``` - ```MobFox```
    * ```Parameter``` - your MobFox publication hash

More AdMob custom event documentation can be found here: (https://developers.google.com/admob/android/custom-events).

# DFP Ad Type 

1. Install the [MobFox iOS SDK](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib#prerequisites) in your project.
1. Add the files in [/Adapters/AdMob](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/Adapters/AdMob) to your project.
1. In your AdMob control panel:
 *  Click the ```Monetize``` tab.
 *  Under ```All Apps``` select your app.
 *  On the relevant ```Ad Unit```, click the ```ad sources``` link.
 *  Click the ```+ New ad network``` button.
 * ***Do not*** select the MobFox network from the list but rather click the ```+ Custom event``` button.
 * In the form fill:
    * ```Class Name``` -```DFPMAdapterMobFox``` or ```DFPInterstitialAdapterMobFox``` for interstitial
    * ```Label``` - ```MobFox (DFP Adapter)```
    * ```Parameter``` - your MobFox publication hash

More AdMob custom event documentation can be found here: (https://developers.google.com/admob/ios/custom-events).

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