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
- Add the following IP value ```2a01:4f8:b0:9243::2```
- The generated API key needs to be applied to our system
![]( https://raw.github.com/YerdySDK/yerdy-android/master/documentation/images/gcm_serverkey.png)
- In the Yerdy Dashboard on the Account page you will find the entry for the API Key
![]( https://raw.github.com/YerdySDK/yerdy-android/master/documentation/images/gcm_dashboard.png)

### Manifest Changes, Google Cloud Messaging Permissions and Services
Make the required [GCM Manifest Changes](https://github.com/YerdySDK/yerdy-android/wiki/Android-Manifest-Changes#google-cloud-messaging-permissions-and-services)

## Amazon
Go to [Obtaining Amazon Device Messaging Credentials](https://developer.amazon.com/public/apis/engage/device-messaging/tech-docs/02-obtaining-adm-credentials) and follow the directions on how to retrieve your ADM credentials.

### Retrieve your Amazon API Keys
After following the steps above to generate your Amazon API keys they need to be copied into the configuration section of the dashboard for the application.
![]( https://raw.github.com/YerdySDK/yerdy-android/master/documentation/images/ADM-Credentials.png)
The Android/Kindle Settings tab contains the API key that needs to be placed into the project explained in the [Amazon Store Your API Key as an Asset](https://developer.amazon.com/public/apis/engage/device-messaging/tech-docs/04-integrating-your-app-with-adm#Store%20Your%20API%20Key%20as%20an%20Asset) page.

### Manifest Changes, Amazon Device Messaging Permissions and Services
Make the required [ADM Manifest Changes](https://github.com/YerdySDK/yerdy-android/wiki/Android-Manifest-Changes#amazon-device-messaging-permissions-and-services)

## Icon Customization
You can customize the look of the push message icons that display on the device. Placing the necessary variations of ```notification_icon.png``` in the ```res/drawable_____``` folders will load the icons from your project instead of the SDK. 