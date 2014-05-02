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