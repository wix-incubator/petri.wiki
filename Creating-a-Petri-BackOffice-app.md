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

* Create an instance of FullPetriClient pointing to your Petri Server 

```java
FullPetriClient  petriClient = PetriRPCClient.makeFor("http://localhost:9901/petri/api");
```

* Create a spec definition for your experiment 

```java
private  void createSpec(String specKey, List<String> testGroupValues, String scopeName) {
        petriClient.addSpecs(asList(
                aNewlyGeneratedExperimentSpec(specKey).
                        withTestGroups(testGroupValues).
                        withScopes(aScopeDefinitionOnlyForLoggedInUsers(scopeName)).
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
