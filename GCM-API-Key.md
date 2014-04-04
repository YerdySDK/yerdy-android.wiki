Go to [Google API Projects](https://console.developers.google.com/project) and create an API project if you don't already have one.

### Retrieve you Google Project Number
The Project Number visible on the Overview tab is your Sender ID this needs to be put into the manifest.
```TODO: Insert Image Here of screen shot with project key```
```<meta-data android:name="Yerdy_GCMSenderId" android:value="gcm:[SenderID]"/>```


### Enable GCM
Enable "Google Cloud Messaging for Android" under "APIs & auth" if it is not already enabled
```TODO: Insert Image Here of screen shot with GCM for android enabled```

### Configure Project Credentials
- "Crendentials" under "APIs & auth"
- "Create New Key"
- "Server Key"
- Add the following IP value ```144.76.71.240/27```
- The server API Key needs to be given to our servers

```TODO: Insert Image Here of screen shot with server api key```

```TODO: Insert Image Here of out dashboard where the entry is put```
![]( https://raw.github.com/YerdySDK/yerdy-android/blob/master/documentation/images/gcm_dashboard.png)
