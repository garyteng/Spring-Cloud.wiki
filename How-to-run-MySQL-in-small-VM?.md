## Problem:
My AWS t2.micro Instance runs either very slow or hanged some times when I try to run MySQL and Rest Controller simultaneously.

## Reason
I use htop and figure out that VM is out of memory.

## Solution:
### Step1: locate MySQL config file (my.cnf)
```
mysqld --help -verbose | grep my.cnf
```

### Step2: Add following line to config file (my.cnf)
```
[mysqld]
performance_schema = OFF
key_buffer_size = 5M
innodb_buffer_pool_size = 60M
```

### Step3: Restart the MySQL Server
```
sudo reboot
```
or
```
sudo /sbin/chkconfig mysqld on
sudo /sbin/service mysqld stop
sudo /sbin/service mysqld start
```
