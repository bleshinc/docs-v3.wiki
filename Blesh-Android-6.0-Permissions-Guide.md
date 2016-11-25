Since Marshmallow(6.0), [dangerous permissions](http://developer.android.com/guide/topics/security/permissions.html#normal-dangerous) must be [requested at runtime](http://developer.android.com/training/permissions/requesting.html) from the user, using an Activity context.

For Blesh Android SDK, this means if you want to support devices running Android API level 23 and above(6.0) or if your project is compiled with ```targetApiLevel=23```, we are expecting you to request ```ACCESS_FINE_LOCATION``` permission from your users at runtime for Blesh service to run properly.

#### Why do we need location permission at all?
Documentation for [startScan](https://developer.android.com/reference/android/bluetooth/le/BluetoothLeScanner.html#startScan(android.bluetooth.le.ScanCallback)) method enforces the requirement for either of the location permissions.
 
>Start Bluetooth LE scan with default parameters and no filters. The scan results will be delivered through callback.
Requires BLUETOOTH_ADMIN permission. An app must hold ACCESS_COARSE_LOCATION or ACCESS_FINE_LOCATION permission in order to get results.

For the hardware we tested so far, Bluetooth scan simply returns an empty list unless either of these location permissions are granted and location is enabled.

#### What about other permissions?

Normal permissions will continue to work as before, they will be granted automatically once users install your app.
WRITE_EXTERNAL_STORAGE is required for an exceptional case, when you want to show your users a template with a button to take a screenshot. We will request this permission only when the user presses that button, so you don't have to worry about that. You don't have to worry about the permission at all unless you want to use that optional "take screenshot" feature in your templates.

Below is the full list of manifest definitions for permissions required by Blesh service;

````
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<!--dangerous permissions - runtime access-->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.CALL_PHONE" />

<uses-feature android:name="android.hardware.bluetooth_le" android:required="false"/>
````

Setting **android:required="false"** for the bluetooth_le feature, ensures your application will be installed on older devices, even if they don't support bluetooth_le which is required for Blesh service. In this case, Blesh service won't be available to those users, yet the rest of your application should continue working as usual.

#### What happens when user denies requested permissions?

Nothing should happen, the expected behavior is for the rest of your application's features to continue working normally. Although we highly recommend explaining your users the consequences of denying location permission for your app, since they will not be receiving any of the templates you want to show in that case.

#### How about older devices, running below Android 6.0?

For all the older versions of your apps and older hardware, everything including Blesh SDK should continue working as before, without the need for the runtime permission controls.