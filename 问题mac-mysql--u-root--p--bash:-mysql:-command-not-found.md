### 问题描述：
#### 在mac终端上敲命令：
```
mysql -u root -p password
```
#### 终端显示：
```
-bash: mysql: command not found
```
####
如图：
#### ![问题截图](/Users/zhangwei/Desktop/wiki.png)

### 解决：
#### bash下：
```
alias mysql=/usr/local/mysql/bin/mysql
```  

```
alias mysqladmin=/usr/local/mysql/bin/mysqladmin
```

#### tcsh下：
```
alias mysql /usr/local/mysql/bin/mysql
```  

```
alias mysqladmin /usr/local/mysql/bin/mysqladmin
```


#### 那么接着就可以在终端上使用指令了，如设置密码
```
mysqladmin -u root -p password
```
