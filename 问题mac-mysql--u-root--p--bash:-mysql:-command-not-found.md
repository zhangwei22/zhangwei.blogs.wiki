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
#### ![问题](http://zwsee.com:8989/images/github/mac-mysql-alias1.png)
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
### 或者配置mysql的环境变量
在profile文件中加上（mac中是bash_profile）:
```
export PATH=/usr/local/mysql/bin/mysql:$PATH
```
source profile生效


#### 那么接着就可以在终端上使用指令了，如设置密码
```
mysqladmin -u root -p password
```
![问题](http://zwsee.com:8989/images/github/mac-mysql-alias2.png)
