Adapters enable you to use the MobFox SDK inside another ad networks SDK you are using. This way you can display MobFox ads in addition to ads from the host SDK.

# AdMob

# GAD Ad Type 

1. Install the [MobFox iOS SDK](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib#prerequisites) in your project.
1. Add the files in [/Adapters/AdMob](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/Adapters/AdMob) to your project.
1. Install the AdMob SDK and also add to your project the ```Mediation Adapters``` directory which is distributed with the AdMob SDK.
1. In your AdMob control panel:
 *  Click the ```Monetize``` tab.
 *  Under ```All Apps``` select your app.
 *  On the relevant ```Ad Unit```, click the ```ad sources``` link.
 *  Click the ```+ New ad network``` button.
 *  Select ```MobFox``` ad network.
 * In the form fill:
 * ```Publisher Site ID``` (your MobFox publication hash)

More AdMob custom event documentation can be found here: (https://developers.google.com/admob/ios/custom-events).

# DFP Ad Type 

Identical to the GAD Ad above.

# MoPub

1. Install the [MobFox iOS SDK](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib#prerequisites) in your project.
1. Add the files in [/Adapters/MoPub](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/Adapters/MoPub) to your project.
1. See the docs in MoPub for implementing [custom networks](http://www.mopub.com/resources/docs/mopub-ui-account-setup/ad-network-set-up/).
1. For banner ads use the CUSTOM EVENT CLASS ```MoPubAdapterMobFox``` and in CUSTOM EVENT CLASS DATA input:
 ```
{"invh":"<your-publication-hash>"}
 ```
1. For interstitial (fullscreen) ads use the CUSTOM EVENT CLASS ```MoPubInterstitialAdapterMobFox``` and in CUSTOM EVENT CLASS DATA input:
 ```
{"invh":"<your-publication-hash>"}
 ```