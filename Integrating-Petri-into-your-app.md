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

* Add the following filters to your web.xml file 
```
    <filter>
        <filter-name>laboratoryFilter</filter-name>
        <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
    </filter>

    <filter-mapping>
        <filter-name>laboratoryFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>

    <listener>
        <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
    </listener>

    <listener>
        <listener-class>org.springframework.web.context.request.RequestContextListener</listener-class>
    </listener>
```

* Take a look at the [sample-petri-app](https://github.com/wix/petri/tree/master/sample-petri-app) project for a full example

</br>
