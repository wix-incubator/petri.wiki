Installing a Petri server is easy:

1. create a 'petri.properties' file under resources. 


```
	username : <username_string>
    password : <password_string>
    url : <url_string>
    port : <int>
```
 
   
2. compile the project  
 
3. cd petri/petri-spring-integration/target/

4. Run the server : `java -jar petri-spring-integration-1.19.0-SNAPSHOT.jar`