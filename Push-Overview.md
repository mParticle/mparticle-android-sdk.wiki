## mParticle Android Push

The mParticle platform supports multiple push and marketing automation services. In the context of Android, push is facilitated over the Google Cloud Messaging (GCM) service. The mParticle Android SDK is able to handle registration for GCM, as well as parsing and optionally displaying GCM messages. Use this overview to help your understanding of push and to troubleshoot when necessary.

### Overview

If you're new to push in the context of Android start here and at the linked resources for an overview. 

#### FCM vs GCM

Google Cloud Messaging (GCM) is a Google's push message service which replaced the now defunct C2DM service in 2012. In 2016, Google announced Firebase Cloud Messaging (FCM), which inhereted the functionality of GCM. While GCM will continued to be supported, it will not receive any new features, and Google highly recommends that any new apps are build using FCM. Since Firebase Cloud Messaging is backwards compatible with Google Cloud Messaging's Client implementation, you can choose to migrate your server-side implementation to FCM, while leaving you client code unmodified

#### Android vs. iOS

The Android platform and FCM/GCM Service have a significantly different design than the iOS platform and the Apple Push Notification Service (APNS). Among all of the differences, there are two key differences to always keep in mind:

##### 1. Permissions

On Android, even in the latest version (6.0 Marshmallow), you do not need to ask users for push permissions. You still need to define permissions in your application's manifest file as described later in this document, but these permissions are *implicitly granted* when the user installs your app. This is very different than iOS where the operating system forcibly shows the users a dialog that they can choose to deny. If you'd like, per good practice, you can decide to design your own dialog, preferences pane, or other settings mechanism that allows users to disable push - but there is technically no way that the user can prevent you from acquiring a push token after they've installed your app.

##### 2. Showing Notifications

Coming from iOS it's common for developers and app owners to equate push messages with the displaying of a notification on the device. On Android, the two concepts are completely decoupled: a GCM message is simply a free-form blob of data that you can send to your app - it's completely up to you to determine what you'd like to do or trigger based on that blob of data. Some examples are:

- Waking your application up to tell it to request some data
- Sending data directly to an app so that it doesn't need to make a seperate API request
- Or, commonly, sending a human-readable message, so that you can show the user a notification, or otherwise display some UI based on the content of the message

The Android operating system *does not in any way* facilitate displaying a notification on the device. On iOS, APNS messages must follow a strict format, and the operating system automatically turns APNS messages into notifications on the device.

[GCM Concepts](https://developers.google.com/cloud-messaging/concept-options)
[FCM Concepts](https://firebase.google.com/docs/cloud-messaging/concept-options)

#### GCM Architecture Basics

Interaction with GCM is all done by way of a Google Account and a **Google Console App** that you must create. Regardless of which push integration/service you use - you will need to create this app, enable it for GCM, and acquire two items:

1. A **server key** associated with your Google Console App. This is how your push provider will authenticate with GCM/FCM when it attempts to send push messages to your users (ex. `AIzaSyCbZnXe73whfHuCX5lQncXfR1dyCRPT1vo`)
2. The **project ID**, or sender ID, of your Google Console App (ex. `214351432329`)

See the Google Developers Console here: https://console.developers.google.com 

#### FCM Architecture Basics

Interaction with FCM is all done by way of a Google Account and a **Firebase Console App** that you must create. Regardless of which push integration/service you use - you will need to create this app, enable it for FCM, and acquire two items:

1. A **server key** associated with your Google Console App. This is how your push provider will authenticate with GCM/FCM when it attempts to send push messages to your users (ex. `AIzaSyCbZnXe73whfHuCX5lQncXfR1dyCRPT1vo`)
2. The **project ID**, or sender ID, of your Google Console App (ex. `214351432329`)

See the Firebase Console here: https://console.firebase.google.com

#### Data flow

##### Push Registration

1. User installs your app. If your app has been correctly instrumented to push, permissions are implicitly granted to your app to register for and receive GCM messages.
2. Your app tells the mParticle SDK that it should register for GCM, either via programmatic API invocation, or via XML configuration.
3. The mParticle SDK uses your configured Google Console App project ID to request a push registration token.
4. The Android Operating System and Google Play Services requests a registration token on your app's behalf, and returns the token to the mParticle SDK.
5. The mParticle SDK sends the push token to your configured push provider(s). Your push providers store this push token for later use.

Tokens may change based on a number of scenarios, so the mParticle SDK will continually requests and sync push tokens on subsequent application launches.

##### Sending a GCM/FCM push

1. You navigate to your configured push provider(s) (ex. Appboy), and create a campaign or otherwise configure it to send a push message to the GCM service.
2. The push provider uses the **server key** of your Google Console App to authenticate with GCM, and together with the GCM tokens/associated users that mParticle has provided, the provider sends a blob of data (*note that this can be in any format, and will differ across every provider*) to GCM/FCM for delivery to each device.
3. The Android Operating System receives the blob of data, and sends a `com.google.android.c2dm.intent.RECEIVE` *broadcast* to your application. 
4. The mParticle sees this broadcast, and starts a *service* to parse it further.
5. The mParticle SDK will decifer the originating integration of the GCM message *based on the format of the GCM message blob*. At this point mParticle will either attempt to show a simple notification message itself, or it will forward the GCM message to any embedded Kits, such as Appboy, and leave it up to the Kit to parse the message and optionally show a notification.


### Push Checklist

#####GCM
1. Follow [this wizard](https://developers.google.com/mobile/add?platform=android) to create/edit a Google Console app and enable it for GCM, and save your **Server API Key** and **Sender ID** for later use.

#####FCM
1. Click 'Add Project' in [the Firebase console](https://console.firebase.google.com) to create/edit a Firebase app and enable it for FCM, select your app's settings, and press the button to download `google-services.json` file which will contain your **Server API Key** and **Sender ID**

2. Configure your push provider(s), such as Appboy, with the **Server API Key** that you saved from #1.
3. Enable the push provider(s) in the [mParticle integrations dashboard](https://app.mparticle.com/providers)
4. Add the Google Play Services GCM SDK to your application (`com.google.android.gms:play-services-gcm`) as [described here](https://developers.google.com/android/guides/setup).
5. Add the mParticle Core SDK to your application if you haven't already. 
6. **If using Appboy, Kahuna or Urban Airship, add the Appboy, Kahuna or Urban Airship Kit**.
6. Verify that you have updated your `AndroidManifest.xml` as described below.
7. Using the **Sender ID** acquired above, enable push via the mParticle SDK by either:

 - Calling the following API on app start-up, or when you deem appropriate if you would like to give users a choice:

    ```java
    MParticle.getInstance().Messaging().enablePushNotifications("<insert sender id here>");
    ```
 - Or configuring your `mparticle.xml` file:
 
   ```xml
   <?xml version="1.0" encoding="utf-8" ?>
   <resources>
           ...
           <bool name="mp_enablePush">true</bool>
           <string name="mp_pushSenderId">INSERT SENDER ID HERE</string>
           ...
   </resources>
   ```

### `AndroidManifest.xml`

In order to register for and receive push messages, you **must** add the following to your AndroidManifest.xml file:

#### Permissions

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.GET_ACCOUNTS" />
<uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />
```

#### Additional GCM Permissions (not required for FCM)
```
<uses-permission android:name="android.permission.WAKE_LOCK" />
<!-- Adjust the following for your application name -->
<permission android:name="YOUR-APPLICATION-PACKAGE-NAME.permission.C2D_MESSAGE" android:protectionLevel="signature"/>
<uses-permission android:name="YOUR-APPLICATION-PACKAGE-NAME.permission.C2D_MESSAGE" />
```

### `MPReceiver`

Add the following broadcast receiver to your manifest. `MPReceiver` is used to listen for GCM messages as they are received, it will then pass the given `Intent` onto `MPService`.

```xml
<receiver
    android:name="com.mparticle.MPReceiver"
    android:permission="com.google.android.c2dm.permission.SEND">
    <intent-filter>
        <action android:name="com.google.android.c2dm.intent.RECEIVE" />
        <!-- Use your package name as the category -->
        <category android:name="YOUR-APPLICATION-PACKAGE-NAME" />
    </intent-filter>
</receiver>
```

- [Source code of MPReceiver](https://github.com/mParticle/mparticle-android-sdk/blob/master/android-core/src/main/java/com/mparticle/MPService.java)

### `MPService`

Finally, add the the following service to your manifest. `MPService` is used to actually parse GCM messages as they are received.

```xml
<service android:name="com.mparticle.MPService" />
```

- [Source code of MPService](https://github.com/mParticle/mparticle-android-sdk/blob/master/android-core/src/main/java/com/mparticle/MPService.java)
- [Find more docs on mParticle push configuration here](http://docs.mparticle.com/#androids)

### Special Appboy Considerations

As stated above, GCM messages are composed of a free-form blob, and do not imply that a notification will be shown, or what will happen if/when a notification is tapped. When using the Appboy Kit, you must add Appboy's additional BroadcastReceiver, and implement and add an additional `BroadcastReceiver` to your manifest to trigger the proper behavior when a push is received and tapped. This receiver specifically listens for particular Appboy Intent actions that the Appboy Kit will fire after the mParticle SDK has forwarded a push message to it:

```xml
<receiver android:name="com.appboy.AppboyGcmReceiver">
    <intent-filter>
         <category android:name="YOUR-APPLICATION-PACKAGE-NAME" />
    </intent-filter>
</receiver>
<receiver android:name="YOURBROADCASTRECEIVERNAME" android:exported="false" >
  <intent-filter>
    <!-- Replace YOUR-APPLICATION-PACKAGE-NAME with the package name of your app -->
    <action android:name="YOUR-APPLICATION-PACKAGE-NAME.intent.APPBOY_PUSH_RECEIVED" />
    <action android:name="YOUR-APPLICATION-PACKAGE-NAME.intent.APPBOY_NOTIFICATION_OPENED" />
  </intent-filter>
</receiver>
```

You should confirm that your receiver is properly registered by sending a GCM message, and setting a breakpoint or logging a message within the `onReceive` method for your receiver.

[See more on how to configure the look and behavior of Appboy push here](https://documentation.appboy.com/Android/#push-notifications)
