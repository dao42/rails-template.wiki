`rails-template` 是一套全栈式的解决方案, 基于它的布署是非常快速, 安全且快速的.

下文基于 `rails-template` 来按关键步骤讲明布署方式.

## 表达惯例

> `#` 开头代表该命令使用 root 权限执行.
>
> `$` 开头代表该命令使用 ruby 用户权限执行.
>
> 从 root 切换至 ruby 用户, 使用 `su - ruby`, `-` 的作用可以确保 ruby 用户的环境变量的正确加载.
>
> 如果命令中有 `xxx`, 请自行替换为自己的项目名称.

# 基本

## 获取 root 用户

本地执行

```bash
(本地命令)
$ ssh root@yourserverip
```

输入密码确保登录成功.

## 准备工作

更新源, 并安装必需的用户.

```bash
# apt-get update
```

```bash
# apt-get install -y git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev imagemagick
```

## 创建新用户 ruby

```bash
# adduser ruby ( 不要使用 useradd )
```
随便输入一个复杂密码即可, 因为后续我们只使用 ruby 用户的 sshkey 登录方式.

## 在 ruby 用户下安装 rbenv + ruby 环境

```bash
# su - ruby
```

第一步, 安装 rbenv ( https://github.com/rbenv/rbenv )

以下是关键安装步骤

```bash
$ git clone https://github.com/rbenv/rbenv.git ~/.rbenv
$ git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
$ git clone https://github.com/andorchen/rbenv-china-mirror.git ~/.rbenv/plugins/rbenv-china-mirror`( 可选, 将下载切换至 ruby.taobao.org 速度会超快 )
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
$ echo 'source ~/.bashrc' >> ~/.bash_profile
$ source ~/.bash_profile
$ rbenv install 2.3.1
$ rbenv global 2.3.1
$ rbenv rehash
```

第二步,安装 rails 依赖 `gem` 和 `bundler`

```bash
$ gem sources --add https://gems.ruby-china.org/ --remove https://rubygems.org/ ( 可选 )
$ echo "gem: --no-document" > ~/.gemrc ( 可选 )
$ gem update --system
```

```bash
$ gem install bundler
$ bundle config mirror.https://rubygems.org https://gems.ruby-china.org ( 可选 )
```

## mina & setup

准备发布目录

```bash
# mkdir -p /data/www/
# chown ruby:ruby /data/www
```

准备无密码登录

```bash
$ ssh-keygen
$ vi ~/.ssh/authorized_keys ( 然后复制本机的 id_rsa.pub 内容写入. )
```

新打开本地终端, 测试是否ok:

```bash
(本地命令)
$ ssh ruby@yourserverip
```

无须密码即可登录, 说明已经配置成功.

准备github clone 权限

```bash
$ cat ~/.ssh/id_rsa.pub
```

将输出复制到 github 仓库的 deploy key 里, 保证发布环境主机能 clone 仓库.

测试方法:

```bash
$ git clone xx.git
```

确保能够克隆代码

准备 postgresql

```bash
# apt-get install -y postgresql libpq-dev
```

postgresql user 设置

( 最简单的一种方式是 将 `/etc/postgresql/9.3/main/pg_hba.conf` 里面的 md5 与 peer 统一改为 trust )

然后重启 postgresql

```bash
# service postgresql restart
```

安装 redis

```bash
# apt-get install redis-server
```

安装 nodejs ( 用来编译 assets 使用 )

```bash
# add-apt-repository ppa:chris-lea/node.js
# apt-get update
# apt-get install nodejs
```

在本地的主机执行: `$ mina setup`

根据提示, 到服务器修改对应的配置 `application.yml` 和 `database.yml`, 可以分别参考 `application.yml.example` 和 `database.yml.example`

```bash
$ vi /data/www/xxx/shared/config/application.yml
$ vi /data/www/xxx/shared/config/database.yml
```

## 开始发布

调整 `config/deploy/production.rb` 的配置后, 可以开始第一次发布了.

发布任务往往第一次会失败, 为了方便调试和追踪, 可以先进行一次冒烟

```bash
(本地)
$ mina first_deploy
```

如果一切顺利, 进入正式发布流程.

```bash
$ mina deploy
```

发布成功后, 开始配置 nginx

> 为了确保 action cable 可以正确工作, 需要 nginx 版本不低于 1.9

nginx 安装与配置

```bash
# add-apt-repository ppa:nginx/stable
# apt-get update
# apt-get install nginx
# nginx -v ( > 1.9 )
# cp /data/www/xxx/current/config/nginx.conf.example /etc/nginx/conf.d/xxx.conf
```
调整里面的 server_name 指向自己的域名

```bash
# nginx -s reload
```

在本地浏览器打开 `http://yourserverdomain` 来检查是否发布成功.

#其他最佳实践

## 服务器安全

我们采用 ufw 来作为防火墙, 简单而不失安全.

ufw 配置, 打开 `22`, `80`, `443` 端口

```bash
# ufw allow 22/tcp
# ufw allow 80/tcp
# ufw allow 443/tcp
# ufw enable
```
这样, 可以防止大部分的入侵了.

## ssl 配置

> 待完善

## cdn 配置

> 待完善

## monit 监控

```bash
# apt-get install monit
# cp /data/www/xxx/current/config/monit.conf.example /etc/monit/conf.d/xxx.conf
```

(可选, 集成 slack 通知)


## logrotate 日志分割

`rails-template` 默认集成了日志分割工具, 确保在长期运行过程中日志不会无限增加. 默认的配置逻辑是每天切一份, 保留最近七天的日志.

```bash
# cp /data/www/xxx/current/config/logrotate.conf.example /etc/logrotate.d/xxx
```

测试一下
```bash
# logrotate -f /etc/logrotate.d/xxx
```

如果有安全问题, 请在配置中添加 `su ruby ruby`, 然后重试.

## 异常通知

> 待完善