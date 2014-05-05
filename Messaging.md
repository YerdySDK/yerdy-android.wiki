# Messaging

Yerdy can be used to show users messages configured in the dashboard.  See below for implementation details.

## Placements

Using placements you can target different messages to different places inside your game. For example,
you could add a `level_complete` placement and then setup a daily message rewarding the user for 
completing a level to encourage users to complete a level daily.

Some examples placements could include `launch`, `game_over`, `level_complete`, and `achievement_unlocked`

**Note:** *Placements are optional. If you wish to show any message regardless of placement you can simply 
pass in `nil` to most methods taking a placement.*

## Showing messages

To show a message, simply call `showMessage:`, passing in a placement:

	[[Yerdy sharedYerdy] showMessage:@"launch"];

If you wish to check if a messsage is available before trying to show one, you can use `isMessageAvailable:`:

	if ([[Yerdy sharedYerdy] isMessageAvailable:@"launch"]) {
		[[Yerdy sharedYerdy] showMessage:@"launch"];
	} else {
		NSLog(@"No message available");
	}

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

	- (void)yerdy:(Yerdy *)yerdy handleReward:(YRDReward *)reward
	{
		NSDictionary *rewards = reward.rewards;
		
		// 'rewards' is a dictionary contain reward names & amounts, like:
		//	@{ 
		//		@"Gold" : @5
		//		@"Bicycle" : @1
		//	}
		// For example, if you have a class 'InventoryManager' used for tracking the user's inventory,
		// you could do something like:
		
		for (NSString *rewardName in rewards) {
			NSNumber *count = rewards[rewardName];
			if ([rewardName isEqual:@"Gold"]) {
				// handle "Gold" specially because it is a currency
				[[InventoryManager sharedManager] addGold:count.intValue];
			} else {
				// assume everything else is just in game items of some sort
				[[InventoryManager sharedManager] addItem:rewardName count:count.intValue];
			}
		}
	}

	- (void)yerdy:(Yerdy *)yerdy handleInAppPurchase:(YRDInAppPurchase *)purchase
	{
		// 'purchase' contains a product identifer you can use to start an in-app purchase.
		// For example, if you have a class 'InAppManager' used for handling in app purchases,
		// you could do something like:
		
		[[InAppManager sharedManager] startInAppPurchase:purchase.productIdentifier];
	}

	- (void)yerdy:(Yerdy *)yerdy handleItemPurchase:(YRDItemPurchase *)purchase
	{
		// 'purchase' contains a product identifer you can use to start an in-game item purchase
		// For example, if you have a class 'StoreManager' used for purchasing in game items,
		// you could do something like:

		[[StoreManager sharedManager] purchaseItem:purchase.item];
	}
