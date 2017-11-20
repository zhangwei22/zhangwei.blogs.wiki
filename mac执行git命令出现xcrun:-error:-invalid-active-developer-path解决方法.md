mac执行git命令时候出现：   
xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun at: /Library/Developer/CommandLineTools/usr/bin/xcrun   
   
解决方法：   
打开终端输入   
xcode-select --install   
回车后，系统弹出下载xcode，点击确认，下载完成后即可。（实际上不是下载xcode，可能下载xcode有关插件，下载时长约1分钟）   
   
出现这个错误原因猜想可能是因为之前安装过xcode卸载后出现的。   