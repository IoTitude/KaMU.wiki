## Summary
This class is used to connect to a specific Cassandra database.

## Requirements
To use this class succesfuly you will need:
	- some version of Java (we used java8)
	- this Datastax library for Java
	- some version of Cassandra (we used 2.6.2)

## Cassandra
To install Cassandra you can use this [guide](https://docs.datastax.com/en/cassandra/2.0/cassandra/install/installDeb_t.html) provided by Datastax(or just google "Install Cassandra" and pick a guide of your liking).
After installation you can create user if you want or just use the default user(username:"cassandra", password:"cassandra").
Using Cassandra is fairly easy if you know mysql. You can use this [reference](https://docs.datastax.com/en/cql/3.1/cql/cql_reference/cqlCommandsTOC.html).

## Usage
You can call this class like below

      Map<String, Double> data = new HashMap<>();
      data = cassandraConn.getData(parameters, ID);

It wil return HashMap that has the data your query retriewed.

To explain how this class should be used you can open it to your browser [here](https://github.com/IoTitude/KaMU/blob/0.5/KaMU/src/kamu/CassandraConnector.java).

We used HashMap to temporarily store our data. You should initialize this hashmap as we have on lines 18 to 23. The first variable is the name of column in your table and second one is the value it has with certain ID number(variable deviceID on line 17 and used on line 32 with query).

You need to replace credentials on line 28 with the ones you have and query on line 32 to match the table you have.

The two loops starting line 33 will put the data your query retrieved to Hashmap we initialized earlier for you to use later.
