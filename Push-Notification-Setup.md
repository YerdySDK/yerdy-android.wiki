## Push Notification Setup

Go to [Google API Projects](https://console.developers.google.com/project) and create an API project if you don't already have one.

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
