## 1. Integration

### 1.1. Cocoapods Integration

Suggested way of integrating BleshSDK is using Cocoapods. Just add the following line into your podfile. 

```
pod 'BleshSDK', :git => 'https://github.com/bleshcom/BleshSDKPod.git', :branch => 'master' 
```

#### *If your application uses IDFA, please use below command: 

```
pod 'BleshSDK', :git => 'https://github.com/bleshcom/BleshSDKPod.git', :branch => 'IDFA' 
```

Then, run the following command in your terminal: 

```
pod install
```

**After installing a pod, please make sure to open your project using .xcworkspace extension.

### 1.2. Manual Integration

You can download BleshSDK.framework from the address below.

```
https://github.com/bleshcom/BleshSDKPod
``` 

#### *If your application uses IDFA, please use the below link: 

```
https://github.com/bleshcom/BleshSDKPod/tree/IDFA
``` 

Import BleshSDK.framework in your Xcode project. Find the reference image below.

![](http://www.blesh.com/wp-content/uploads/2016/08/BleshSDKframework.png)

#### Other Frameworks

Other required frameworks are below. You need to import those to your project, as well.

> Accelerate.framework, AudioToolBox.framework, CoreLocation.framework, CoreBluetooth.framework, CoreTelephony.framework, SystemConfiguration.framework and UserNotifications.framework.

Please note that if your application uses IDFA, AdSupport.framework also needs to be imported.

Find the reference image below.

![](http://www.blesh.com/wp-content/uploads/2016/08/others.png)

## 2. Configuring Info.plist

To provide best UX for your subscribers you need to have some permissions after your application is installed. Per iOS User guides apps can ask for required permissions with their own sentences. These configurations can be tuned under Info.plist folder.

You can, of course, get more privileges, but NSLocationAlwaysUsage permission is required for best iBeacon UX. If, either you don’t get or subscriber does not give this permission, your app does not get notified when the app is in background or not in working state.

**Info.plist**

**Key:** NSLocationAlwaysAndWhenInUseUsageDescription

**Value:** “Your app requires this permission for serving with the best results”

**Key:** NSLocationWhenInUseUsageDescription

**Value:** “Selecting this option causes a limited experience!”

**Key:** NSLocationAlwaysUsageDescription

**Value:** “Your app requires this permission for serving with the best results”

**Key (iOS 10):** NSPhotoLibraryUsageDescription

**Key (iOS 11):** NSPhotoLibraryAddUsageDescription

**Value:** “Your app requires this permission for taking screenshot of campaigns”

Or you can copy & paste the following text to you info.plist file. 

```
    
    <key>NSLocationAlwaysUsageDescription</key>
    <string>Your app requires this permission for serving with the best results.</string>
    <key>NSLocationWhenInUseUsageDescription</key>
    <string>Selecting this option causes a limited experience!</string>
    <key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
    <string>Your app requires this permission for serving with the best results.</string>
    <key>NSPhotoLibraryUsageDescription</key>
    <string>Your app requires this permission for taking screenshots of campaigns. </string>
    <key> NSPhotoLibraryAddUsageDescription </key>
    <string>Your app requires this permission for taking screenshots of campaigns.</string>
```
### IMPORTANT NOTES:

Sometimes, while application is automatically processed, iTunes Connect may reject the binary stating missing 'NSBluetoothPeripheralUsageDescription' key. Although clients will never be presented with this permission since our SDK currently does not use Peripheral API, the following can be added to the info.plist file for convenience. 

**Key:** NSBluetoothPeripheralUsageDescription
**Value:** “Your app uses bluetooth to receive notifications from nearby devices.”

Please also note that BleshSDK does not require any Background Mode under Application Capabilities. Beacon and geofence monitoring does NOT require 'Location Updates' as a Background Mode, please be aware that mistakenly selecting this option can result in Apple rejecting your application.

## 3. Blesh Notification Sound

Include [BleshNotification.caf](https://www.dropbox.com/s/uex2pnkhgyid02e/BleshNotification.caf?dl=0) in your resources. It will appear as below.

![](http://www.blesh.com/wp-content/uploads/2016/08/sound.png)

## 4. Receiving Notification Actions

BleshSDK needs to be notified about incoming notification interactions. 

For our clients who use UNUserNotificationCenterDelegate, the following must be implemented: 

```

//Called when a notification is delivered when in background or closed
- (void)userNotificationCenter:(UNUserNotificationCenter *)center didReceiveNotificationResponse:(UNNotificationResponse *)response withCompletionHandler:(void (^)())completionHandler{
    
    [[Blesh sharedInstance] bleshReceivedUNNotification:response.notification];

    completionHandler();
    
}

//Called when a notification is delivered to a foreground app.
- (void)userNotificationCenter:(UNUserNotificationCenter *)center willPresentNotification:(UNNotification *)notification withCompletionHandler:(void (^)(UNNotificationPresentationOptions))completionHandler {

    [[Blesh sharedInstance] bleshReceivedUNNotification:notification];
     
    completionHandler(UNNotificationPresentationOptionAlert|UNNotificationPresentationOptionSound);
}

```

For backward compatibility for devices prior to iOS 10, the following should also be implemented in Application Delegate.

```
#import <BleshSDK/Blesh.h>

-(BOOL) application: (UIApplication*)application
         didFinishLaunchingWithOptions: (NSDictionary*)launchOptions
{

    UILocalNotification* notification =[launchOptions
    objectForKey:UIApplicationLaunchOptionsLocalNotificationKey];

    if(notification){
        [[Blesh sharedInstance] bleshReceivedLocalNotification:notification];
    }
    return YES;
}

-(void) application: (UIApplication*)application
         didReceiveLocalNotification: (UILocalNotification*)notification {
    [[Blesh sharedInstance] bleshReceivedLocalNotification:notification];
}

-(void) application: (UIApplication*)application
         handleActionWithIdentifier: (NSString*)identifier
               forLocalNotification: (UILocalNotification*)notification
                  completionHandler: (void(^)())completionHandler{

    [[Blesh sharedInstance] bleshReceivedLocalNotification:notification];
    completionHandler();
}
```

## 5. Providing API user and key

Once you delivered your application's bundle ID to us via email, we will register it in our system (ie: com.my.application) and send you API user and key.

## 6. Initializing Blesh SDK

This step involves initializing the BleshSDK in your project once the user credentials are received. If you do not have an APIUser and an APIKey please sign-in to Blesh CMS Platform. APIUser and APIKey are shown next to application definition in your account. Integration Type should be set as “M”. Remaining parameters are optional. IntegrationId field is for the unique subscriber token. You can give any information which makes the subscriber unique in your application’s understanding. Push Token and Optional Key parameters are supplementary parameters reserved for future reference.

```
[[Blesh sharedInstance] initBleshWithAPIUser:@"APIUser"
                                      APIKey:@"APIKey"
                             integrationType:@"M"
                               integrationId:@""
                                   pushToken:@""
                                 optionalKey:@""];
```

In order to continue to receive notifications even when the app is killed/not running in the background, invoking Blesh initialisation method should not require the application to be in the foreground. Please note that best practice is initialising Blesh under applicationDidFinishLaunchingWithOptions in the app delegate.

## 6. Receiving User Interactions

Once the user receives the push notification and opens it; BleshSDK informs your app that the user has interacted with your content. In order to receive this information, implement the code block below to your app.

***Please note that not implementing this handler will limit user interaction on the campaign.

```
[[Blesh sharedInstance] setDidCloseCampaignView:^(NSString* valueType,NSString* value){}];
```