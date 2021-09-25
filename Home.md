简单的搭建一个邮件服务，是我的一个愿望。欢迎大家一起交流。

### 下载安装

- 二进制安装

```
* 检查环境要求是否已满足
* 解压压缩包。
* 使用命令 cd 进入到刚刚创建的目录。
* 执行命令 ./imail service。
* imail 默认会在端口 1080 启动 HTTP 服务）。
```

安装完成后可继续参照配置与运行。

- 源码安装
imail要求至少使用 Go 1.15 或更高的版本进行编译，具体安装步骤请参考[官方文档](https://golang.org/doc/install)。

```
# 克隆仓库到 "imail" 子目录
git clone --depth 1 https://github.com/midoks/imail.git
# 修改工作目录
cd imail
# 编译主程序，这个步骤会下载所有依赖
go build imail.go
```
### 配置与运行

- [邮件域名配置](https://github.com/midoks/imail/wiki/%E9%82%AE%E4%BB%B6%E5%9F%9F%E5%90%8D%E9%85%8D%E7%BD%AE)

### 相关协议
- (pop3) https://tools.ietf.org/html/rfc1939
- (smtp) https://tools.ietf.org/html/rfc5321
- (imap) https://tools.ietf.org/html/rfc3501


### DEMO
- [smtp](https://github.com/midoks/imail/wiki/SMTP)
- [pop](https://github.com/midoks/imail/wiki/POP3)
- [imap](https://github.com/midoks/imail/wiki/IMAP)