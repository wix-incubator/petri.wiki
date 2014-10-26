# Integrate Laboratory (petri client) into your app

* Laboratory is supported for any Spring based application  
(If you need anything else, checkout the code of petri-spring-integration for inspiration or contact us to discuss)  
</br>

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
* add the LaboratoryConfig to your applicationContext

```
 <bean class="com.wixpress.petri.laboratory.LaboratoryConfig"/>
```

* Create a 'laboratory.properties' file under you resources folder, with values matching your installed Petri server:
 
```
    petri.url=http://<sever>:<port>/petri/api    
```

* Take a look at the [sample-petri-app](https://github.com/wix/petri/tree/master/sample-petri-app) project for a full example

</br>
