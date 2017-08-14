
一.输入输出重定向

1.输入设备：鼠标键盘

2.输出设备：

显示器屏幕(默认输出设备)＝》无论正确错误都在屏幕上输出

屏幕在目录 /dev下stderr(stand error标准错误输出) stdout (stand out标准正确输出)

3.输出重定向：不希望输出到屏幕上希望写到文件(黑洞)里

a.例如：timedatectl  > ~snow/time1 写入snow的家目录下的time1 文件里，若不存在执行两次自动建立文件，不会在设备上输出

b.用法()

1）命令 > file:(只能走正确的输出) 只能把stdout正确的结果输出到文件里，stderr输出到显示器上＝＝》会覆盖 date > date.rec执行两次会写入第二次内容覆盖第一次

2）命令 2> file:(只能走错误输出) 把stderr错误的结果输出到文件里，stdout输出到显示器上＝＝》会覆盖 date > date.rec执行两次会写入第二次内容覆盖第一次

3）命令 >> file | 命令 2>> file):根据 >>和 2>>判断文件写入结果＝＝》  date >> date.rec 执行两次会把两次内容都写入文件


4）2> /dev/null :把错误的结果送入黑洞

5）& > :无论错对都写入文件里，不输出到显示器上

6）>>file 2>&1:把错误的流转换成正确的流写入文件

c.例如：我要改密码。或者不希望某些垃圾文件的输出：echo “redhat” | passwd — stdin root > /dev/null=>回车＝》无提示了即不会输出

4.显示具体时间命令：红帽7改变date为timedatectl

5.find用法：find 查找范围 －查找参数 具体内容

例：find / -name useradd( /为查找范围；－name为查找参数 useradd为具体内容)