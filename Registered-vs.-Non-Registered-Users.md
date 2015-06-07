# Registered vs. Non-Registered Users

One of the important fields the ExperimentSnapshotBuilder requires you to define is the ```withOnlyForLoggedInUsers```.

Trying to call the 'build' method without setting this field will result in
```IllegalArgumentException("an experiment cannot be created without specifying the onlyForLoggedInUsers field");```

For a deeper explanation on what this field means and why it is mandatory [read here](https://github.com/wix/petri/wiki/How-Petri-Persists-Experience-For-Users)  (In short - for writing to the correct cookie and also for using server side state wisely).

### What value should you set 
1. Use ```true``` if - the experiment is conducted only for logged in users - i.e in an area in your product where it is garaunteed that the user is identified (for example the user's dasboard)
2. Use ```false``` if - the experiment can be conducted for non-logged in users (for exmaple in your landing pages)

### Specifying correct values via experiment specs
When creating a spec you have the option of calling the ```withScopes(ScopeDefinition... scopes)``` method.
A scope definition defines the name/tag of the product and what type of users this spec can run on.
Examples: 

* ScopeDefinition.aScopeDefinitionOnlyForLoggedInUsers("dashboard")
* ScopeDefinition.aScopeDefinitionForAllUserTypes("landingPages")

You then use these scope definitions to enforce correct creation of experiments, as explained here (link here). So if, for example, a spec has only 'aScopeDefinitionForAllUserTypes', the corresponding experiment should be built with ```withOnlyForLoggedInUsers(false)```

The name/tag of the scope can be used for tagging of specs and easy filtering in your UI, and also in the laboratory.conductByScope API (link here)
