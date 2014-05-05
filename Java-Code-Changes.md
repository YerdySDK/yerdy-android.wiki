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



## Player Progression

You can track a user's progression through your app by logging the milestones that the user passes.  For example, in an endless runner you might track a player's progression based on how far they run and how many enemies they kill.

	// When the user runs 500m
	[[Yerdy sharedYerdy] logPlayerProgression:@"distance" milestone:@"500m"];
	// When the user runs 1000m
	[[Yerdy sharedYerdy] logPlayerProgression:@"distance" milestone:@"1000m"];
	// etc...
	
	// When the users kills 50 enemies
	[[Yerdy sharedYerdy] logPlayerProgression:@"kills" milestone:@"50"];
	// When the users kills 100 enemies
	[[Yerdy sharedYerdy] logPlayerProgression:@"kills" milestone:@"100"];
	// etc...

## Screen Visit Tracking

You can track which screens your users visit via the `logScreenVisit:` method.  For example, you could gain insight into which screens users frequent the most.

	// When they visit the store
	[[Yerdy sharedYerdy] logScreenVisit:@"store"];
	
	// When they visit the settings screen
	[[Yerdy sharedYerdy] logScreenVisit:@"settings"];

## Custom Events

Additionally, you can track events that are specific to your game and any parameters related to that event.  For example, in a puzzle game you may wish to see how many stars your users are getting.

	[[Yerdy sharedYerdy] logEvent:@"LevelComplete" parameters:@{ @"Stars", @"3" }];
	
**Note:** *The parameters keys & values are strings so you may need put some values into "buckets" before logging an event to get meaningful data.  For example:*

	int points = 1244;
	NSString *bucket = nil;
	
	if (points < 500) {
		bucket = @"< 500";
	} else if (points > 500 && points <= 1000) {
		bucket = @"500 - 1000";
	} else if (points > 1000 && points <= 1500) {
		bucket = @"1000 - 1500";
	} else if (points > 1500) {
		bucket = @"> 1500";
	}
	
	NSDictionary *parameters = @{
		@"Points" : bucket,
	};
	[[Yerdy sharedYerdy] logEvent:@"LevelComplete" parameters:parameters];
	