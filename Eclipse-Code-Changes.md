###Initialize and Configure Yerdy
- ```YRDLog.SetLogLevel(YRDLogLevel)``` (Optional): Yerdy outputs data to LogCat, changing the log level will change the level of messages. ```YRDLogLevel.YRDLogSilent``` or ```YRDLogLevel.YRDLogError``` are recommended for release. 
- ```configureMessageDelegate(YerdyMessageDelegate)``` (Recomended): Used to notify your application of pull message actions
- ```configureCurrencies(Context, String[])``` (Recomended): Yerdy uses in-game currency changes to track user behaviours. Once set the order cannot be changed without loss or corruption of data, but you can add extras up to 6 total currencies
- ```startWithPublisherKey(Context, String)``` (Required): Initializes the yerdy SDK, to get your publisher key please visit [Yerdy](www.yerdy.com)
```
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    YRDLog.SetLogLevel(YRDLogLevel.YRDLogVerbose);
    Yerdy.getInstance().configureMessageDelegate(this);
    Yerdy.getInstance().configureCurrencies(this, new String[] { "platinum", "gold", "silver", "copper" });
    Yerdy.getInstance().startWithPublisherKey(this, PUBLISHER_KEY);
}
```
###Override Activity Life Cycles
Yerdy Requires these calls to accurately track user behaviors and sessions times etc.
```
@Override
protected void onResume() {
    super.onResume();
    Yerdy.getInstance().onResume(this);
}

@Override
protected void onPause() {
    super.onPause();
    Yerdy.getInstance().onPause();
}

@Override
public void onWindowFocusChanged(boolean hasFocus) {
    super.onWindowFocusChanged(hasFocus);
    Yerdy.getInstance().onWindowFocusChanged(hasFocus, this);
}
```
Call this when killing the application, not on every activity
```
@Override
protected void onDestroy() {
    super.onDestroy();
    Yerdy.getInstance().onDestroy();
}
```

### In Game Currencies
```TODO: Document```

### Virtual Goods Purchase Tracking
```TODO: Document```

### In App Purchase Tracking
```TODO: Document - Purchasing overall```
#### Google
```TODO: Document - Example Google Purchase```
#### Amazon
```TODO: Document - Example Amazon Purchase```

### Pull Messaging
```TODO: Document - Behaviors and functions```

### Push Messaging
```TODO: Document - Icon Customization```

### Event Tracking
```TODO: Document - Screen Examples```
```TODO: Document - Progression Examples```
```TODO: Document - Custom Examples```



```TODO: List changes needed in Eclipse```

