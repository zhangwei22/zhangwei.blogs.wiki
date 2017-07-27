## 要改三个地方：   
##### 1.CATALINA_HOME/conf/server.xml中的三个端口都改掉，改成与另一个tomcat不同   

##### 2./etc/profile环境变量再加一组   
```
export CATALINA_BASE2=/usr/local/kie-tomcat/apache-tomcat-7.0.75   
export CATALINA_HOME2=/usr/local/kie-tomcat/apache-tomcat-7.0.75   
```

##### 3.CATALINA_HOME/bin/catalina.sh 中最上面加上环境变量的引用：
```
export CATALINA_BASE=$CATALINA_BASE2
export CATALINA_HOME=$CATALINA_HOME2
```

##### 提示：修改了profile文件后要source /etc/profile使其生效

##### 注意：当改好这些，启功tomcat，可能还报异常：
```
Cannot find /bin/setclasspath.sh
This file is needed to run this program
```
退出远程，重新连接再试。