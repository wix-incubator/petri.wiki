### Useful for testing/QA/support etc
when an experiment exists on a given key ('The-Key'), even if it has 100% for the 'off' option, and even if the given user does not pass any filters you might have defined on that experiment, using the following url parameter will result in the value ('The-Value') being returned from laboratory's conduction:

**"http://yourUrl?petri_ovr=The-Key:The-Value"**

for overriding multiple experiments concatenate them : "?petri_ovr=The-Key:The-Value;Other-Key:Other-Value"

\* The value must be a valid value, i.e be one of the testgroups defined on the experiment