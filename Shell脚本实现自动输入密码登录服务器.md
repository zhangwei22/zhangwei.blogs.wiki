## Shell脚本实现自动输入密码登录服务器
1. 背景   
mac使用ssh远程连接服务器没有保存密码的功能，公司为了安全起见，不再让直接连接服务器，必须先登录跳板机，再通过跳板机登录测试服务器.....每次要输两次密码，好麻烦的说。为了不这么麻烦，在网上搜了一下如何使用脚本直接登录   

2. 脚本   
```
//首先MAC要安装expect( brew install expect),然后，编写下面的脚本文件保存.注意脚本首行引用的是expect而不是bash
#!/usr/bin/expect -f
#设置超时时间
set timeout 3
#这里设置了跳板机的密码
set password "你的跳板机密码"
#连接跳板机
spawn ssh 用户名@跳板机IP

#如果返回的内容包含*yes/no*,发送yes
expect "*yes/no*" {send "yes\n"}
#如果返回的内容包含"*password*",发送你设置的密码+\r(PS.这里的\r一定要加，是回车操作的意思。。。在网上搜了好多没有说明，一直以为是换行，没有加这个，结果一直执行不成功)
expect "*password:*" {send "$password\r;"}
#登录跳板机成功，如果返回的内容包含"*你的跳板机的名称*",发送连接测试机的命令
expect "*能匹配跳板机名称的字符串*" {send "ssh 测试服务器的用户名@测试服务的IP\r";}
#同上面一样。。。注意interact是留在测试机上，给用户控制权限，如果不写会直接退出
expect "*password:*" {send "你的密码\r";interact}
#保存为 login.sh 执行 expect login.sh
#终于不用手输两次密码了.....
```
3. 说明   
Expect是一个用来处理交互的命令。我们可以使用expect完成ftp和scp登陆的时候密码的自动输入。   
#### expect 基础   
##### expect 常用的四个命令：   
spawn 启动新的进程   
expect 从进程接收字符串   
send 用于向进程发送字符串   
interact 允许用户交互   

##### 详细解释：   
spawn命令用来启动新的进程，spawn后的send和expect命令都是和使用spawn打开的进程进行交互。   
send命令接收一个字符串参数，并将该参数发送到进程。   
expect命令和send命令相反，expect通常用来等待一个进程的反馈，我们根据进程的反馈，再发送对应的交互命令。   
interact命令用的其实不是很多，一般情况下使用spawn、send和expect命令就可以很好的完成我们的任务；但在一些特殊场合下还是需要使用interact命令的，interact命令主要用于退出自动化，进入人工交互。比如我们使用spawn、send和expect命令完成了ftp登陆主机，执行下载文件任务，但是我们希望在文件下载结束以后，仍然可以停留在ftp命令行状态，以便手动的执行后续命令，此时使用interact命令就可以很好的完成这个任务。   