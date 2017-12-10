* **常用的一些git命令**
```
$ git status     //该命令让我们时刻掌握仓库当前的状态

$ git status --help     //查看git status的帮助

$ git diff     //查看修改，ctrl+B/F上下滑动，q 退出

$ git diff HEAD -- 'filename'     //查看版本库里面最新版本和工作区的区别

$ git fetch     //下载远程仓库的内容，不做任何的合并

$ git fetch origin master     //从远端的origin分支下载远程仓库的内容

$ git merge origin/master

$ git merge dev     //合并dev分支的代码到master分支

$ git mergetool     //打开代码冲突对比工具

$ git pull

$ git add .     //把文件修改添加都暂存区stage

$ git commit -m '代码的相关说明description'     //把暂存区的所有内容提交到当前分支

$ git log     //查看commit的历史记录

$ git log --graph --pretty=oneline --abbrev-commit     //查看分支的合并情况

$ git log --pretty-oneline     //嫌输出信息太多，一行显示一条记录

$ git cherry-pick '版本号commit id'

$ git push

$ git reset --hard HEAD^     //回退上一个版本，--hard参数表示

$ git reset --hard 'commit id'      
$ git push -f origin zhangwei    //强行回退，跟git reset —hard ‘commit id’命令一起用
其他的没有回滚的本地也得会滚，或者删除项目重新下载代码

$ git reset HEAD 'filename'     //如果做了add操作，把缓存区的修改撤销掉，重新放回工作区

$ git checkout -- 'filename'     //丢弃工作区的修改，本地误删了也可以用这个命令找回

$ git reflog     //该命令用来记录你的每一次命令，并提供commit id给你（当你用了git reset --hard HEAD^回退到上一个版本找不到现在这个版本的commit id的时候，可以用这个命令找回）

$ git reset --hard origin/master     //覆盖更新，把HEAD指向刚刚下载的版本

$  git   rebase         //合代码把自己的放在别人的版本之后(该冲突还是会冲突)

$ git checkout -b dev     //创建新的分支dev

$ git branch -d dev     //删除本地dev分支
$ git branch -D feature     //当修改了新的分支时，强行删除不想要的分支
$ git push --delete origin dev    //删除原称dev分支

$ git branch     //查看本地分支

$ git remote     //查看远程仓库

$ git remote -v     //显示远程仓库更详细的信息

$ git branch -r     //查看远程分支

$ git branch -a     //查看所有分支

$ git branch --set-upstream master origin/master    //设置本地分支和远程分支的映射

$ git push origin zhangwei    //在远程创建zhangwei分支

$ git remote -v     //查看远程分支，显示更详细的信息

$ git remote -vv     //查看远程分支，显示本地分支对应的远程分支

$ git checkout master     //切换到master分支

$ git stash     //把本地保存到缓冲区，git pull后，再从缓冲区放出 git stash pop（当有紧急bug要修复，当前工作一时又完成不了时，储藏起当前的工作现场）

$ git stash list     //查看刚才的工作现场

$ git stash pop     //恢复工作现场，从缓冲区栈中弹出代码

$ git config --global alias.co checkout     //配置checkout的别名是co 

$ git log --oneline --graph --decorate    //一个仓库的直线提交图标
$ git log --oneline --stat    //显示每次提交的文件
```
   
   

* **查看/设置username和email:**   
```
// 查看   
$ git config user.name     #查看username:(zhangwei)   
$ git config user.email     #查看email:(zhangwei@daba.cn)   
// 设置   
$ git config --global user.name "zhangwei"   
$ git config --global user.email "928241517@qq.com"   
```
   
   
* **提交部分代码：**   
```
$ git add cms/src/main/java/com/mimidai/cms/service/loan/LoanApplyService.java
$ git status
$ git stash -u -k
$ git status
$ git commit -m 'commit massege'
$ git push
$ git status
$ git stash pop
$ git log --online --stat
```
   
   
* **bug分支：**   
```
$ git stash
$ git checkout master
$ git checkout -b bug_001
$ git add <filename>
$ git commit -m “resole bug”
$ git checkout master
$ git merge -no-ff-m “merged resole bug” bug_001
$ git branch -d bug_001  //-D 强制删除
$ git checkout dev
$ git stash list
$ git stash pop
```
   
   
* **.gitignore规则不生效的解决办法**   
把某些目录或文件加入忽略规则，按照上述方法定义后发现并未生效，原因是.gitignore只能忽略那些原来没有被追踪的文件，如果某些文件已经被纳入了版本管理中，则修改.gitignore是无效的。那么解决方法就是先把本地缓存删除（改变成未被追踪状态），然后再提交：   
```
$ git rm -r --cached .

$ git add .

$ git commit -m 'update .gitignore’
```
   
   
* **本地项目推到远程仓库**   
```
$ git init  //创建版本库

$ git remote add origin git@github.com:zhangwei22/projectname.git        //先在github新建projectname仓库，然后本地运行这个命令关联远程仓库

$ git push --set-upstream origin master  //-u把本地和远程关联起来(git push它会提示你用这个命令关联)
```
   