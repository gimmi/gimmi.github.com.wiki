```
SET MYSQL_HOME=%~dp0mysql
start "MySQL Server" %MYSQL_HOME%\bin\mysqld --defaults-file=%MYSQL_HOME%\my.ini --bind-address=127.0.0.1 --console --log_syslog=0 --explicit_defaults_for_timestamp

SET PATH=D:\Tools\redmine\ruby\bin;%PATH%
SET RAILS_ENV=production
SET REDMINE_LANG=en

CD %~dp0redmine
start "Redmine Server" /D "%~dp0redmine" bundle exec rails server webrick -e production
```