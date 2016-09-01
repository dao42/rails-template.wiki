# 基本

## 获取 root 用户

## 准备工作

```bash
# apt-get update
```

```bash
# apt-get install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev
```

## 创建新用户 ruby

```bash
# adduser ruby ( 不要使用 useradd )
```

## 安装 rbenv + ruby 环境在 ruby 用户下

```bash
# su - ruby
```

安装 rbenv ( https://github.com/rbenv/rbenv )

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

安装 rails 依赖:

```bash
$ gem sources --add https://gems.ruby-china.org/ --remove https://rubygems.org/ ( 可选 )
$ echo “gem: --no-document" > ~/.gemrc ( 可选 )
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

新打开终端, 测试是否ok:
```bash
$ ssh ruby@yourserverip
```
无须密码即可登录, 说明已经配置成功.

准备github clone 权限

```bash
$ cat ~/.ssh/id_rsa.pub
```

将输出复制到 github 仓库的 deploy key 里, 保证发布环境主机能 clone 仓库.

```bash
$ git clone xx.git
```
确保测试通过.

准备 postgresql

```bash
# apt-get install postgresql libpq-dev
```

postgresql user 设置

( 最简单的一种方式是 将 `/etc/postgresql/9.3/main/pg_hba.conf` 里面的 md5 与 peer 统一改为 trust )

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

```bash
$ vi /data/www/xxx/shared/config/application.yml
$ vi /data/www/xxx/shared/config/database.yml
```

## 开始发布

```bash
$ mina first_deploy ( 本地执行 )
```

然后尝试正式发布

```bash
$ mina deploy
```

nginx 配置

```bash
# add-apt-repository ppa:nginx/stable
# apt-get update
# apt-get install nginx
# nginx -v ( > 1.9 )
# cp /data/www/xxx/current/config/nginx.conf.example /etc/nginx/conf.d/xxx.conf
```
调整里面的 server_name 指向自己的域名

# 安全

ufw 配置


```bash
# ufw allow 22/tcp
# ufw allow 80/tcp
# ufw allow 443/tcp
# ufw enable
```

# cdn & 未来改进

TODO
