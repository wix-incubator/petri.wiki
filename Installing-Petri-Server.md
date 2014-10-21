# Installing a Petri server is easy:

* compile the project  

* copy the resulting jar and lib folder from the target folder to your folder of choice.


```
	cp petri-spring-integration/target/petri-spring-integration-1.19.0-SNAPSHOT.jar
    cp -r petri-spring-integration/target/lib .
```
  
* create a 'petri.properties' file


```
    username : <username_string>
    password : <password_string>
    url : <url_string>
    port : <int>
```

* Run the server : `java -jar petri-spring-integration-n-11.19.0-SNAPSHOT.jar`

</br>
</br>
</br>


# Installing the Petri DB:

* To create the schema:

```
jdbcTemplate.execute("CREATE TABLE experiments (id INT AUTO_INCREMENT, experiment MEDIUMTEXT, last_update_date BIGINT, orig_id INT, PRIMARY KEY(id, last_update_date))");
        jdbcTemplate.execute("CREATE TABLE specs (id INT PRIMARY KEY AUTO_INCREMENT, fqn VARCHAR (255) NOT NULL, spec MEDIUMTEXT, UNIQUE KEY (fqn))");
        ```
        
* Petri has been tested against mysql and h2






