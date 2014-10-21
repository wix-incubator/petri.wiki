Installing a Petri server is easy:

1. compile the project  

2. copy the resulting jar and lib folder from the target folder to your folder of choice.


```
	cp petri-spring-integration/target/petri-spring-integration-1.19.0-SNAPSHOT.jar
    cp -r petri-spring-integration/target/lib .
```
  
3. create a 'petri.properties' file


```
    username : <username_string>
    password : <password_string>
    url : <url_string>
    port : <int>
```

4. Run the server : `java -jar petri-spring-integration-n-11.19.0-SNAPSHOT.jar`






