# Git 使用简介

## Windows
## IOS
### 安装
### 基本操作
创建ssh
* $ssh-keygen -trsa
* 选择创建目标地址
* 测试ssh:$ssh git@github.com

个人设置
* $git config --global user.name 'your account's username'
* $git config --global user.email 'your account's email'
* $git config --global user.password 'your account's password'

克隆远程库
* $git clone [github address]

进入文件目录
* $cd [file address]

获取最新内容
* $git pull

添加变更内容
* $git add * 添加所有文件
* $git add [file nameA,file nameB] 添加指定文件

提交到本地库
* $git commit -m '[message]' 提交到本地库并添加注释
* $git commit -amend 合并提交到原有的commit中

提交到远程库
* $git push origin [master|分支] 提交到远程库到指定分支，可以是master或其他分支

### 分支管理
创建分支
* $git checkout -b [分支] 创建分支

切换分支
* $git checkout [分支] 切换分支

Code Review
* 在github上设置pull request

## Git基本使用规范流程
* http://blog.jobbole.com/88955/

## Git版本控制与工作流
* http://blog.jobbole.com/87410/