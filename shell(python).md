# shell学习笔记

## 目录
- [1.shell常用命令](#1shell常用命令)
- [2.如何编写shell脚本](#2如何编写shell脚本)
- [3.shell脚本文件的语法](#3shell脚本文件的语法)

## shell是一个命令行解释器，它可以执行用户输入的命令，并将结果输出到终端。shell脚本是一种用shell语言编写的脚本文件，它可以自动化执行一系列命令，从而提高工作效率。本文将介绍shell的一些常用命令和shell脚本的基本语法。
## 1.shell常用命令
### 1.1 清空命令行
|命令|作用|
|---|---|
|`clear`|清空命令行|
### 1.2 查看当前路径
|命令|作用|
|---|---|
|`pwd`|查看当前路径|
### 1.3 查看当前系统目录
|命令|作用|
|---|---|
|`echo $PATH`|查看当前系统PATH目录|
|`echo $HOME`|查看当前用户的HOME目录|
|`echo $USER`|查看当前用户|
|`echo $SHELL`|查看当前用户的shell|
|`echo $PS1`|查看当前用户的shell提示符|

### 1.4 查看当前系统环境变量
|命令|作用|
|---|---|
|`env`|查看当前系统环境变量|

### 1.5 查看当前系统信息
|命令|作用|
|---|---|
|`uname -a`|查看当前系统信息|

### 1.6 查看当前系统内存信息
|命令|作用|
|---|---|
|`free -h`|查看当前系统内存信息|

## 2.如何编写shell脚本
### 2.1 创建shell脚本文件
shell脚本文件的后缀名为`.sh`，可以使用`touch`命令创建shell脚本文件，例如：
```bash
touch test.sh
```
### 2.2 编写shell脚本文件
使用`vim`命令编辑shell脚本文件，例如：
```bash
vim test.sh
```
shell脚本文件的第一行必须以`#!/bin/bash`开头，表示该脚本使用bash解释器执行。然后可以编写shell命令，例如：
```bash
#!/bin/bash
echo "Hello, World!"
date  // 输出当前日期和时间
whoami  // 输出当前用户 
```
### 2.3 赋予shell脚本执行权限
使用`chmod`命令赋予shell脚本执行权限，例如：
```bash
chmod +x test.sh
```
### 2.4 执行shell脚本文件
使用`./`命令执行shell脚本文件，例如：
```bash
./test.sh
```

### 2.5 shell脚本文件的注释
在shell脚本文件中，使用`#`符号表示注释，例如：
```bash
#!/bin/bash
# 这是一个注释
echo "Hello, World!"  # 这是一个注释
```
### 2.6 shell脚本文件的调试
在shell脚本文件中，可以使用`set -x`命令开启调试模式，例如：
```bash
#!/bin/bash
set -x  # 开启调试模式 
```
### 2.7 shell一些$常用命令
|命令|作用|
|---|---|
|`$0`|当前脚本的名称|
|`$1`|第一个参数|
|`$2`|第二个参数|
|`$#`|参数的个数|
|`$@`|所有参数|
|`$?`|上一个命令的返回值|
|`$$`|当前脚本的进程ID|
|`$!`|上一个后台命令的进程ID|
|`$*`|所有参数，作为一个单词|
## 3. shell脚本文件的语法
### 3.1 shell脚本文件的变量
在shell脚本文件中，可以使用变量来存储数据，例如：
```bash
#!/bin/bash
name="Alice"
echo "Hello, $name!"
```
其中，变量名不区分大小写，变量值可以是字符串、数字或命令的输出。使用变量时，需要在变量名前加上`$`符号。
注意：赋值完成后，变量名和等号之间不能有空格，否则会报错。并且当前shell脚本文件中定义的变量是局部变量，只在当前脚本文件中有效。如果需要在子shell中使用变量，需要使用`export`命令将变量导出为环境变量，例如：
```bash
#!/bin/bash
name="Alice"
export name
bash -c 'echo "Hello, $name!"'
``` 
如果需要在当前shell中使用变量，需要使用`source`命令或`.`命令将脚本文件导入当前shell，例如：
```bash
#!/bin/bash
name="Alice"
source test.sh
# 或者
. test.sh
```
如果你想在下一次使用变量，可以将变量写入到`~/.bashrc`文件中，例如：
```bash
#!/bin/bash
echo 'export name="Alice"' >> ~/.bashrc
```
在.bashrc文件中定义的变量是全局变量，可以在当前shell和子shell中使用。需要注意的是，修改.bashrc文件后，需要重新加载.bashrc文件才能生效，例如：
```bash
#!/bin/bash
source ~/.bashrc
```
你也可以使用`unset`命令删除变量，例如：
```bash
#!/bin/bash
unset name
```
### 3.2 shell脚本文件的条件判断
在shell脚本文件中，可以使用条件判断语句来根据不同的条件执行不同的命令，例如：
```bash
#!/bin/bash
age=18  
if [ $age -ge 18 ]; then
    echo "You are an adult."
else
    echo "You are a minor."
fi
```
你也可以使用`elif`语句来增加条件判断，例如：
```bash
#!/bin/bash
age=18
if [ $age -ge 18 ]; then
    echo "You are an adult."
elif [ $age -ge 13 ]; then
    echo "You are a teenager."
else
    echo "You are a child."
fi
‵‵‵
还可以使用`case`语句来进行多分支判断，例如：
```bash
#!/bin/bash
fruit="apple"
case $fruit in
    "apple")
        echo "This is an apple.";;
    "banana")
        echo "This is a banana.";;
    "cherry")
        echo "This is a cherry.";;
    *)
        echo "Unknown fruit.";;
esac
```
### 3.3 shell脚本文件的循环
在shell脚本文件中，可以使用循环语句来重复执行命令，例如：
```bash
#!/bin/bash
for i in {1..5}; do
    echo "This is loop number $i"
done
```
你也可以使用`while`循环，例如：
```bash
#!/bin/bash
count=1
while [ $count -le 5 ]; do
    echo "This is loop number $count"
    ((count++))
done
```
### 3.4 shell脚本文件的函数
在shell脚本文件中，可以使用函数来封装一段代码，例如：
```bash
#!/bin/bash
function greet() {
    echo "Hello, $1!"
}
greet "Alice"
```
### 3.5 shell脚本文件的数组
在shell脚本文件中，可以使用数组来存储一组数据，例如：
```bash
#!/bin/bash
fruits=("apple" "banana" "cherry")
echo "The first fruit is ${fruits[0]}"
```
### 3.6 shell脚本文件的字符串操作
在shell脚本文件中，可以使用字符串操作来处理字符串，例如：
```bash 
#!/bin/bash
str="Hello, World!"
echo "The length of the string is ${#str}"
echo "The substring is ${str:7:5}"
```
### 3.7 shell脚本文件的文件操作
在shell脚本文件中，可以使用文件操作命令来处理文件，例如：
```bash
#!/bin/bash
# 创建一个文件
touch test.txt
# 写入内容到文件
echo "Hello, World!" > test.txt
# 读取文件内容
cat test.txt
# 删除文件
rm test.txt
``` 
### 3.8 shell脚本文件的输入输出
在shell脚本文件中，可以使用输入输出命令来处理输入输出，例如：
```bash
#!/bin/bash
# 读取用户输入
read -p "Enter your name: " name
echo "Hello, $name!"
```
### 3.9 shell脚本文件的错误处理
在shell脚本文件中，可以使用错误处理命令来处理错误，例如：
```bash
#!/bin/bash
# 检查文件是否存在
if [ -f "test.txt" ]; then
    echo "File exists."
else
    echo "File does not exist."
fi
```
### 3.10 shell脚本文件的调试
在shell脚本文件中，可以使用调试命令来调试脚本，例如：
```bash
#!/bin/bash
# 开启调试模式
set -x
# 关闭调试模式
set +x
```
### 3.11 shell脚本文件的定时任务
在shell脚本文件中，可以使用定时任务命令来定时执行脚本，例如：
```bash
#!/bin/bash
# 每天凌晨1点执行脚本
0 1 * * * /path/to/script.sh
```
### 3.12 shell脚本文件的信号处理
在shell脚本文件中，可以使用信号处理命令来处理信号，例如：
```bash
#!/bin/bash
# 捕获SIGINT信号
trap "echo 'SIGINT received!'; exit" SIGINT
while true; do
    echo "Running..."
    sleep 1
done
``` 
### 3.13 shell脚本文件的日志记录
在shell脚本文件中，可以使用日志记录命令来记录日志，例如：
```bash
#!/bin/bash
# 记录日志到文件
echo "This is a log message." >> script.log
echo "Script executed at $(date)" >> script.log
```
### 3.14 shell脚本文件的网络操作
在shell脚本文件中，可以使用网络操作命令来处理网络请求，例如：
```bash
#!/bin/bash
# 使用curl命令获取网页内容
curl -o webpage.html https://www.example.com
# 使用wget命令下载文件
wget https://www.example.com/file.zip
```
### 3.15 shell脚本文件的数据库操作
在shell脚本文件中，可以使用数据库操作命令来处理数据库，例如：
```bash
#!/bin/bash
# 使用mysql命令连接数据库并执行查询
mysql -u username -p password -e "SELECT * FROM database.table;"
# 使用psql命令连接PostgreSQL数据库并执行查询
psql -U username -d database -c "SELECT * FROM table;"
```
### 3.16 shell脚本文件的邮件发送
在shell脚本文件中，可以使用邮件发送命令来发送邮件，例如：
```bash
#!/bin/bash
# 使用mail命令发送邮件
echo "This is the email body." | mail -s "Email Subject"
```
### 3.17 shell脚本文件的压缩解压
在shell脚本文件中，可以使用压缩解压命令来处理文件，例如：
```bash
#!/bin/bash
# 压缩文件
tar -czvf archive.tar.gz /path/to/directory
# 解压文件
tar -xzvf archive.tar.gz
```
### 3.18 shell脚本文件的权限管理
在shell脚本文件中，可以使用权限管理命令来管理文件权限，例如：
```bash
#!/bin/bash
# 修改文件权限
chmod 755 script.sh
# 修改文件所有者
chown user:group script.sh
```



