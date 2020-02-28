Welcome to the AdMobAdapter-AtmosplayAds-iOS wiki!

# OverView
The following instructions apply to publishers looking to mediate their Admob inventory to the Atmosplay ad platform. This document provides instructions on how to integrate the Atmosplay SDK via Admob. The Atmosplay SDK provides ad formats including Interstitial, Banner and Rewarded Video.

# Get Started
Before integrating the Atmosplay SDK via Admob, please follow the instructions below:

1. For Admob SDK integration instructions, please refer to Admob SDK integration documentation [Admob SDK integrate documentation](https://developers.google.com/admob/ios/quick-start).
2. Please read the [document for publishers](https://github.com/Atmosplay/Help-Center-for-Monetization/blob/master/guides.md). there introduces how to create App ID, AdUnitID in Atmosplay.

## Install the Admob-Atmosplay-iOS Adapter using CocoaPods
- The simplest way to import the SDK into an iOS project is to use [CocoaPods](https://guides.cocoapods.org/using/getting-started). Open your project's Podfile and add this line to your app's target:
    ```ruby
    pod 'GoogleMobileAdsMediationAtmosplayAds'
    ```
- Then from the command line run:
    ```shell
    pod install --repo-update
    ```
- Finally open your app's .xcworkspace file to launch Xcode. Use this file for all development on your app.

If you are using the Unity development environment, add the following code to the `GoogleMobileAdsDependencies.xml` file.

`` `
<iosPod name = "GoogleMobileAdsMediationAtmosplayAds" version = "3.0.1">
     </ iosPod>
`` `

# AdMob Configuration Guide
In the Admob dashboard, complete the following operations to set up the Custom SDK Network.

## Create Mediation Group
Select Mediation and click Create Mediation Group.
<img src='resources/create_mediation_group.png'>

## Add Custom Event
1. Go to the Mediation group you just created and click Add custom event in the ad sources table.
<img src='resources/add_custom_event_1.png'>

2. Fill in a label for the event.
3. When testing, you need to turn off the default optimizing setting for AdMob's ad source. Simultaneously, set Atmosplay's eCPM as the highest so that it is at the top of the mediation waterfall.

<img src='resources/add_custom_event_2.png'>

## Configure Class Name And Parameter
1. For the Class Name, Please enter Atmosplay Adapter Class Name.
    - Banner
        ```
        AtmosplayAdsBannerAdapter
        ``` 
    - Interstitial
        ```
        AtmosplayAdsInterstitialAdapter
        ``` 
    - RewardedVideo
        ```
        AtmosplayAdsRewardedVideoAdapter
        ```  
    - RewwardedVideo Legacy
        ```
        AtmosplayAdsRewardedVideoAdapterLegacy
        ```  

2. The parameters are in Json format. Please keep in mind that the parameters cannot contain spaces and is case sensitive. The parameters for each ad format can be found in the descriptions following this section.

```json
{"AppID":"YOUR_APP_ID","AdUnitID":"YOUR_ADUNIT_ID"}
```

<img src='resources/add_custom_event_3.png'>

# Test
| Ad Format     | App_ID                               | Ad_Unit_id                           |
| ------------- | ------------------------------------ | ------------------------------------ |
| RewardedVideo | A650AB0D-7BFC-2A81-3066-D3170947C3DA | BAE5DAAC-04A2-2591-D5B0-38FA846E45E7 |
| Interstitial  | A650AB0D-7BFC-2A81-3066-D3170947C3DA | 0868EBC0-7768-40CA-4226-F9924221C8EB |
| Banner        | A650AB0D-7BFC-2A81-3066-D3170947C3DA | A49521F3-339D-994F-FC80-F9C4170AA0CF |