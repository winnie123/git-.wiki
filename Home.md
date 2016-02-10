# Git 使用简介

## Windows
## IOS
### 安装
### 基本操作
1. 创建ssh
* $ssh-keygen -trsa
* 选择创建目标地址
* 测试ssh:$ssh git@github.com

2. 个人设置
* $git config --global user.name 'your account's username'
* $git config --global user.email 'your account's email'
* $git config --global user.password 'your account's password'

3. clone远程库
* $git clone [github address]

4. 进入文件目录
* $cd [file address]

5. pull 最新内容
* $git pull

6. add 添加变更内容
* $git add * 添加所有文件
* $git add [file nameA,file nameB] 添加指定文件

7. commit 提交到本地库
* $git commit -m '[message]' 提交到本地库并添加注释
* $git commit -amend 合并提交到原有的commit中

8. push 提交到远程库
* $git push origin [master|分支] 提交到远程库到指定分支，可以是master或其他分支

## Git基本使用规范流程
* http://blog.jobbole.com/88955/

## Git版本控制与工作流
* http://blog.jobbole.com/87410/