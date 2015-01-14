# Integrate Laboratory (petri client) into your app

* Laboratory is supported for any servlet-api based application:

    (If you want to use it from a different type of app please read this : [Laboratory as a Service](https://github.com/wix/petri/wiki/Using-Laboratory-as-a-Service))  

* Add petri-core dependency to your pom

```
<dependency>
    <groupId>com.wixpress.common</groupId>
    <artifactId>wix-petri-core</artifactId>
    <version>[insert version here]</version>
</dependency>
 ```

 * Create a 'laboratory.properties' file under you WEB-INF folder, with values matching your installed Petri server:
 
```
    petri.url=http://<sever>:<port>/petri/api    
```

* Add the following filters to your web.xml file 
```
    <filter>
        <filter-name>laboratoryFilter</filter-name>
        <filter-class>com.wixpress.petri.laboratory.http.LaboratoryFilter</filter-class>
        <init-param>
            <param-name>laboratoryConfig</param-name>
            <param-value>/WEB-INF/laboratory.properties</param-value>
        </init-param>
    </filter>

    <filter-mapping>
        <filter-name>laboratoryFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>
```

### Integration with Servlet API

* add petri-servlet-api-integration dependency to your pom

```
<dependency>
    <groupId>com.wixpress.common</groupId>
    <artifactId>petri-servlet-api-integration</artifactId>   
</dependency>
```

* Add the LaboratoryConfig spring configuration to your applicationContext

```
 <bean class="com.wixpress.petri.laboratory.LaboratoryConfig"/>
```


* Take a look at the [sample-petri-app](https://github.com/wix/petri/tree/master/sample-petri-app) project for a full example





</br>