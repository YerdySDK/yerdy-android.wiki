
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
