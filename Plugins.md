# Unity Plugin

This feature lets you develop with unity and use MobFox's SDK.

Run Unity Demo project : https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/Plugins/UnityDemo

Instructions:

1. In your **Unity** project, create a folder ```Assets/Plugin/iOS```.
 Copy to that directory the files ```MobFoxUnityPlugin.h``` and ```MobFoxUnityPlugin.mm``` from  ```MobFox-iOS-SDK-Core-Lib/Plugins/Unity/```, ```MobFoxSDKCore.bundle``` and ```MobFoxSDKCore.framework``` from ```MobFox-iOS-SDK-Core-Lib```:

 * ```MobFoxSDKCore.bundle```
 * ```MobFoxSDKCore.framework```
 * ```MobFoxUnityPlugin.h```
 * ```MobFoxUnityPlugin.mm```
 
2. In your **Unity** project, create a folder ```Assets/Scripts```.
Copy the following file from **Scripts** directory into that directory:

 **MobFox.cs**
 
 ![Image of MobFox.cs](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/blob/master/MobFox.cs.png)

3. In your **Unity** project, create a game object called ```MobFoxObject```. Attach the **MobFox** script to it.

 ![Image of Unityproject](https://github.com/mobfox/MobFox-Android-SDK-Core-Lib/blob/master/Unity%20project.png)
 
 
 
4. Fill the **‘Mob Fox Banner Inventory Hash’** field with your MobFox hash id for banners.

5. Fill the **‘Mob Fox Interstitial Inventory Hash’** field with your MobFox hash id for interstitials.

6. Fill the **‘Mob Fox Game Object Name’** field with the name of the game object if you use one other than ‘MobFoxObject’.

7. Now you can use ```MobFox.ShowMobFoxBanner``` to display a banner ad, and/or ```MobFox.ShowMobFoxInterstitial``` to display an interstitial ad.

Inside the MobFox script you can find the callback functions you can use to handle events related to the banner ads (bannerReady, bannerError, bannerClosed, bannerClicked, bannerFinished) or interstitial ads (interstitialReady, interstitialError, interstitialClosed, interstitialClicked, interstitialFinished).

You can also change the location and dimensions of banner ads by altering the parameters passed in ```ShowMobFoxBanner_iPhone``` 
(0, 0, 320, 50) are the default.

# Cordova Plugin

## Run Cordova Demo Project
1. Install Cordova: Follow instructions here: https://cordova.apache.org/docs/en/latest/guide/cli/index.html
2. Copy directory https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/Plugins/CordovaDemo
4. Go into the CordovaDemo dir in terminal.
5. Execute ```cordova plugin remove com.mobfox.cordova``` to remove previous plugin files.
6. Execute ```cordova plugin add ../Cordova/``` to install the MobFox plugin files.
7. Execute ```cordova run android``` or ```cordova run ios``` to compile and launch the app.
8. To run on an actual device run ```cordova run android --device``` or ```cordova run ios --device```


### Demo Project Implementation Notes

#### index.html
– There are two buttons to open a banner and an interstitial:
```html
<div class="content" align="center"> <div class="card">
<button class="btn btn-block btn-primary" id="show-banner">Show Banner</button>
<button class="btn btn-block btn-positive" id="show-interstitial">Show Interstitial</button> </div>
</div>
```
– There is a line adding the MobFoxPlugin.js:
```html
<script type="text/javascript" src="MobFoxPlugin.js"></script>
```
– There is a line adding the events.js:
```html
<script type="text/javascript" src="js/events.js"></script>
```
#### events.js
* When page is launched, addMobFoxCallbacks() is called to register the
MobFoxPlugin event callbacks:
* When “Show banner” is clicked the script calls:
```MobFoxPlugin.showBanner(<hash-id>, <x>, <y>, <width>, <height>);```
* When “Show interstitial” is clicked the script calls: ```MobFoxPlugin.createInterstitial(<hash-id>);```
* Please note – in the onInterstitialLoaded() callback, you need to call ```MobFoxPlugin.showInterstitial();```