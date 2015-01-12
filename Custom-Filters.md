### How to add a filter with your own custom logic 
* any filter on the classpath that answers the following criteria will be available:
  - the class should be under the root package "filters" (similar to the "specs" package)
  - the class should implement the [Filter](https://github.com/wix/petri/blob/master/wix-petri-core/src/main/java/com/wixpress/petri/experiments/domain/Filter.java) interface 
  - the class should define the '@FilterTypeName("id")' annotation

* see example [here](https://github.com/wix/petri/blob/master/wix-petri-core/src/test/java/filters/AdditionalFilter.java) 