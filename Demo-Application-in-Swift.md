# Usage

## Banner Ad

In order to insure the best ad is ready when you wish to display it, please init the MobFox ad as soon as possible in your code:
```Swift

//define the position and dimensions of your ad
let adRect = CGRect(origin: CGPoint(x: 0, y: 200), size: CGSize(width:320, height: 50))

//init your ad
var mobfoxAd = MobFoxAd("your-publication-hash", withFrame: adRect)

//add it to your view
self.view.addSubview(mobfoxAd)

```

### Setting Additional Parameters
Setting additional parameters on the ad object that can help you get better targeted ads or help you with reporting:
```Swift
public var longitude: String!
public var latitude: String!
public var demo_gender: String! //"m/f"
public var demo_age: String!
public var s_subid: String!
public var sub_name: String!
public var sub_domain: String!
public var sub_storeurl: String!
public var v_dur_min: String!
public var v_dur_max: String!
public var r_floor: String!  
public var no_markup: Bool


//set this (in seconds) to make the ad refresh
@NSCopying public var refresh: NSNumber!
```
More information can be found here: http://dev.mobfox.com/index.php?title=Ad_Request_API#Request_Parameters 

#### Ad Delegate
In order to be notified when certain ad events occur you can register a delegate:

```Swift
//The delegate should implement the following protocol:
public protocol MobFoxAdDelegate : NSObjectProtocol {

    //called when ad is displayed
    optional public func MobFoxAdDidLoad(banner: MobFoxAd!)
    //called when an ad cannot be displayed
    optional public func MobFoxAdDidFailToReceiveAdWithError(error: NSError!)
    
    //called when ad is closed/skipped
    optional public func MobFoxAdClosed()
 
    //called when ad is clicked   
    optional public func MobFoxAdClicked()

    //called when if the ad is a video ad and it has finished playing
    optional public func MobFoxAdFinished()
 
    //called if the ad request returned custom events
    optional public func MobFoxDelegateCustomEvents(events: [AnyObject]!)

}
```
Set the delegate:

```Swift
mobfoxAd.delegate = delegate
```

#### Show Ad
Later when you wish to display the ad:
```Swift
//call to display ad
self.mobfoxAd.loadAd()
```
---

## Interstitial Ad

In order to insure the best ad is ready when you wish to display it, please init the MobFox interstitial ad as soon as possible in your code:
```Swift

//init the interstitial ad giving it your main/root controller
var mobfoxInterAd = MobFoxInterstitialAd("your-publication-hash", withRootViewController:self)
```    
### Setting Additional Parameters
Setting additional parameters on the internal ad object that can help you get better targeted ads or help you with reporting:
For example:
```Swift
mobfoxInterAd.ad.demo_gender = "f"
```
The available variables are:
```Swift
public var longitude: String!
public var latitude: String!
public var demo_gender: String! //"m/f"
public var demo_age: String!
public var s_subid: String!
public var sub_name: String!
public var sub_domain: String!
public var sub_storeurl: String!
public var v_dur_min: String!
public var v_dur_max: String!
public var r_floor: String!

//set this (in seconds) to make the ad refresh
@NSCopying public var refresh: NSNumber!
```
More information can be found here: http://dev.mobfox.com/index.php?title=Ad_Request_API#Request_Parameters 


#### Interstitial Ad Delegate
In order to be notified when certain ad events occur you can register a delegate:

```Swift
//The delegate should implement the following protocol:
public protocol MobFoxInterstitialAdDelegate : NSObjectProtocol {
    
    //called when ad is displayed
    optional public func MobFoxInterstitialAdDidLoad(interstitial: MobFoxInterstitialAd!)

    //called when an ad cannot be displayed
    optional public func MobFoxInterstitialAdDidFailToReceiveAdWithError(error: NSError!)
    
    //called when ad is closed/skipped
    optional public func MobFoxInterstitialAdClosed()
    
    //called when ad is clicked
    optional public func MobFoxInterstitialAdClicked()

    //called when if the ad is a video ad and it has finished playing
    optional public func MobFoxInterstitialAdFinished()

}
```

Set the delegate and preload the ad:

```Swift
mobfoxInterAd.delegate = delegate
mobfoxInterAd.loadAd()
```
Setting additional parametes on the ad object that can help you get better targeted ads or help you with reporting:
```Swift
public var longitude: String!
public var latitude: String!
public var demo_gender: String! //"m/f"
public var demo_age: String!
public var s_subid: String!
public var sub_name: String!
public var sub_domain: String!
public var sub_storeurl: String!
public var v_dur_min: String!
public var v_dur_max: String!
public var r_floor: String!
```
More information can be found here: http://dev.mobfox.com/index.php?title=Ad_Request_API#Request_Parameters 

#### Show Interstitial Ad
Later when you wish to display the ad:
```Swift

//best to show after delegate informs an ad was loaded
func MobFoxInterstitialAdDidLoad(interstitial: MobFoxInterstitialAd!) {
    if(self.mobfoxInterAd.ready){
            self.mobfoxInterAd.show()
    }
}

```
---

## Native Ad

This is a special type of ad as it returns a JSON object containing the ad data and it's the publisher's responsibility to display the ad assets, call the impression pixels and the click URL if clicked.

```Swift

var nativeAd = MobFoxNativeAd("your-publication-hash")
```

#### Native Ad Delegate
```Swift
//you must define a delegate to get the JSON response
//The delegate should implement the following protocol:
public protocol MobFoxNativeAdDelegate : NSObjectProtocol {
    
    public func MobFoxNativeAdDidLoad(ad: MobFoxNativeAd!, withAdData adData: MobFoxNativeData!)
    
    public func MobFoxNativeAdDidFailToReceiveAdWithError(error: NSError!)
}

nativeAd.delegate = delegate
```

### Setting Additional Parameters
Setting additional parameters on the ad object that can help you get better targeted ads or help you with reporting:
```Swift
public var longitude: String!
public var latitude: String!
public var demo_gender: String! //"m/f"
public var demo_age: String!
public var s_subid: String!
public var sub_name: String!
public var sub_domain: String!
public var sub_storeurl: String!
public var v_dur_min: String!
public var v_dur_max: String!
public var r_floor: String!
```
More information can be found here: http://dev.mobfox.com/index.php?title=Ad_Request_API_-_Native 

The response ```MobFoxNativeData*``` :
```Swift

public class MobFoxNativeData : NSObject {
    
    public var icon: MobFoxNativeImage!
    public var main: MobFoxNativeImage!
    
    public var assetHeadline: String!
    public var assetDescription: String!
    public var callToActionText: String!
    public var advertiserName: String!
    public var socialContext: String!
    @NSCopying public var rating: NSNumber!
    @NSCopying public var clickURL: NSURL!
    
    public var trackersArray: NSMutableArray!    
    public init!(dictionary: [NSObject : AnyObject]!)
}
```

You must call all ```trackers``` when you decide to render the ad and navigate to the ```click_url``` when the ad is clicked.


Please refer to [MobFox Native API](http://dev.mobfox.com/index.php?title=Ad_Request_API_-_Native) for full documentation.

#### Get Native Ad
```Swift

nativeAd.loadAd()

```

#### Register Interaction
When the native ad loads you must register the ad for interaction:
```Swift
func MobFoxNativeAdDidLoad(ad: MobFoxNativeAd!, withAdData adData: MobFoxNativeData!) {
    ad.registerViewWithInteraction(view, withViewController: viewController) 
}
```

---

## Custom Events

This feature lets you use your accounts on other advertising platforms such as MoPub inside MobFox's SDK.

[Custom Events](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/wiki/Custom-Events)

## Adapters

Adapters are the opposite of Custom Events, they let you use MobFox as a Custom Event in other networks. Currently only AdMob is supported.

[Adapters](https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/wiki/Adapters)

---