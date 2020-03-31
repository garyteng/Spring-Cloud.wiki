## Check port is opened
```
telnet <"your_url"> 22   // ssh
telnet <"your_url"> 8080 // Tomcat
telnet <"your_url"> 3306 // MySQL
```

## Use following commands to print log and debug
```
sudo service jetty stop
sudo kill -9 `ps -ef | grep jetty | head -1 | xargs | cut -f2 -d' '`
sudo /sbin/chkconfig mysqld on
sudo /sbin/service mysqld stop
sudo /sbin/service mysqld start
mkdir -p /opt/jetty/my_base/logs
sudo chown -R ec2-user.ec2-user /opt/jetty*
cd /opt/jetty/my_base
/opt/jdk/bin/java -jar /opt/jetty/start.jar --add-to-start=http,deploy,jsp,logging-jetty,console-capture
cd /opt/jetty/my_base; /opt/jdk/bin/java -jar /opt/jetty/start.jar &
```
## Bring to foreground and kill the process
```
jobs
kill %ID
sudo service jetty start
```

## If you accidentally hang your VM, reboot your VM.
```
[AWS]: Actions -> Instance State -> Reboot
```
 
