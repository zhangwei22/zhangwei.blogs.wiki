####自己也是初识drools，分享一下搭建过程，共勉。如有理解不对的地方望指出

#####1.先去drools官网drools.org下载必要的war包（我的服务器用的是tomcat）

#####2.下载Drools Workbench（Tomcat 7+ WAR）和KIE Execution Server（kie-server-6.5.0.Final-webc）

#####3.先来装一下workbench：（安装在8080端口的tomcat下）
* 阅读docs说在war包下有一个README.txt文件，对安装过程有详细的说明

* 首先准备它所需要的jar包：btm-2.1.4.jar; btm-tomcat55-lifecycle-2.1.4.jar; h2-1.3.168.jar; jta-1.1.jar; slf4j-api-1.7.2.jar;slf4j-jdk14-1.7.2.jar放到tomcat的lib目录，另外地，mysql-connector-java-5.1.6.jar包也要放在该目录下

* 在tomcat的conf目录创建btm-config.properties和resources.properties 文件，里面的内容见readme.txt
```
//btm-config.properties中的内容：
bitronix.tm.serverId=tomcat-btm-node0
bitronix.tm.journal.disk.logPart1Filename=${btm.root}/work/btm1.tlog
bitronix.tm.journal.disk.logPart2Filename=${btm.root}/work/btm2.tlog
bitronix.tm.resource.configuration=${btm.root}/conf/resources.properties
```
```
//resources.properties中的内容：
resource.ds1.className=bitronix.tm.resource.jdbc.lrc.LrcXADataSource
resource.ds1.uniqueName=jdbc/jbpm
resource.ds1.minPoolSize=10
resource.ds1.maxPoolSize=20
resource.ds1.driverProperties.driverClassName=com.mysql.jdbc.Driver
resource.ds1.driverProperties.url=jdbc:mysql://127.0.0.1:3306/drools?useUnicode=true&characterEncoding=UTF-8
resource.ds1.driverProperties.user=root
resource.ds1.driverProperties.password=root
resource.ds1.allowLocalTransactions=true
```

* 在tomcat的bin目录下创建setenv.sh文件，里面内容如下（这里注意一个细节，里面的内容是在同一行，如果是复制粘贴的话，它是在多行，要改到一行）：
```
CATALINA_OPTS="-Xmx512M -XX:MaxPermSize=512m -Dbtm.root=$CATALINA_HOME -Dorg.jbpm.cdi.bm=java:comp/env/BeanManager -Dbitronix.tm.configuration=$CATALINA_HOME/conf/btm-config.properties -Djbpm.tsr.jndi.lookup=java:comp/env/TransactionSynchronizationRegistry -Djava.security.auth.login.config=$CATALINA_HOME/webapps/kie-drools-wb-6.5.0.Final-tomcat7/WEB-INF/classes/login.config -Dorg.kie.server.persistence.ds=java:comp/env/jdbc/jbpm -Dorg.kie.server.persistence.tm=org.hibernate.service.jta.platform.internal.BitronixJtaPlatform -Dorg.kie.server.id=testServer -Dorg.kie.server.location=http://localhost:8080/kie-server-6.5.0.Final-webc/services/rest/server -Dorg.kie.server.controller=http://localhost:8080/kie-drools-wb-6.5.0.Final-tomcat7/rest/controller -Dorg.kie.server.user=tomcat -Dorg.kie.server.pwd=tomcat -Dorg.kie.server.controller.user=tomcat -Dorg.kie.server.controller.pwd=tomcat"
```

* 在tomcat的lib目录放入kie-tomcat-integration-6.2.0.Final.jar和jacc-1.0.jar包

* 修改tomcat里conf目录下的server.xml的Host标签Value的className：
```
<Valve className="org.kie.integration.tomcat.JACCValve" /> 
```

* 在tomcat里的conf目录下的tomcat-users.xml添加一个用户：
```
<role rolename="admin"/>
<user username="drools" password="drools" roles="admin"/>
```

* 到webapps/kie-drools-wb-6.5.0.Final-tomcat7/WEB-INF/classes/META-INF/目录下，修改persistence.xml文件中的数据库方言（注掉上一行，改成下一行）：
```
<!--<property name="hibernate.dialect" value="org.hibernate.dialect.H2Dialect"/>-->
<property name="hibernate.dialect" value="org.hibernate.dialect.MySQL5Dialect"/>
```

* 在conf目录下修改context.xml文件：
```
<Resource name="jdbc/jbpm" auth="Container" type="javax.sql.DataSource" 
        driverClassName="com.mysql.jdbc.Driver" 
        url="jdbc:mysql://127.0.0.1:3306/drools?useUnicode=true&amp;characterEncoding=UTF-8" 
        username="root" 
        password="root" 
        maxActive="20" 
        maxIdle="1" 
        maxWait="5000" />
```

* 修改tomcat目录bin下的catalina.sh文件
```
export CATALINA_OPTS="-Dbtm.root=$CATALINA_HOME \
        -Dbitronix.tm.configuration=$CATALINA_HOME/conf/btm-config.properties \
        -Djbpm.tsr.jndi.lookup=java:comp/env/TransactionSynchronizationRegistry \
        -Djava.security.auth.login.config=$CATALINA_HOME/webapps/kie-drools/WEB-INF/classes/login.config \
        -Dorg.jboss.logging.provider=jdk"
export JAVA_OPTS="-d64 -server -showversion -Xms1024m -Xmx1024m -XX:PermSize=256m -XX:MaxPermSize=256m -XX:CICompilerCount=8 -XX:+UseCompressedOops -XX:-DontCompileHugeMethods -Xss256k -XX:+AggressiveOpts -XX:+UseBiasedLocking -XX:MaxTenuringThreshold=31 -XX:+CMSParallelRemarkEnabled -XX:+UseCMSCompactAtFullCollection -XX:+UseFastAccessorMethods -Djava.awt.headless=true -XX:+UseCMSInitiatingOccupancyOnly -XX:+UseGCOverheadLimit -XX:+UseConcMarkSweepGC -XX:+UseParNewGC -XX:MaxGCPauseMillis=200 -Dorg.kie.demo=false"
```

* 在mysql中建立一个库，名为drools:
```
//登录数据库
create database drools;
```

* 启动tomcat生效，访问http://localhost:8080/kie-drools-wb-6.5.0.Final-tomcat7，登录配置

* 加一个细节：启动tomcat报错
```
警告: Unable to instantiate EJB Asynchronous Bean. Falling back to Executors' CachedThreadPool.
javax.naming.NameNotFoundException: Name [module/SimpleAsyncExecutorService] is not bound in this Context. Unable to find [module].
```
需要在setenv.sh文件中额外再加：
```
-Dorg.uberfire.async.executor.safemode=true
```
详情见：[https://my.oschina.net/liumaohua977/blog/781763](https://my.oschina.net/liumaohua977/blog/781763)

* 说明，我这里的TOMCAT环境变量配置（在/etc/profile）：
```
export CATALINA_BASE=/usr/local/apache-tomcat-7.0.75
export CATALINA_HOME=/usr/local/apache-tomcat-7.0.75
```


#####4.安装KIE Execution Server：（安装在8081端口的tomcat下）
* 首先准备它所需要的jar包：btm-2.1.4.jar; btm-tomcat55-lifecycle-2.1.4.jar; h2-1.3.168.jar; jta-1.1.jar; slf4j-api-1.7.2.jar;slf4j-jdk14-1.7.2.jar放到tomcat的lib目录
* 在tomcat里的conf目录下的tomcat-users.xml添加一个用户：
```
<role rolename="admin"/>
  <role rolename="kie-server"/>
  <role rolename="manager"/>
  <role rolename="manager-gui"/>
<user username="drools" password="mimidai123" roles="admin,manager,manager-gui,kie-server"/>
```
* 启动tomcat生效，访问http://localhost:8081/kie-server-6.5.0.Final-webc/services/rest/server/，进去能看到一个简单的XML文档

#####

#####

#####

