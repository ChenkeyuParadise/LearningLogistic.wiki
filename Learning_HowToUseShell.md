#### 内容
#### 1） 课程概况
目标：Linux环境介绍及Bash的使用
原因：为什么要在Bash下编程？
* 很多开源的代码都是可以在Linux下使用。
* 特别是C++项目的开发，Mac自带的编译器clang并不支持一些C++语法，需要额外安装gcc、g++编译器。
* 一些自动化的功能可以在Bash下很方便的快速实现,比如自动的定时文件下载及邮件发送。
* 集团的开发环境与线上环境类似。  

##### 引用资料：
* [鸟哥的私房菜之Linux](http://vbird.dic.ksu.edu.tw/)
* [鸟哥的私房菜之Bash](http://vbird.dic.ksu.edu.tw/linux_basic/0320bash.php#bash)  
 * 主要看一些概念性的东西，Bash的本质就是用于沟通程序猿与计算机。  
* [鸟哥的私房菜之vim](http://vbird.dic.ksu.edu.tw/linux_basic/0310vi.php)
* [Shell百科（中文）](http://shellbaike.com/cmd/)   

#### 2) 课程知识点  
* 安装和登录命令:  
 * login、shutdown、halt、reboot、install、mount、umount、chsh、`exit`、`ssh`、last;  
* `文件处理命令`:   
 * file、`mkdir`、`grep`、dd、`find`、`mv`、`ls`、`diff`、`cat`、`ln`、`cp`、`scp`;  
* 系统管理相关命令:  
 * `df`、`du`、`top`、free、quota、at、lp、adduser、groupadd、`kill`、`crontab`;
* 网络操作命令:
 * `ifconfig`、ip、ping、`netstat`、telnet、ftp、route、rlogin、rcp、finger、`mail`、`wget`、nslookup;
* 系统安全相关命令:
 * passwd、su、umask、chgrp、`chmod`、chown、chattr、`sudo`、`ps`、who；  
* 其它命令:  
 * `tar`、unzip、gunzip、unarj、mtools、man、unendcode、uudecode;  
* 特别有用的命令:  
 * `xargs`、`awk`、`alias`
* .bashrc的一些有用配置 
 
```
//远程查看文件
服务器配置
alias http='python -m SimpleHTTPServer $@'  
客户端配置  
function http() { open /Applications/Google\ Chrome.app http://10.210.1.1:"$@" ;}  


//显示文件带颜色  
alias ls='ls --color=auto'  


//增加回收站功能 一定程度上防止rm删除无法恢复  
alias rm=trash  
trash()  
{
    mv $@ ~/.trash/
}
cleartrash()
{
    read -p "clear sure?[n]" confirm
    echo $confirm
    [ $confirm == 'y' ] || [ $confirm == 'Y' ] && /bin/rm -rf ~/.trash/*
}


//命令的历史记录的相关控制
HISTCONTROL=ignoredups
# 清除重复命令
# HISTCONTROL=erasedups
# 忽略特定命令
HISTIGNORE="[   ]*:ls:ll:cd:vi:pwd:sync:exit:history*"
# 命令历史文件大小10M
HISTFILESIZE=1000000000
# 保存历史命令条数10W
HISTSIZE=1000000
```

#### `总结：以上红色命令为常用命令，需要自己摸索尝试并在实际工作熟悉使用，熟悉Bash+python脚本能优化工作效率。vim下的编程也需要在实际项目中提升。`

#### `作业：选择一张表（不涉及敏感数据），编写定时脚本下载(odpscmd工具)，只保留头20行数据，转换成excel能支持的格式(逗号分分隔符)，发给自己并抄送keyu.cky@alibaba-inc.com`