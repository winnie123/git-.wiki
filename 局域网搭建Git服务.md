# 服务器搭建Git服务
## 服务端
### 预安装软件

* CopSSH
* Git

### 搭建Git服务
* 安装Git
* 安装CopSSH
* 复制git/bin 下libiconv-2.dll到/ICW/bin下
* 复制git/libexec/git-core下git.exe,git-receive-pack.exe,git-upload-archive.exe,git-upload-pack.exe到/ICW/bin下
* 创建用户
* 开启所有权限
* 创建Key
* 在~/ICW/home/[UserName]/下新建config文件，添加UserKnownHostsFile ~/.ssh/known_hosts允许所有客户端进行访问
* 在服务的创建项目仓库

### 客户端clone项目
* 安装Git
* git clone [UserName]@[ip]:[E:/Git/res]

### 参考资料
http://blog.csdn.net/marcus_x/article/details/11709461