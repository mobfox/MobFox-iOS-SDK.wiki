Once custom event is set up for a specific network, MobFox banners and interstitials will get ads from that network in addition to ads from MobFox, increasing your fill rate.

| Ad Network | Banner                                                                        | Interstitial                                                                  | Native                                                                      |
|------------|-------------------------------------------------------------------------------|-------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| MoPub      | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#mopub)      | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#mopub)      | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#mopub)    |
| AdMob      | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#admob)      | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#admob)      | -                                                                           |
| Smaato     | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#smaato)     | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#smaato)     | -                                                                           |
| AdColony   | -                                                                             | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#adcolony)   | -                                                                           |
| Chartboost | -                                                                             | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#Chartboost) | -                                                                           |
| Facebook   | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#facebook)   | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#facebook)   | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#facebook) |
| Supersonic | -                                                                             | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#supersonic) | -                                                                           |
| UnityAds   | -                                                                             | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#unity-ads)  | -                                                                           |
| Vungle     | -                                                                             | [Yes](https://github.com/mobfox/MobFox-iOS-SDK/wiki/Custom-Events#vungle)     | -                                                                           |
| AppLovin| [Yes](https://github.com/mobfox/MobFox-Android-SDK/tree/master/thirdPartyNetworks/AppLovin) |  [Yes](https://github.com/mobfox/MobFox-Android-SDK/tree/master/thirdPartyNetworks/AppLovin) | -|

* [Writing Custom Events](#writing-custom-events)

# Facebook
1. Install the ```FBAudienceNetwork.framework``` from the [Facebook iOS SDK](https://developers.facebook.com/docs/ios).
1. Include the files [/CustomEvents/Facebook](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/CustomEvents/Facebook) in your project.
1. Setup Facebook Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm). 


# MoPub
1. Install the [MoPub iOS SDK](https://github.com/mopub/mopub-ios-sdk).
1. Include the files in [/CustomEvents/MoPub](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/CustomEvents/MoPub) in your project.
1. Setup MoPub Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).

# Unity Ads
1. Install the [Unity Ads iOS SDK](https://github.com/Applifier/unity-ads-sdk).
1. Include the files in [/CustomEvents/UnityAds](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/CustomEvents/UnityAds) in your project.
1. Setup Unity Ads Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).

# AdMob
1. Install [AdMob For iOS](https://developers.google.com/admob/ios/download)
1. Include the files [/CustomEvents/AdMob](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/CustomEvents/AdMob) in your project.
1. Setup Ad Mob Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).
1. Design native ad's UI components using the files NativeAppInstallAdView.xib for app install ad and NativeContentAdView.xib for content ad. the current xib files are defined as full screen views, but you could change view size (native ad should not be in full screen) and UI elements locations and sizes easily as you wish.
1. Within the function MobFoxNativeAdDidLoad:withAdData: only implement the tracker pixel functionality for reporting to MobFox server side on impressions. 

# AdColony
1. Install [AdColony iOS SDK](https://github.com/AdColony/AdColony-iOS-SDK)
1. Include the files in [/CustomEvents/AdColony](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/CustomEvents/AdColony) in your project.
1. Setup AdColony Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).

# Vungle
1. Install [Vungle For iOS](https://github.com/Vungle/iOS-SDK)
1. Include the files in [/CustomEvents/Vungle](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/CustomEvents/Vungle) in your project.
1. Setup Vungle Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).

# Chartboost
1. Install [Chartboost For iOS](https://answers.chartboost.com/hc/en-us/articles/201220095#top)
1. Include the files in [/CustomEvents/Chartboost](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/CustomEvents/Chartboost) in your project.
1. Setup Chartboost Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).

# Smaato
1. Install [Smaato For iOS](https://www.smaato.com/resources/sdks/)
1. Include the files in [/CustomEvents/Smaato](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/CustomEvents/Smaato) in your project.
1. Setup Smaato Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).

# Supersonic
1. Install [Supersonic For iOS](https://developers.supersonic.com/ios/sdk-integration/ios-sdk/)
1. Include the files in [/CustomEvents/Supersonic](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/CustomEvents/Supersonic) in your project.
1. Setup Supersonic Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).

# Startapp
1. Install [Startapp For iOS](https://portal.startapp.com/#/download-sdk)
1. Include the files in [/CustomEvents/Startapp](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/CustomEvents/Startapp) in your project.
1. Setup Startapp Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).

# Millennial
1. Install [Millennial For iOS](http://www.millennialmedia.com/sdk6)
1. Include the files in [/CustomEvents/Millennial](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/CustomEvents/Millennial) in your project.
1. Setup Millennial Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).

# Amazon

1. Install [Amazon For iOS](https://developer.amazon.com/public/apis/earn/mobile-ads/ios)
1. Include the files in [/CustomEvents/Amazon](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/CustomEvents/Amazon) in your project.
1. Setup Amazon Custom Events in your MobFox [control panel](http://help.mobfox.com/Publisher-Platform/47691859/Third-Party-Ad-Networks.htm).

# Writing Custom Events
[Writing Custom Events](Writing-Custom-Events)