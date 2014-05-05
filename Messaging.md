# Messaging

Yerdy can be used to show users messages configured in the dashboard.  See below for implementation details.

## Placements

Using placements you can target different messages to different places inside your game. For example,
you could add a `level_complete` placement and then setup a daily message rewarding the user for 
completing a level to encourage users to complete a level daily.

Some examples placements could include `launch`, `game_over`, `level_complete`, and `achievement_unlocked`

**Note:** *Placements are optional. If you wish to show any message regardless of placement you can simply 
pass in `null` to most methods taking a placement.*

## Showing messages

To show a message, simply call `showMessage(Activity activity, String placement)`, passing in a placement:

```showMessage(Activity activity, String placement);```

If you wish to check if a message is available before trying to show one, you can use `isMessageAvailiable(String placement)`:
```
if(Yerdy.getInstance().isMessageAvailiable("launch"))
    Yerdy.getInstance().showMessage(this, "launch");}
```

## Delegate methods

You can implement the `YerdyMessageDelegate` protocol to handle events related to messages (for example, pausing the game while a message is visible).  For example, in our game's view controller, we could implement `YerdyMessageDelegate` and do something like this:

	- (void)viewDidLoad
	{
		[super viewDidLoad];
		
		Yerdy *yerdy = [Yerdy sharedYerdy];
		yerdy.messageDelegate = self;
		[yerdy showMessage:nil];
	}
	
	- (void)yerdy:(Yerdy *)yerdy willPresentMessageForPlacement:(NSString *)placement
	{
		[self pauseGame];
	}
	
	- (void)yerdy:(Yerdy *)yerdy didDismissMessageForPlacement:(NSString *)placement
	{
		[self unpauseGame];
	}

## Handling message triggered rewards and purchases

An important part of Yerdy's messaging features is being able to reward the user or trigger a purchase inside the app (for example, when an item is on sale).  In your `YerdyMessageDelegate`, you implement something like this:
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
}```
