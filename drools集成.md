####自己也是初识drools，分享一下搭建过程，共勉。如有理解不对的地方望指出

#####1.先去drools官网drools.org下载必要的war包（我的服务器用的是tomcat）

#####2.下载Drools Workbench（Tomcat 7+ WAR）和KIE Execution Server（kie-server-6.5.0.Final-webc）

#####3.先来装一下workbench：（安装在8080端口的tomcat下）
* 阅读docs说在war包下有一个readme.txt文件，对安装过程有详细的说明
* 首先准备它所需要的jar包：btm-2.1.4.jar; btm-tomcat55-lifecycle-2.1.4.jar; h2-1.3.168.jar; jta-1.1.jar; slf4j-api-1.7.2.jar;slf4j-jdk14-1.7.2.jar放到tomcat的lib目录
* 在tomcat的conf目录创建btm-config.properties和resources.properties 文件，里面的内容见readme.txt
* 在tomcat的bin目录下创建setenv.sh文件，里面内容见readme.txt（这里注意一个细节，里面的内容是在同一行，如果是复制粘贴的话，它是在多行，要改到一行）
* 在tomcat的lib目录放入kie-tomcat-integration-6.2.0.Final.jar和jacc-1.0.jar包
* 修改tomcat里conf目录下的server.xml的Host标签Value的className="org.apache.catalina.valves.AccessLogValve"
* 在tomcat里的conf目录下的tomcat-users.xml添加一个用户
```
<role rolename="admin"/>
<user username="drools" password="drools" roles="admin"/>
```
* 到webapps/kie-drools-wb-6.5.0.Final-tomcat7/WEB-INF/classes/META-INF/目录下，修改persistence.xml文件中的数据库方言（注掉上一行，改成下一行）：
```
<!--<property name="hibernate.dialect" value="org.hibernate.dialect.H2Dialect"/>-->
<property name="hibernate.dialect" value="org.hibernate.dialect.MySQL5Dialect"/>
```
* 启动tomcat生效，访问http://localhost:8080/kie-drools-wb-6.5.0.Final-tomcat7，登录配置
* 加一个细节：启动tomcat报错
```
警告: Unable to instantiate EJB Asynchronous Bean. Falling back to Executors' CachedThreadPool.
javax.naming.NameNotFoundException: Name [module/SimpleAsyncExecutorService] is not bound in this Context. Unable to find [module].
```
需要在setenv.sh文件中额外再加 
```
-Dorg.uberfire.async.executor.safemode=true
```
详情见：[https://my.oschina.net/liumaohua977/blog/781763](https://my.oschina.net/liumaohua977/blog/781763)

#####4.安装KIE Execution Server：（安装在8081端口的tomcat下）
* 首先准备它所需要的jar包：btm-2.1.4.jar; btm-tomcat55-lifecycle-2.1.4.jar; h2-1.3.168.jar; jta-1.1.jar; slf4j-api-1.7.2.jar;slf4j-jdk14-1.7.2.jar放到tomcat的lib目录
* 在tomcat里的conf目录下的tomcat-users.xml添加一个用户
```
<role rolename="kie-server"/>
<user username="kieserver" password="kieserver" roles="kie-server"/>
```
* 启动tomcat生效，访问http://localhost:8081/kie-server-6.5.0.Final-webc/services/rest/server/，进去能看到一个简单的XML文档

#####

#####

#####

