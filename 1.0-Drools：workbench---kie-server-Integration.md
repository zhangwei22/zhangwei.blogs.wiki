### 自己也是初识drools，分享一下搭建过程，共勉。如有理解不对的地方望君指出

#### 1.先去drools官网drools.org下载必要的war包（我的服务器用的是tomcat）

#### 2.下载Drools Workbench（Tomcat 7+ WAR）和KIE Execution Server（kie-server-6.5.0.Final-webc）

#### 3.先来装一下workbench：（8080端口）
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
注意，这里的testServer要对应自己的服务器模版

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

* 到webapps/kie-drools-wb-6.5.0.Final-tomcat7/WEB-INF/classes/META-INF/目录下，修改persistence.xml文件中的数据库方言，hibernate.id.new_generator_mappings的值改成true：
```
<!--<property name="hibernate.dialect" value="org.hibernate.dialect.H2Dialect"/>-->
<property name="hibernate.dialect" value="org.hibernate.dialect.MySQL5Dialect"/>
```
```
<property name="hibernate.id.new_generator_mappings" value="true"/>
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
        -Djava.security.auth.login.config=$CATALINA_HOME/webapps/kie-drools-wb-6.5.0.Final-tomcat7/WEB-INF/classes/login.config \
        -Dorg.jboss.logging.provider=jdk"
export JAVA_OPTS="-d64 -server -showversion -Xms1024m -Xmx1024m -XX:PermSize=256m -XX:MaxPermSize=256m -XX:CICompilerCount=8 -XX:+UseCompressedOops -XX:-DontCompileHugeMethods -Xss256k -XX:+AggressiveOpts -XX:+UseBiasedLocking -XX:MaxTenuringThreshold=31 -XX:+CMSParallelRemarkEnabled -XX:+UseCMSCompactAtFullCollection -XX:+UseFastAccessorMethods -Djava.awt.headless=true -XX:+UseCMSInitiatingOccupancyOnly -XX:+UseGCOverheadLimit -XX:+UseConcMarkSweepGC -XX:+UseParNewGC -XX:MaxGCPauseMillis=200 -Dorg.kie.demo=false"
```

* 在mysql中建立一个库，名为drools:
```
//登录数据库
create database drools;
```

* 启动tomcat生效，访问http://localhost:8080/kie-drools-wb-6.5.0.Final-tomcat7，登录配置

* 说明，我这里的TOMCAT环境变量配置（在/etc/profile）：
```
export CATALINA_BASE=/usr/local/apache-tomcat-7.0.75
export CATALINA_HOME=/usr/local/apache-tomcat-7.0.75
```

* 遇到的问题：

###### 1.启动tomcat报错
```
警告: Unable to instantiate EJB Asynchronous Bean. Falling back to Executors' CachedThreadPool.
javax.naming.NameNotFoundException: Name [module/SimpleAsyncExecutorService] is not bound in this Context. Unable to find [module].
```
需要在setenv.sh文件中额外再加：
```
-Dorg.uberfire.async.executor.safemode=true
```
详情见：[https://my.oschina.net/liumaohua977/blog/781763](https://my.oschina.net/liumaohua977/blog/781763)
###### 2.启动tomcat，报错端口被占用：
```
Caused by: java.io.IOException: Failed to open server socket for /127.0.0.1:9418
	at org.uberfire.java.nio.fs.jgit.daemon.git.Daemon.start(Daemon.java:213)
	at org.uberfire.java.nio.fs.jgit.JGitFileSystemProvider.buildAndStartDaemon(JGitFileSystemProvider.java:611)
	... 28 more
Caused by: java.net.BindException: 地址已在使用 (Bind failed)
	at java.net.PlainSocketImpl.socketBind(Native Method)
	at java.net.AbstractPlainSocketImpl.bind(AbstractPlainSocketImpl.java:387)
	at java.net.ServerSocket.bind(ServerSocket.java:375)
	at java.net.ServerSocket.<init>(ServerSocket.java:237)
	at org.uberfire.java.nio.fs.jgit.daemon.git.Daemon.start(Daemon.java:211)
	... 29 more
```
看哪个进程在用这个端口，并kill：
```
[root@bogon bin]# lsof -i:9418
COMMAND   PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
java    38081 root  466u  IPv6 189641      0t0  TCP localhost:git (LISTEN)
[root@bogon bin]# kill 38081
[root@bogon bin]# 
```
###### 3.原来的setenv.sh的配置是按照官方的文档复制粘贴过来的，workbench在执行服务器/远程服务器选项下什么都没有
看了这篇文章[Installing KIE Server and Workbench on same server](http://mswiderski.blogspot.jp/2015/10/installing-kie-server-and-workbench-on.html)，把setenv.sh中的内容换成了这个(记得把kie-wb和kie-server换成你自己的)：
```
CATALINA_OPTS="-Xmx512M -XX:MaxPermSize=512m -Dbtm.root=$CATALINA_HOME -Dorg.jbpm.cdi.bm=java:comp/env/BeanManager -Dbitronix.tm.configuration=$CATALINA_HOME/conf/btm-config.properties -Djbpm.tsr.jndi.lookup=java:comp/env/TransactionSynchronizationRegistry -Djava.security.auth.login.config=$CATALINA_HOME/webapps/kie-drools-wb-6.5.0.Final-tomcat7/WEB-INF/classes/login.config -Dorg.kie.server.persistence.ds=java:comp/env/jdbc/jbpm -Dorg.kie.server.persistence.tm=org.hibernate.service.jta.platform.internal.BitronixJtaPlatform -Dorg.kie.server.id=tomcat-kieserver -Dorg.kie.server.location=http://localhost:8080/kie-server-6.5.0.Final-webc/services/rest/server -Dorg.kie.server.controller=http://localhost:8080/kie-drools-wb-6.5.0.Final-tomcat7/rest/controller -Dorg.kie.server.user=tomcat -Dorg.kie.server.pwd=tomcat -Dorg.kie.server.controller.user=tomcat -Dorg.kie.server.controller.pwd=tomcat"
```
运行tomcat，报错401。
然后查对比文档，在这个后面又加上登录信息：
```
-Dorg.kie.server.user=tomcat -Dorg.kie.server.pwd=tomcat -Dorg.kie.server.controller.user=tomcat -Dorg.kie.server.controller.pwd=tomcat
```
再启动tomcat，可以看见remote server了：
![remote server](http://zwsee.com:8989/images/github/remote-server.png)

* 参考博客：
[jboss规则引擎KIE Drools 6.3.0 Final 教程(1)](http://m.blog.csdn.net/article/details?id=51143914) 



#### 4.安装KIE Execution Server：（8080端口）
* 首先准备它所需要的jar包：btm-2.1.4.jar; btm-tomcat55-lifecycle-2.1.4.jar; h2-1.3.168.jar; jta-1.1.jar; slf4j-api-1.7.2.jar;slf4j-jdk14-1.7.2.jar放到tomcat的lib目录
* 在tomcat里的conf目录下的tomcat-users.xml添加一个用户：
```
<tomcat-users>
  <role rolename="manager"/>
  <role rolename="admin"/>
  <role rolename="kie-server"/>
  <role rolename="manager-gui"/>
  <role rolename="rest-all"/>
  <user username="tomcat" password="tomcat" roles="admin,manager,manager-gui,kie-server,rest-all"/>
</tomcat-users>
```
* 启动tomcat生效，访问http://localhost:8081/kie-server-6.5.0.Final-webc/services/rest/server/，进去能看到一个简单的XML文档。[具体细节](http://stackoverflow.com/questions/26551535/setup-drools-kie-execution-server-credentials)


#### 5.java代码来测试与应用：
```lang:java
//测试代码：
package os.nut.drools;

import java.util.LinkedList;
import java.util.List;

import org.kie.api.KieServices;
import org.kie.api.command.Command;
import org.kie.api.command.KieCommands;
import org.kie.api.runtime.ExecutionResults;
import org.kie.server.api.marshalling.MarshallingFormat;
import org.kie.server.api.model.ServiceResponse;
import org.kie.server.client.KieServicesClient;
import org.kie.server.client.KieServicesConfiguration;
import org.kie.server.client.KieServicesFactory;
import org.kie.server.client.RuleServicesClient;

import org.ske.cub.cubpro.CubObject;

/**
 * @author yiming
 * 
 * @description 本例子为kie-server java client json 调用droos规则
 */
public class KieServerClientTest {

	private static String url = "http://localhost:8080/kie-server-6.5.0.Final-webc/services/rest/server";
	private static String username = "tomcat";
	private static String password = "tomcat";
	private static String container = "cubContainer";
	private static String kieSession = "cubSession";

	public static void main(String[] args) {
		// bean 路径必须与kie-web上的bean 路径包名字段完全相同
		CubObject cubObj = new CubObject();
		cubObj.setMoneyAmount(5999);
		KieServicesConfiguration config = KieServicesFactory.newRestConfiguration(url, username, password);
		config.setMarshallingFormat(MarshallingFormat.JSON);
		config.setTimeout(30000L);

		KieServicesClient client = KieServicesFactory.newKieServicesClient(config);
		RuleServicesClient rules = client.getServicesClient(RuleServicesClient.class);

		KieCommands cmdFactory = KieServices.Factory.get().getCommands();

		List<Command<?>> commands = new LinkedList<Command<?>>();
		commands.add(cmdFactory.newInsert(cubObj, "cubObj"));
		commands.add(cmdFactory.newFireAllRules());
		ServiceResponse<org.kie.api.runtime.ExecutionResults> response = rules.executeCommandsWithResults(container,
				cmdFactory.newBatchExecution(commands, kieSession));

		System.out.println(response.getMsg());
		ExecutionResults result = response.getResult();
		cubObj = (CubObject) result.getValue("cubObj");
		System.out.println(cubObj.getDecisionPath());
	}
}
```

* workbench配置：
```
//data object
package org.ske.cub.cubpro;

/**
 * This class was automatically generated by the data modeler tool.
 */
public class CubObject implements java.io.Serializable
{
   static final long serialVersionUID = 1L;

   @org.kie.api.definition.type.Label(value = "int money")
   private java.lang.Integer moneyAmount=0;
   @org.kie.api.definition.type.Label(value = "string path")
   private java.lang.String decisionPath="";

   public CubObject()
   {
   }

   public java.lang.Integer getMoneyAmount()
   {
      return this.moneyAmount;
   }

   public void setMoneyAmount(java.lang.Integer moneyAmount)
   {
      this.moneyAmount = moneyAmount;
   }

   public java.lang.String getDecisionPath()
   {
      return this.decisionPath;
   }

   public void setDecisionPath(java.lang.String decisionPath)
   {
      this.decisionPath = decisionPath;
   }

   public CubObject(java.lang.Integer moneyAmount,
         java.lang.String decisionPath)
   {
      this.moneyAmount = moneyAmount;
      this.decisionPath = decisionPath;
   }
}
```

```
//rule file
package org.ske.cub.cubpro;

no-loop

rule "bigger 5000"
    when
        m : CubObject( moneyAmount>5000 );
    then
         modify (m) { setDecisionPath("GM999") };
         System.out.println("test print:>500,GM999");
end

rule "smell 5000"
    when
        m : CubObject( moneyAmount<=5000 );
    then
         modify (m) { setDecisionPath("AM000") };
         System.out.println("test print:<=5000,AM000");
end
```

* 运行结果：
```
Container cubContainer successfully called.
GM999
```
* 遇到的问题：

###### 1.url中的kie-server要对应自己的kie-server的名字，我的是kie-server-6.5.0.Final-webc；
###### 2.kiesession为空，要在workbench中项目的META-INF/kmodule.xml加上kbase和ksession：
```
<kmodule xmlns="http://jboss.org/kie/6.0.0/kmodule" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <kbase name="cubBase" packages="org.ske.cub.cubpro">
        <ksession name="cubSession" />
    </kbase>
</kmodule>
```
###### 3.这里要注意，在代码中javabean的路经和名字要跟workbench对应，并且字段也要对应。

* 参考博客：
[kie-server java client json for drools6.4](http://m.blog.csdn.net/article/details?id=52369143)

#####

