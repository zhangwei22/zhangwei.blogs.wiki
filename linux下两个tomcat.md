####要改三个地方：
#####1.CATALINA_HOME/conf/server.xml中的三个端口都改掉，改成与另一个tomcat不同

#####2./etc/profile环境变量再加一组
```
export CATALINA_BASE2=/usr/local/kie-tomcat/apache-tomcat-7.0.75
export CATALINA_HOME2=/usr/local/kie-tomcat/apache-tomcat-7.0.75
```

#####3.CATALINA_HOME/bin/catalina.sh 中的变量 CATALINA_BASE 和 CATALINA_HOME 都分别改成 CATALINA_BASE2 和 CATALINA_HOME2