# Push Notification Setup

- [Google](#user-content-google)
- [Amazon](#user-content-amazon)

## Google

Go to [Google API Projects](https://console.developers.google.com/project) and create an API project if you don't already have one. You don't need a new Sender ID (Google Project Number) and GCM API Key for each application you can use the same values across multiple applications. 

### Retrieve you Google Project Number
The Project Number visible on the Overview tab is your Sender ID this needs to be put into the manifest.
![]( https://raw.github.com/YerdySDK/yerdy-android/master/documentation/images/gcm_projectnumber.png)
```<meta-data android:name="Yerdy_GCMSenderId" android:value="gcm:[SenderID]"/>```


### Enable GCM
Enable "Google Cloud Messaging for Android" under "APIs & auth" if it is not already enabled
![]( https://raw.github.com/YerdySDK/yerdy-android/master/documentation/images/gcm_enable.png)

### Configure Project Credentials
- "Crendentials" under "APIs & auth"
- "Create New Key"
- "Server Key"
- Add the following IP value ```144.76.71.240/27```
- The generated API key needs to be applied to our system
![]( https://raw.github.com/YerdySDK/yerdy-android/master/documentation/images/gcm_serverkey.png)
- In the Yerdy Dashboard on the Account page you will find the entry for the API Key
![]( https://raw.github.com/YerdySDK/yerdy-android/master/documentation/images/gcm_dashboard.png)

### Manifest Changes, Google Cloud Messaging Permissions and Services
These permissions are used to allow Google Cloud Messaging (Google Push Messaging) to fully function enhancing the Yerdy feature set.
```
<manifest>
    <permission android:name="[Your Package Name].permission.C2D_MESSAGE" android:protectionLevel="signature" />
    <uses-permission android:name="[Your Package Name].permission.C2D_MESSAGE" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />
    <uses-permission android:name="android.permission.VIBRATE"/>
    <application ...>
        <receiver
            android:name="com.yerdy.services.push.gcm.GCMBroadcastRecieverEx"
            android:permission="com.google.android.c2dm.permission.SEND" >
            <intent-filter>
                <action android:name="com.google.android.c2dm.intent.RECEIVE" />
                <action android:name="com.google.android.c2dm.intent.REGISTRATION" />
                <!-- Must match package on OS level 10-15 -->
                <category android:name="[Your Package Name]" />
            </intent-filter>
        </receiver>
        <service android:name="com.yerdy.services.push.gcm.GCMIntentService" />
        <meta-data android:name="Yerdy_GCMSenderId" android:value="gcm:[SenderID]"/>
    </application>
</manifest>
```

## Amazon
Go to [Obtaining Amazon Device Messaging Credentials](https://developer.amazon.com/public/apis/engage/device-messaging/tech-docs/02-obtaining-adm-credentials) and follow the directions on how to retrieve your ADM credentials.

## Icon Customization
You can customize the look of the push message icons that display on the device. Placing the necessary variations of ```notification_icon.png``` in the ```res/drawable_____``` folders will load the icons from your project instead of the SDK. 