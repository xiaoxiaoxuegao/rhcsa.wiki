linux->rhce学习笔记
第一章：

一：了解：
 1. redhat发行版本 企业版 注重稳定性
 2. redhat7 装服务器上问题少 装电脑上问题多
 3. andriod 是linux 系统  root最终权限
 4. iOS是unix系统  Linux根据unix来的
 5. linux kernel(核心)－》需要大量外围系统软件支持来支持它

二.sell
 1. 人通过shell桥梁接口与kernel进行沟通
    shell是程序 我们用的是bash shell
 2. shell默认提示符［用户@主机 默认目录］普通用户还是管理员用户
                         ［root@localhost~］#   
                         ［student@localhost~]$
 3.默认root被禁止 因为root权限很大 很危险
 4.虚拟控制台：保留终端概念，可以同一时刻多个用户使用 分时多用户系统
 5. open terminal(虚拟终端)－》可以同时打开多个平等的互相做的事情不相互影响
 6.光标闪烁－》shell在等待会话
 7.每个终端都有自己的名字
三：命令     
 1. 时间：date
 2.更改密码：

         a. root下更改密码：passwd->new password: 不需要原始密码

          b.普通用户下更改密码：passwd->需要原始密码
 3. 查看终端名：tty 
 4. ls(list):列出文件
 5. 帮助：date —help(获取命令帮助)
 6.查看文本文件内容头部10行 head /etc/passwd     
 7.查看文本文件内容尾部10行tail /etc/passwd
 8.查看文本文件内容尾部2行 tail －n 2/etc/passwd
 9.useradd  －－   列出所有相关命令
 10.wc (word count)做统计 
 11. wc -c /etc/passwd统计字符数
 12. wc -l /etc/passwd 统计 行数
 13. whoami我是谁
 14.whatis ls    ls是什么
 15. history 列出历史命令 有编号行数
 16. 引用编号 ！＋编号(调用该编号命令)  或！＋ls(调用最近一次)
 17.上下键盘可以翻历史纪录
 18.pwa (print work a)打印当前所在目录
 19.cd ( change directiory )改变路径
 20.ls ..列出上层目录
 21.cd .当前目录本身
 22.cd..访问上层目录
四：命令快捷键：
  1.按一下tab键会补齐命令（文件）
  2.按两下tab键 会自动提示已知的可能的命令
          例如：passw tab会自动补全passwd
          pas  tab tab 列出passwd paste pasuspender         
  3.上箭头键和 esc+.会迅速引用上次引用的选项
  4.ctrl+A(head)可以把光标移动到前面
  5. ctrl+E(end)可以把光标移动到前面
  6.ctrl+k删除光标到末尾
  7.ctrl+u删除光标到开头的
  8. ctrl+左右键会一段一段跳
五：windows与linux区别：
  1.linux图形界面只是程序死机了可以重启具有可替代性，可以安装自己喜欢的图形界面也可以没有图形界面
  2.文件夹和目录与windows区别很大
六：目录：
    跟目录 ／
    默认目录 bin(放程序)  
    boot(系统启动kerner文件) 
    dev(device设备文件)  
    etc(主要配置文件目录) 
    home(用户的家目录) 
    root(root用户本身)  
    run(保留系统当前运行状态的临时信息) 
    sbin(能够更改系统的一些命令（系统配置和设置，管理员可以用的) 
    tmp(临时文件) 
    usr(放置用户特定文件) 
    var(杂像）
七：路径：
 1. 绝对路径(一定是以/开头的)：唯一的，任何情况这个文件都能找到，从头开始索引／打头（好处：永远不会错误）
 2.相对路径：相对于当前的位置看 例如在home文件夹里（好处：可以省略很多东西，文件移动了也能找到 ）




