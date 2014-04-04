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

### Messaging
Yerdy can be used to show users messages configured in the dashboard. See below for implementation details.
Placements

Using placements you can target different messages to different places inside your game. For example, you could add a level_complete placement and then setup a daily message rewarding the user for completing a level to encourage users to complete a level daily.

Some examples placements could include launch, game_over, level_complete, and achievement_unlocked

**Note:** Placements are optional. If you wish to show any message regardless of placement you can simply pass in null to most methods taking a placement.
Showing messages

To show a message, simply call showMessage, passing in a placement:

```showMessage(Activity activity, String placement)```

If you wish to check if a message is available before trying to show one, you can use isMessageAvailable

```
if(Yerdy.getInstance().isMessageAvailiable("launch"))
    Yerdy.getInstance().showMessage(this, "launch");}
```

Handling message triggered rewards and purchases

An important part of Yerdy’s messaging features is being able to reward the user or trigger a purchase inside the app (for example, when an item is on sale). To support this, you need to implement a few methods in the YerdyMessageDelegate protocol and set your object as the messageDelegate:

```
@Override
public void handleInAppPurchase(YRDInAppPurchase purchase) {
    // 'purchase' contains a product identifier you can use to start an in-app purchase.
    // For example, if you have a class 'InAppManager' used for handling in app purchases,
    // you could do something like:
    startInAppPurchase(purchase.getProductIdentifier());
}

@Override
public void handleItemPurchase(YRDItemPurchase purchase) {
    // 'purchase' contains a product identifier you can use to start an in-game item purchase
    // For example, if you have a class 'StoreManager' used for purchasing in game items,
    // you could do something like:
    startItemPurchase(purchase.getItem());
}

@Override
public void handleReward(YRDReward reward) {
    // 'rewards' is a dictionary contain reward names & amounts, like:
    // { "bricks" : 5 }
    // For example, if you have a class 'InventoryManager' used for tracking the user's inventory,
    // you could do something like:
    for(YRDRewardItem item : reward.getRewards()) {
        inventoryManager.addItem(item.getName(), item.getAmount());
    }
}
```

### Push Messaging
Everything needed to get push messaign working is mentionted in [GCM APi Key](https://github.com/YerdySDK/yerdy-android/wiki/GCM-API-Key) and [Manifest Changes](https://github.com/YerdySDK/yerdy-android/wiki/Manifest-Changes) beyond that however you can also customize the look of the push messages. Placing the neccessary variations of ```notification_icon.png``` in the ```res/drawable_____``` folders it will load the icons from your project instead of the SDK. 

### Event Tracking
#### Player Progression Events
Milestones are grouped by category. For example, you may have a ‘map’ category and your milestones could be ‘unlocked world 1’, ‘unlocked world 2’, ‘unlocked world 3’, etc…

```
Yerdy.getInstance().playerProgression("world", "unlocked world " + mapNumber);
```

####Tracking screen visits
```
Yerdy.getInstance().logScreenVisit("menu");
```

####User-defined Events
Used to track any other metrics you may find interesting. For example, you could have an event to see which character is selected most often
```
Map<String, String> map = new HashMap<String, String>();
map.put("Name", "Bob");
Yerdy.getInstance().logEvent("Change", map);
```
