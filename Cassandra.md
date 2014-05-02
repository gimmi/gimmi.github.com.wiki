* Download/unzip binary .tar.gz from http://cassandra.apache.org
* Create dirs
  * log
  * data
  * commitlog
  * saved_caches
* Edit `conf\log4j-server.properties`
  * `log4j.appender.R.File=log/system.log`
* Edit `conf\cassandra.yaml`
  * `saved_caches_directory: saved_caches`
  * `data_file_directories: data`
  * `commitlog_directory: commitlog`
* Run `bin\cassandra -f`
* Run `py -2 bin\cqlsh`

````
cqlsh> create keyspace mykeyspace with replication = { 'class': 'SimpleStrategy', 'replication_factor': 1 };
cqlsh> use mykeyspace;
cqlsh:mykeyspace> create table users(user_id int primary key, fname text, lname text);
cqlsh:mykeyspace> insert into users(user_id, fname, lname) values(1745, 'john', 'smith');
cqlsh:mykeyspace> insert into users(user_id, fname, lname) values(1744, 'john', 'doe');
cqlsh:mykeyspace> insert into users(user_id, fname, lname) values(1746, 'john', 'smith');
cqlsh:mykeyspace> select * from users;
cqlsh:mykeyspace> create index on users(lname);
cqlsh:mykeyspace> select * from users where lname = 'smith';
````