#### 事故描述：
##### java调用kie server代码：
```
package com.mimidai.cms.service.drools;

import java.util.LinkedList;
import java.util.List;

import org.kie.api.KieServices;
import org.kie.api.command.Command;
import org.kie.api.command.KieCommands;
import org.kie.server.api.marshalling.MarshallingFormat;
import org.kie.server.api.model.ServiceResponse;
import org.kie.server.client.KieServicesClient;
import org.kie.server.client.KieServicesConfiguration;
import org.kie.server.client.KieServicesFactory;
import org.kie.server.client.RuleServicesClient;
import org.springframework.stereotype.Service;

import com.mimidai.common.entity.drools.CustomerScore;

/**
 * 规则引擎服务
 * 
 */
@Service
public class ExecuteDroolsService {

	private static String url = "http://192.168.1.59:8080/kie-server-6.5.0.Final-webc/services/rest/server";
	private static String username = "tomcat";
	private static String password = "tomcat";
	private static String container = "scoreContainer";
	private static String kieSession = "cmsSession";

	public void updateCustomerScore() {
		// bean 路径必须与kie-web上的bean 路径包名字段完全相同
		CustomerScore customerScore = new CustomerScore();
		customerScore.setMoneyAmount(2000);
		KieServicesConfiguration config = KieServicesFactory.newRestConfiguration(url, username, password);
		config.setMarshallingFormat(MarshallingFormat.JSON);
		config.setTimeout(30000L);

		KieServicesClient client = KieServicesFactory.newKieServicesClient(config);
		RuleServicesClient rules = client.getServicesClient(RuleServicesClient.class);

		KieCommands cmdFactory = KieServices.Factory.get().getCommands();

		List<Command<?>> commands = new LinkedList<Command<?>>();
		commands.add(cmdFactory.newInsert(customerScore, "customerScore"));
		commands.add(cmdFactory.newFireAllRules());
		ServiceResponse<String> response = rules.executeCommands(container,
				cmdFactory.newBatchExecution(commands, kieSession));

		System.out.println(response.getMsg());
		String result = response.getResult();
		System.out.println(result);
		// ExecutionResults result = response.getResult();
		// customerScore = (CustomerScore) result.getValue("customerScore");
		System.out.println(customerScore.getDecisionPath());
	}
}

```

##### 1.pom.xml配置：
```
<dependency>
	<groupId>org.kie.server</groupId>
	<artifactId>kie-server-api</artifactId>
	<version>6.5.0.Final</version>
</dependency>
<dependency>
	<groupId>org.kie.server</groupId>
	<artifactId>kie-server-client</artifactId>
	<version>6.5.0.Final</version>
</dependency>
```

tomcat启动报错：
```
java.util.concurrent.ExecutionException: org.apache.catalina.LifecycleException: Failed to start component [StandardEngine[Catalina].StandardHost[localhost].StandardContext[/mimidai-cms]]
	at java.util.concurrent.FutureTask.report(FutureTask.java:122) [na:1.8.0_111]
	at java.util.concurrent.FutureTask.get(FutureTask.java:192) [na:1.8.0_111]
	at org.apache.catalina.core.ContainerBase.startInternal(ContainerBase.java:1119) ~[catalina.jar:7.0.72]
	at org.apache.catalina.core.StandardHost.startInternal(StandardHost.java:819) [catalina.jar:7.0.72]
	at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:145) [catalina.jar:7.0.72]
	at org.apache.catalina.core.ContainerBase$StartChild.call(ContainerBase.java:1571) [catalina.jar:7.0.72]
	at org.apache.catalina.core.ContainerBase$StartChild.call(ContainerBase.java:1561) [catalina.jar:7.0.72]
	at java.util.concurrent.FutureTask.run(FutureTask.java:266) [na:1.8.0_111]
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142) [na:1.8.0_111]
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617) [na:1.8.0_111]
	at java.lang.Thread.run(Thread.java:745) [na:1.8.0_111]
Caused by: org.apache.catalina.LifecycleException: Failed to start component [StandardEngine[Catalina].StandardHost[localhost].StandardContext[/mimidai-cms]]
	at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:162) [catalina.jar:7.0.72]
	... 6 common frames omitted
Caused by: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'scheduledTasks': Injection of autowired dependencies failed; nested exception is org.springframework.beans.factory.BeanCreationException: Could not autowire field: private com.mimidai.cms.service.loan.LoanService com.mimidai.cms.config.ScheduledTasks.loanService; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'loanService': Injection of autowired dependencies failed; nested exception is org.springframework.beans.factory.BeanCreationException: Could not autowire field: private com.mimidai.cms.service.loan.RepayService com.mimidai.cms.service.loan.LoanService.repayService; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'repayService': Injection of autowired dependencies failed; nested exception is org.springframework.beans.factory.BeanCreationException: Could not autowire field: private com.mimidai.cms.service.loan.LoanApplyService com.mimidai.cms.service.loan.RepayService.loanApplyService; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'loanApplyService': Injection of autowired dependencies failed; nested exception is org.springframework.beans.factory.BeanCreationException: Could not autowire field: private com.mimidai.cms.service.loan.LoanApplyWebService com.mimidai.cms.service.loan.LoanApplyService.loanApplyWebService; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'loanApplyWebService': Injection of autowired dependencies failed; nested exception is org.springframework.beans.factory.BeanCreationException: Could not autowire field: private com.mimidai.common.utils.UserScoreRuleRunner com.mimidai.cms.service.loan.LoanApplyWebService.userScoreRuleRunner; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'userScoreRuleRunner': Injection of autowired dependencies failed; nested exception is org.springframework.beans.factory.BeanCreationException: Could not autowire field: private org.kie.api.runtime.KieSession com.mimidai.common.utils.UserScoreRuleRunner.kieSessionScore; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'kieSessionScore' defined in class path resource [com/mimidai/common/utils/UserScoreRuleRunner.class]: Bean instantiation via factory method failed; nested exception is org.springframework.beans.BeanInstantiationException: Failed to instantiate [org.kie.api.runtime.KieSession]: Circular reference involving containing bean 'userScoreRuleRunner' - consider declaring the factory method as static for independence from its containing instance. Factory method 'kieSessionScore' threw exception; nested exception is java.lang.NoSuchFieldError: SOLVER
	at org.springframework.beans.factory.annotation.AutowiredAnnotationBeanPostProcessor.postProcessPropertyValues(AutowiredAnnotationBeanPostProcessor.java:334) ~[spring-beans-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.populateBean(AbstractAutowireCapableBeanFactory.java:1214) ~[spring-beans-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:543) ~[spring-beans-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:482) ~[spring-beans-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:306) ~[spring-beans-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:230) ~[spring-beans-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:302) ~[spring-beans-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:197) ~[spring-beans-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.beans.factory.support.DefaultListableBeanFactory.preInstantiateSingletons(DefaultListableBeanFactory.java:772) ~[spring-beans-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.context.support.AbstractApplicationContext.finishBeanFactoryInitialization(AbstractApplicationContext.java:839) ~[spring-context-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.context.support.AbstractApplicationContext.refresh(AbstractApplicationContext.java:538) ~[spring-context-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.boot.context.embedded.EmbeddedWebApplicationContext.refresh(EmbeddedWebApplicationContext.java:118) ~[spring-boot-1.3.2.RELEASE.jar:1.3.2.RELEASE]
	at org.springframework.boot.SpringApplication.refresh(SpringApplication.java:766) ~[spring-boot-1.3.2.RELEASE.jar:1.3.2.RELEASE]
	at org.springframework.boot.SpringApplication.createAndRefreshContext(SpringApplication.java:361) ~[spring-boot-1.3.2.RELEASE.jar:1.3.2.RELEASE]
	at org.springframework.boot.SpringApplication.run(SpringApplication.java:307) ~[spring-boot-1.3.2.RELEASE.jar:1.3.2.RELEASE]
	at org.springframework.boot.context.web.SpringBootServletInitializer.run(SpringBootServletInitializer.java:149) ~[spring-boot-1.3.2.RELEASE.jar:1.3.2.RELEASE]
	at org.springframework.boot.context.web.SpringBootServletInitializer.createRootApplicationContext(SpringBootServletInitializer.java:129) ~[spring-boot-1.3.2.RELEASE.jar:1.3.2.RELEASE]
	at org.springframework.boot.context.web.SpringBootServletInitializer.onStartup(SpringBootServletInitializer.java:85) ~[spring-boot-1.3.2.RELEASE.jar:1.3.2.RELEASE]
	at org.springframework.web.SpringServletContainerInitializer.onStartup(SpringServletContainerInitializer.java:175) ~[spring-web-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.apache.catalina.core.StandardContext.startInternal(StandardContext.java:5623) ~[catalina.jar:7.0.72]
	at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:145) [catalina.jar:7.0.72]
	... 6 common frames omitted
Caused by: org.springframework.beans.factory.BeanCreationException: Could not autowire field: private com.mimidai.cms.service.loan.LoanService com.mimidai.cms.config.ScheduledTasks.loanService; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'loanService': Injection of autowired dependencies failed; nested exception is org.springframework.beans.factory.BeanCreationException: Could not autowire field: private com.mimidai.cms.service.loan.RepayService com.mimidai.cms.service.loan.LoanService.repayService; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'repayService': Injection of autowired dependencies failed; nested exception is org.springframework.beans.factory.BeanCreationException: Could not autowire field: private com.mimidai.cms.service.loan.LoanApplyService com.mimidai.cms.service.loan.RepayService.loanApplyService; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'loanApplyService': Injection of autowired dependencies failed; nested exception is org.springframework.beans.factory.BeanCreationException: Could not autowire field: private com.mimidai.cms.service.loan.LoanApplyWebService com.mimidai.cms.service.loan.LoanApplyService.loanApplyWebService; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'loanApplyWebService': Injection of autowired dependencies failed; nested exception is org.springframework.beans.factory.BeanCreationException: Could not autowire field: private com.mimidai.common.utils.UserScoreRuleRunner com.mimidai.cms.service.loan.LoanApplyWebService.userScoreRuleRunner; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'userScoreRuleRunner': Injection of autowired dependencies failed; nested exception is org.springframework.beans.factory.BeanCreationException: Could not autowire field: private org.kie.api.runtime.KieSession com.mimidai.common.utils.UserScoreRuleRunner.kieSessionScore; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'kieSessionScore' defined in class path resource [com/mimidai/common/utils/UserScoreRuleRunner.class]: Bean instantiation via factory method failed; nested exception is org.springframework.beans.BeanInstantiationException: Failed to instantiate [org.kie.api.runtime.KieSession]: Circular reference involving containing bean 'userScoreRuleRunner' - consider declaring the factory method as static for independence from its containing instance. Factory method 'kieSessionScore' threw exception; nested exception is java.lang.NoSuchFieldError: SOLVER
	at org.springframework.beans.factory.annotation.AutowiredAnnotationBeanPostProcessor$AutowiredFieldElement.inject(AutowiredAnnotationBeanPostProcessor.java:573) ~[spring-beans-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.beans.factory.annotation.InjectionMetadata.inject(InjectionMetadata.java:88) ~[spring-beans-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.beans.factory.annotation.AutowiredAnnotationBeanPostProcessor.postProcessPropertyValues(AutowiredAnnotationBeanPostProcessor.java:331) ~[spring-beans-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	... 26 common frames omitted
```

#####2.pom.xml配置：
```
<dependency>
	<groupId>org.kie.server</groupId>
	<artifactId>kie-server-api</artifactId>
	<version>6.4.0.Final</version>
</dependency>
<dependency>
	<groupId>org.kie.server</groupId>
	<artifactId>kie-server-client</artifactId>
	<version>6.4.0.Final</version>
</dependency>
```
tomcat启动报错同上。

##### 3.pom.xml配置：
```
<dependency>
	<groupId>org.kie.server</groupId>
	<artifactId>kie-server-api</artifactId>
	<version>6.3.0.Final</version>
</dependency>
<dependency>
	<groupId>org.kie.server</groupId>
	<artifactId>kie-server-client</artifactId>
	<version>6.3.0.Final</version>
</dependency>
```

tomcat启动成功，但在执行这条语句RuleServicesClient rules = client.getServicesClient(RuleServicesClient.class);的时候报错：
```
org.kie.server.client.KieServicesException: Server that this client is connected to has no capabilities to handle RuleServicesClient
	at org.kie.server.client.impl.KieServicesClientImpl.getServicesClient(KieServicesClientImpl.java:120) ~[kie-server-client-6.3.0.Final.jar:6.3.0.Final]
	at com.mimidai.cms.service.drools.ExecuteDroolsService.updateCustomerScore(ExecuteDroolsService.java:41) ~[classes/:na]
	at com.mimidai.cms.service.drools.ExecuteDroolsService$$FastClassBySpringCGLIB$$b3ee8e1f.invoke(<generated>) ~[classes/:na]
	at org.springframework.cglib.proxy.MethodProxy.invoke(MethodProxy.java:204) ~[spring-core-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.aop.framework.CglibAopProxy$CglibMethodInvocation.invokeJoinpoint(CglibAopProxy.java:720) ~[spring-aop-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.aop.framework.ReflectiveMethodInvocation.proceed(ReflectiveMethodInvocation.java:157) ~[spring-aop-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at org.springframework.aop.aspectj.MethodInvocationProceedingJoinPoint.proceed(MethodInvocationProceedingJoinPoint.java:85) ~[spring-aop-4.2.4.RELEASE.jar:4.2.4.RELEASE]
	at com.mimidai.cms.config.SysLogger.serviceLog(SysLogger.java:58) ~[classes/:na]
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method) ~[na:1.8.0_111]
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62) ~[na:1.8.0_111]
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43) ~[na:1.8.0_111]
	at java.lang.reflect.Method.invoke(Method.java:498) ~[na:1.8.0_111]
```

##### 4.pom.xml配置（参考：[KIE Server: Extend KIE Server client with new capabilities](http://mswiderski.blogspot.jp/2015/12/kie-server-extend-kie-server-client.html)）：
```
<dependency>
	<groupId>org.kie.server</groupId>
	<artifactId>kie-server-api</artifactId>
	<version>6.4.0-SNAPSHOT</version>
</dependency>
<dependency>
	<groupId>org.kie.server</groupId>
	<artifactId>kie-server-client</artifactId>
	<version>6.4.0-SNAPSHOT</version>
</dependency>
```
发现maven下载不了这两个jar包。

##### 5.pom.xml version用6.3.0.Final，RuleServicesClient改成RulesMinaServicesClient：
RulesMinaServicesClient解析不了

##### 6.pom.xml version用6.5.0.Final，查看错误日志（见上面），发现循环依赖：
```
Circular reference involving containing bean
```
查看pom.xml文件发现这些的版本比较低：
```
<dependency>
	<groupId>org.kie</groupId>
	<artifactId>kie-api</artifactId>
	<version>6.3.0.Final</version>
</dependency>
<dependency>
	<groupId>org.kie</groupId>
	<artifactId>kie-internal</artifactId>
	<version>6.3.0.Final</version>
</dependency>
<dependency>
	<groupId>org.drools</groupId>
	<artifactId>drools-core</artifactId>
	<version>6.3.0.Final</version>
</dependency>
<dependency>
	<groupId>org.drools</groupId>
	<artifactId>drools-jsr94</artifactId>
	<version>6.3.0.Final</version>
</dependency>
```
把版本都改成6.5.0.Final，再启tomcat就好了。
