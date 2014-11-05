In order to create and modify experiment you will need to create a backoffice app  

* add petri-core dependency to your pom

```
<dependency>
	<groupId>com.wixpress.common</groupId>
    <artifactId>wix-petri-core</artifactId>
</dependency>
 ```
* add petri-spring-integration dependency to your pom
    

```
<dependency>
 	<groupId>com.wixpress.common</groupId>
    <artifactId>petri-spring-integration</artifactId>   
</dependency>
```

* Create an instance of PetriClient pointing to your Petri Server 

```java
PetriClient  petriClient = PetriRPCClient.makeFor("http://localhost:9901/petri/api");
```

* Create a spec definition for your experiment 

```java
private  void createSpec(String specKey, List<String> testGroupValues, String scopeName, boolean onlyForLoggedInUsers) {
        petriClient.addSpecs(asList(
                aNewlyGeneratedExperimentSpec(specKey).
                        withTestGroups(testGroupValues).
                        withScopes(new ScopeDefinition(scopeName, onlyForLoggedInUsers)).
                        build()));
}
```

* Create an experiment 

```java
private  void createExperiment(String specKey, List<TestGroup> testGroups, boolean onlyForLoggedIn) {
        DateTime now = new DateTime();
        petriClient.insertExperiment(
                anExperimentSnapshot().
                        withStartDate(now.minusMinutes(1)).
                        withEndDate(now.plusYears(1)).
                        withKey(specKey).
                        withGroups(testGroups).
                        withOnlyForLoggedInUsers(onlyForLoggedIn).
                        build());
    }
```
