Welcome to the microservices-on-openshift wiki!

`create table emails (from_add varchar(50),to_add varchar(50),subject varchar(200),body varchar(1000),created_at datetime)`


```sh
mvn archetype:generate -DarchetypeArtifactId=jersey-quickstart-grizzly2\
-DarchetypeGroupId=org.glassfish.jersey.archetypes -DinteractiveMode=false\
-DgroupId=com.example -DartifactId=simple-service -Dpackage=com.example\
-DarchetypeVersion=2.22.2

mvn compile
mvn java:exec
mvn clean
```
