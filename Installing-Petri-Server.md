## Pre requisite - Installing the Petri DB:
Petri requires a db . It has been tested against mysql and h2 . 

* To create the schema:

```
CREATE TABLE experiments (id INT AUTO_INCREMENT, experiment MEDIUMTEXT, last_update_date BIGINT, orig_id INT,
PRIMARY KEY(id, last_update_date))
CREATE TABLE specs (id INT PRIMARY KEY AUTO_INCREMENT, fqn VARCHAR (255) NOT NULL, spec MEDIUMTEXT, UNIQUE KEY (fqn))
```
        
# Installing a Petri server is easy:

* compile the project  

* copy the resulting jar and lib folder from the target folder to your folder of choice.


```
	cp petri-servlet-api-integration/target/petri-servlet-api-integration-1.19.0-SNAPSHOT.jar
    cp -r petri-servlet-api-integration/target/lib .
```
  
* create a 'petri.properties' file (values should match your db  and the port the server will receive rpc calls on )


```
    db.username : <username_string>
    db.password : <password_string>
    db.url : <url_string>
    server.port : <int>
```

* Run the server : `java -jar petri-servlet-api-integration-1.19.0-SNAPSHOT.jar`

</br>
</br>
</br>


