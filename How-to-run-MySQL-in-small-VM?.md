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

### Step4: Login MySQL and check
* Login MySQL
```
MySQL -u <user_account> -p
```
* Check performance_schema is turned off
```
SELECT SUBSTRING_INDEX(event_name,'/',2) AS
       code_area, FORMAT_BYTES(SUM(current_alloc))
       AS current_alloc
       FROM sys.x$memory_global_by_current_bytes
       GROUP BY SUBSTRING_INDEX(event_name,'/',2)
       ORDER BY SUM(current_alloc) DESC;
```