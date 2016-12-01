## Android Studio

#### Importing Blesh Android SDK

You must make sure all the dependencies are added in your build.gradle file, along with the required permissions in your AndroidManifest.xml file of your application module. 

[Download: Blesh Android SDK v3.2](https://drive.google.com/drive/u/0/folders/0B5poQCFH-QMjalQ0NWdhQ1FIb1U)

#### Importing the .aar file

In Android Studio, go to **File->New->New Module** then select **Import .JAR/.AAR Package.** Choose Blesh-SDK-{version}-release.aar you downloaded in the previous step. This should create a new library module, with nothing in it but the Blesh SDK only. Then you can simply import this module and add necessary dependencies in your application module's build.gradle.

Define multiDexEnabled true in defaultConfig.

Modify build.gradle of your application as shown below;

```gradle
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile project(':Blesh-SDK-{version}-release')
    compile 'com.android.support:appcompat-v7:25.0.1'
    compile 'com.android.support:support-v4:25.0.1'
    compile 'com.google.android.gms:play-services-ads:10.0.0'
    compile 'com.google.android.gms:play-services-location:10.0.0'
    compile 'com.nostra13.universalimageloader:universal-image-loader:1.9.5'
    compile 'com.squareup.retrofit2:retrofit:2.1.0'
    compile 'com.squareup.retrofit2:converter-gson:2.1.0'
    compile 'com.google.dagger:dagger:2.7'
    compile 'com.google.dagger:dagger-compiler:2.7'
    compile 'com.squareup.okhttp3:logging-interceptor:3.4.1'
    compile 'org.altbeacon:android-beacon-library:2.9.1'
    compile 'com.google.code.gson:gson:2.7'
    compile 'com.android.support:multidex:1.0.1'
}
```

**Hint: All of the above dependencies must be present in your application module's build.gradle file. Missing dependencies may not prevent your project from being compiled but they will cause runtime exceptions.**

If you encounter ["okio-1.0.0.jar: Invalid package reference in library; not included in Android: java.nio.file. Referenced from okio.Okio"](https://github.com/square/okhttp/issues/1346) issue add the following option in build.gradle of your application module;

```gradle
android {
    lintOptions {
        abortOnError false
    }
}
```

### Required Permissions as of Android 6.0

The manifest definitions and permissions we are using, will be automatically merged with your application module's manifest, once you import Blesh SDK into project as shown above. However, one of the dangerous permissions that Blesh service is using to operate properly, ACCESS_FINE_LOCATION that is, requires you to request for the permission at runtime from your users.

If you are not familiar with how to do that, please refer to our [Blesh Android 6.0 Permissions Guide](https://github.com/bleshinc/docs-v3/wiki/Blesh-Android-6.0-Permissions-Guide) page.

### Start

**Attention: Please make sure that you delivered your application's package name and we registered it in our system (ie: com.my.application)**

#### BleshHelperService

We recommend implementing the following service. Please fill startBlesh function with your provided credentials.

* Keep in mind that optionalKey and integrationId is optional, both fields accept only String objects.
* integrationId - some unique id in case you'd prefer to customize your content for your users.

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

        startBlesh("your_api_user", "your_api_key", "your_integration_id");
    }

    @Override
    public void onDestroy() {
        super.onDestroy();

        isHostAppRunning(false);

        stopSelf();
    }

    public void startBlesh(String apiUser, String apiKey, String integrationId) {
        try {
            startService(new BleshIntent.Builder(apiUser, apiKey, integrationId).integrationType("M").optionalKey("").getIntent(this));
        } catch (IllegalArgumentException e) {
             e.printStackTrace();
        }
    }

    private void isHostAppRunning(boolean status) {
        Intent intent = new Intent(BleshConstant.BLESH_HOST_APP);
        intent.putExtra(BleshConstant.BLESH_HOST_APP_RUNNING_STATUS, status);
        sendBroadcast(intent);
    }
}
```

Now you can start BleshHelperService in your launcher activity's onCreate method in your application.

```java
 startService(new Intent(this, BleshHelperService.class));
```

And stop BleshHelperService in onDestroy method.

```java
 stopService(new Intent(this, BleshHelperService.class));
```

### Receiving Global Broadcasts
We will be using global broadcasts to inform your application for the user interactions, once they receive a template via an assigned beacon and interact with it. BleshTemplateResultReceiver will always be delivered whether the host application is running or not. 
 
```java
public class BleshTemplateResultReceiver extends BroadcastReceiver {
    private static final String TAG = "BleshTemplate";

    @Override
    public void onReceive(Context context, Intent intent) {
        if (intent.getAction().equals(BleshConstant.BLESH_TEMPLATE_RESULT_ACTION)) {
           if (intent.getStringExtra(BleshConstant.BLESH_ACTION_TYPE) != null &&
                    intent.getStringExtra(BleshConstant.BLESH_ACTION_VALUE) != null) {
                 Log.w(TAG, "received action type:" + intent.getStringExtra(BleshConstant.BLESH_ACTION_TYPE));
                 Log.w(TAG, "received action value:" + intent.getStringExtra(BleshConstant.BLESH_ACTION_VALUE));

                 // TODO - Your custom action here
            }
        }
    }
}
```
### Application Class
Note that in case of you have an Application class which is defined in AndroidManifest, your application class should extend from **com.blesh.sdk.App** and make definitions in AndroidManifest as below.

``` AndroidManifest
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"

   <application
        android:name=".App"
        tools:replace="android:name"
...
```

### AndroidManifest 

Register service and broadcast receiver in your AndroidManifest.xml as below between application tags.

```xml
        <receiver
            android:name=".blesh.BleshTemplateResultReceiver"
            android:enabled="true"
            android:exported="true" >
            <intent-filter>
                <action android:name="com.blesh.sdk.templateresultaction" />
            </intent-filter>
        </receiver>

        <service android:name=".blesh.BleshHelperService" />

...

   </application>
```

## Proguard

If you are using Proguard, add the following parameters to your Proguard config file(default is 'proguard-android.txt').

```yaml
##----Blesh----##
-keep class com.blesh.sdk.** { *; }
-keepattribute InnerClasses

##----retrofit----
# Platform calls Class.forName on types which do not exist on Android to determine platform.
-dontnote retrofit2.Platform
# Platform used when running on RoboVM on iOS. Will not be used at runtime.
-dontnote retrofit2.Platform$IOS$MainThreadExecutor
# Platform used when running on Java 8 VMs. Will not be used at runtime.
-dontwarn retrofit2.Platform$Java8
# Retain generic type information for use by reflection by converters and adapters.
-keepattributes Signature
# Retain declared checked exceptions for use by a Proxy instance.
-keepattributes Exceptions

##----Gson----##
-keepattributes Signature
-keepattributes *Annotation*
-keep class sun.misc.Unsafe { *; }
-keep class com.google.gson.examples.android.model.** { *; }

##----universal-image-loader----##
-keep class com.nostra13.universalimageloader.** { *; }

##----google-play-services----##
-keep class * extends java.util.ListResourceBundle {
    protected Object[][] getContents();
}
-keep public class com.google.android.gms.common.internal.safeparcel.SafeParcelable {
    public static final *** NULL;
}
-keepnames @com.google.android.gms.common.annotation.KeepName class *
-keepclassmembernames class * {
    @com.google.android.gms.common.annotation.KeepName *;
}
-keepnames class * implements android.os.Parcelable {
    public static final ** CREATOR;
}
```