### 首先来看一篇博客：[SSH原理与运用（一）：远程登录](http://mp.weixin.qq.com/s?__biz=MzAxODI5ODMwOA==&mid=2666539919&idx=1&sn=2634e3bd0c47db7b9ae200cd29215d40&chksm=80dcef24b7ab66320196fda7986c2b9e4ba9bbfa15ec395ad83dd169fb337d80631fbe985399&mpshare=1&scene=22&srcid=1109wYcpPBGMvYFflPNB5xjB#rd)

#### mac没有ssh-copy-id命令

#### 如果本机没有生成密钥对，则用命令生成一下：
```
ssh-keygen -t rsa
```

#### 上传的方式有很多，不一定要用ssh-copy-id：
```
* 第一种rsync
rsync -av ~/.ssh/id_rsa.pub username@remoteMachine:~/.ssh/authorized_keys
* 第二种scp
scp ~/.ssh/id_rsa.pub username@remoteMachine:~/.ssh/authorized_keys
* 第三种ssh-copy-id
ssh-copy-id -i ~/.ssh/id_rsa.pub username@remoteMachine
```

#### 如果服务器已经有了authorized_keys文件，那么你就要把id_rsa.pub追加到authorized_keys中了
```
cat id_rsa.pub >> authorized_keys
```