## 1. 配置流程网上一大把，分享一个shell脚本
## 2. code
### jenkins配置
```
BUILD_ID=engine
echo "goto execute shell..."
cd /usr/local/workspace/script
bash -x deploy-engine.sh
```
### 脚本文件
```
#!/bin/bash 
echo "starting deploy engine..."
cd /root/.jenkins/workspace/engine
source /etc/profile
mvn clean install -P dev
sleep 30s
if [ $? -eq 0  ];then
	pid=`ps aux|grep "java"|grep "/usr/local/tomcat-8.5.16"|awk '{printf $2}'`
	kill -9 $pid
    sleep 2s
else
    exit 2
fi
echo "remove old package..."
rm -rf /usr/local/tomcat-8.5.16/webapps/ROOT*
echo "cp new package to webapps..."
cp /root/.jenkins/workspace/engine/mi-web/target/mi-engine.war /usr/local/tomcat-8.5.16/webapps/ROOT.war
echo "--------->>>>>>>>"
source /etc/profile
sh /usr/local/tomcat-8.5.16/bin/startup.sh &&
echo "deploying..."
#tail -f /usr/local/tomcat-8.5.16/logs/catalina.out
tail -f /usr/local/tomcat-8.5.16/logs/catalina.out|while read line
do
    a=`echo $line|grep "Server startup in"|wc -l`
    if [ $a -ne 1 ];then
        echo $line
    else
        echo $line
        echo "is end brother"
        aaid=`ps aux|grep "tail"|grep "/usr/local/tomcat-8.5.16/logs/catalina.out"|awk '{printf $2}'`
        kill -9 $aaid
        break
    fi
done

#tid=`ps aux|grep "tail"|grep "/usr/local/tomcat-8.5.16/logs/catalina.out"|awk '{printf $2}'`
#kill -9 $tid
```