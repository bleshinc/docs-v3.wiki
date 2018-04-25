## Migration from previous versions (below v3.2.4) of Blesh SDK
1. Remove **Blesh SDK module** that you've created before via aar file from your project.
2. Delete **startService** method calls and any **LocalBroadcast register/unregister related with BleshTemplateResultReceiver** that already defined in your classes.
3. Compare your **AndroidManifest** in your project with the code in the document. Delete the redundant definitions in case you have.
4. Remove Blesh SDK related dependencies you added in your app's build.gradle.

***

## 1. Adding Blesh Android SDK dependency to your project

### Gradle & jcenter

Make sure jcenter repository is included in your project's top level build.gradle file. This should be done automatically by Android Studio whenever you create new project. 

##### MyApplication/build.gradle
```java
buildscript {
    repositories {
        jcenter()
        google()
    }

...

    ext {
       /*
        * All com.android.support and com.google.android.gms:play-services libraries 
          in app and BleshSDK must use the exact same version specification 
          (mixing versions can lead to runtime crashes!!!)
        */
        versions = [supportLibrary = '25.4.0', playServices = '11.8.0']
    }

...

}
```

##### MyApplication/app/build.gradle
Add Blesh Android SDK dependency to your build.gradle

```java
dependencies {
    ...

   /* 
    * You can specify dependencies like below in case you need any of them in your app
    * 
    * implementation "com.android.support:support-v4:${supportLibrary}"
    * implementation "com.google.android.gms:play-services-xxx:${playServices}"
    */

    ...
    implementation 'com.blesh.sdk:sdk:3.4.9'
    ...
}
```
> The apps that depend on **_compileSdkVersion 27_** may use **implementation 'com.blesh.sdk:sdk:3.4.10'_** and **_versions = [supportLibrary = '27.1.0', playServices = '11.8.0']_**

## 2. Required Permissions as of Android 6.0

The manifest definitions and permissions we are using, will be automatically merged with your application module's manifest, once you add Blesh Android SDK dependency into project as shown above. However, one of the dangerous permissions that Blesh is using to operate properly, ACCESS_FINE_LOCATION, requires you to request for the permission at runtime from your users.

If you are not familiar with how to do that, please refer to our [Blesh Android 6.0 Permissions Guide](https://github.com/bleshinc/docs-v3/wiki/Blesh-Android-6.0-Permissions-Guide) page.

## 3. Providing API user and key
Once you delivered **your application's package name** to us via **email**, we will register it in our system (ie: com.my.application) and send you **API user** and **key**.

## 4. Implementing BleshHelperService

Create a new package named "blesh" in your app package and implement the Service below. 
 
* Keep in mind that optionalKey and integrationId are optional, both fields accept only String objects.
* integrationId - some unique id (ie: userId in your app) in case you'd prefer to customize your content for your users.

```java
public class BleshHelperService extends Service {

    @Nullable
    @Override
    public IBinder onBind(Intent intent) {
        return null;
    }

    @Override
    public boolean onUnbind(Intent intent) {
        return super.onUnbind(intent);
    }

    @Override
    public void onCreate() {
        super.onCreate();

        isHostAppRunning(true);
    }

    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {

        try {
            startService(new BleshIntent.Builder("YOUR_API_USER", "YOUR_API_KEY", "YOUR_INTEGRATION_ID")
                    //.optionalKey("")                     //(Optional)
                    //.notificationSmallIcon("small_icon") //small_icon.png (For Notification)
                    //.notificationColor("#890A5B")        //Color Code (For Notification, Optional)
                    .getIntent(this));
        } catch (IllegalArgumentException e) {
            e.printStackTrace();
        }

        return START_STICKY;
    }

    @Override
    public void onDestroy() {
        super.onDestroy();

        isHostAppRunning(false);

        stopSelf();
    }

    private void isHostAppRunning(boolean status) {
        Intent intent = new Intent(BleshConstant.BLESH_HOST_APP);
        intent.putExtra(BleshConstant.BLESH_HOST_APP_RUNNING_STATUS, status);
        sendBroadcast(intent);
    }
}
```

Now you can start BleshHelperService in your launcher activity's onCreate() method in your application.

```java
 startService(new Intent(this, BleshHelperService.class));
```

And stop BleshHelperService in onDestroy() method.

```java
 stopService(new Intent(this, BleshHelperService.class));
```

## 4. Receiving Global Broadcasts
We will be using global broadcasts to inform your application for the user interactions, once they receive a template via an assigned beacon and interact with it. BleshTemplateResultReceiver will always be delivered whether the host application is running or not. 
 
```java
public class BleshTemplateResultReceiver extends BroadcastReceiver {
    private static final String TAG = "BleshTemplate";

     @Override
    public void onReceive(Context context, Intent intent) {

        if (intent.getAction().equals(BleshConstant.BLESH_TEMPLATE_RESULT_ACTION)) {

            String actionType = intent.getStringExtra(BleshConstant.BLESH_ACTION_TYPE);
            String actionValue = intent.getStringExtra(BleshConstant.BLESH_ACTION_VALUE);

            if (actionType != null && actionValue != null) {

                Log.w(TAG, "received action type:" + actionType);
                Log.w(TAG, "received action value:" + actionValue);
            }
        }
    }
}
```
## 5. Application Class
If you have Application class, add the init call as below. If don't, create an Application class and also define it in your AndroidManifest.

```java
public class MyApplicationClass extends Application {
    @Override
    public void onCreate() {
        super.onCreate();

        BleshSdkComponent.init(this);
    }
...
```

## 6. AndroidManifest 

Register service and broadcast receiver in your AndroidManifest.xml as below between application tags.

```xml
   <application android:name=".MyApplicationClass"
...
        <receiver
            android:name=".blesh.BleshTemplateResultReceiver"
            android:exported="false" >
            <intent-filter>
                <action android:name="com.blesh.sdk.templateresultaction" />
            </intent-filter>
        </receiver>

        <service android:name=".blesh.BleshHelperService" android:exported="false" />
...
   </application>
```

## 7. Proguard

If you are using Proguard, add the following parameters to your Proguard config file(default is 'proguard-android.txt'). Please avoid duplication of proguard rules after merging your app and SDK proguard rules!

```yaml
# This is a configuration file for ProGuard.
# http://proguard.sourceforge.net/index.html#manual/usage.html

##----Blesh----
-dontwarn com.blesh.sdk.**
-keep class com.blesh.sdk.** { *; }
-keep interface com.blesh.sdk.** { *; }
-keepattributes Exceptions,InnerClasses,Signature,Deprecated,SourceFile,LineNumberTable,*Annotation*,EnclosingMethod
##----Blesh----

##----retrofit----
# Platform calls Class.forName on types which do not exist on Android to determine platform.
-dontnote retrofit2.Platform
# Platform used when running on Java 8 VMs. Will not be used at runtime.
-dontwarn retrofit2.Platform$Java8
##----retrofit----

##------- okhttp ---
-dontwarn okio.**
-dontwarn javax.annotation.**
-dontwarn javax.annotation.Nullable
-dontwarn javax.annotation.ParametersAreNonnullByDefault
##------- okhttp ---

##----Gson----
# Gson specific classes
-keep class sun.misc.Unsafe { *; }

# Application classes that will be serialized/deserialized over Gson
-keep class com.google.gson.examples.android.model.** { *; }

# Prevent proguard from stripping interface information from TypeAdapterFactory,
# JsonSerializer, JsonDeserializer instances (so they can be used in @JsonAdapter)
-keep class * implements com.google.gson.TypeAdapterFactory
-keep class * implements com.google.gson.JsonSerializer
-keep class * implements com.google.gson.JsonDeserializer
##----Gson----

####----universal-image-loader----
-keep class com.nostra13.universalimageloader.** { *; }
####----universal-image-loader----

###----google-play-services----##
-keep public class com.google.android.gms.* { public *; }
-dontwarn com.google.android.gms.**

-keep class * extends java.util.ListResourceBundle {
    protected Object[][] getContents();
}

-keep public class com.google.android.gms.common.internal.safeparcel.SafeParcelable {
    public static final *** NULL;
}

-keepnames @com.google.android.gms.common.annotation.KeepName class *
-keepclassmembernames class * {
    @ccom.google.android.gms.common.annotation.KeepName *;
}
###----google-play-services----##
```

## 8. Share an APK

Once you completed the integration, please share an APK with us. We will check and approve if everything works properly with the integration before you publish your release to the Google Play Store. Thanks!