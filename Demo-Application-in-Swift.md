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
