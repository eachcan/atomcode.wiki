目录结构
=========

这个正常用过的，一般都会。

总共需要有三套目录： 框架的目录， 你自己的程序目录，你的入口文件和图片之前Web资源目录。分别如下：

    | atomcode
    | app		# 这个名字无所谓
    | public	# 这个名字更无所谓，但是 Web 服务器一定要访问到

`atomcode` `appp` 放在任意目录即可。所有这个级别的目录可以随便命名。

### Web 服务器
为了使用像 http://www.example.com/user/login 这样的访问方法，可以为 Apache 或 nginx 加一个 rewrite：

### Apache

    RewriteEngine on
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^(.*)$ index.php?_url=/$1 [QSA,L]


### nignx
```
if (!-e $request_filename){
	rewrite ^/(.*)$ /index.php?_url=/$1 last;
}
```

### 入口文件
然后再看一下入口文件(public/index.php)怎么写？

``` php
<?php
define('WWW_PATH', __DIR__); # 这个没什么，自己用着方便
define('APP_PATH', realpath(__DIR__ . "/../app")); # 这个很重要，表示放你写的代码的地方
define('CURRENT_TIME', time()); # 这个也就用着方便
// 以下要设置环境了，环境的名字，即是要搜索配置文件所在的目录名，比如下面开发环境时，我们的配置应当放在： APP_PATH . "config/development/" 目录下，如果不存在则去 APP_PATH . "/config/" 目录下搜索。
if (file_exists(WWW_PATH . '/../../.dev')) {
	define('ENVIRONMENT', 'development');
} elseif (file_exists(WWW_PATH . '/../../.test')) {
	define('ENVIRONMENT', 'testing');
} else {
	define('ENVIRONMENT', 'production');
}
// 非常重要，如果有命令行的话，没有的话就不重要了。
chdir(WWW_PATH);
// 不用说，太重要了。框架核心
include './../atomcode/core.php';
// 这个是自己加了个配置，其实也可以什么时候用什么时候加，因为用的地方多，也可以提前加
AtomCode::addConfig("database");
// 这个是自己写的类，注册后，就可以放里面自动加载了
AtomCode::registerAutoloadDir(APP_PATH . '/helpers');
// 上面的事都干完了，就可以结束了，这一个就是结束配置，开始执行
AtomCode::start();
```

### 配置文件
再看看配置文件怎么写，我现在写的，是必须要配的，自己也可以单独来点配置，供程序来使用。

以下存在 app/config/config.php 里这个文件系统会自动加载。当然如果有环境对应的子目录时，会加载目录里的同名文件：

``` php
<?php
$config['log'] = true; # 是否会记日志
$config['logdir'] = APP_PATH . '/logs'; # 要记的话记到哪儿

$config['route']['default_controller'] = "index"; # route 部分太简单不说了
$config['route']['default_action'] = "index";
$config['route']['default_module'] = "";
$config['route']['url_param'] = "_url"; # 这个影响 rewrite 时的配置而已，按我的来吧

$config['view']['dir'] = APP_PATH . '/view'; # 呵呵
$config['view']['ext'] = '.phtml'; # 呵呵

$config['session']['key'] = "sid";
$config['session']['db'] = "default"; # 要不设置这个，就不用数据库存了。暂时没有别的选择，要么系统的，要么数据库的。
```

再写一个数据库的，因为是内置的，格式不能乱：
``` php
<?php
# 用解释吗？ 当然 default 那个必须要有，你还可以起其他名，需要在模型里指定
$config['db']['default']['hostname'] = '127.0.0.1';
$config['db']['default']['username'] = 'root';
$config['db']['default']['password'] = 'eachcan';
$config['db']['default']['database'] = 'account';
$config['db']['default']['dbprefix'] = 'tbl_';
$config['db']['default']['char_set'] = 'utf8';
$config['db']['default']['port'] = '3306';
```

好了，应该是配置完了。开始搞吧。

### 命令行模式

``` bash
php index.php controller/action key=val param
```

这里的 `controller/action` 位置必须在这里，会直接调用到相应位置  `key` `val` 可以在 `$_GET` 中获得， 当然 `param` 也可以在 `$_GET` 中获得，只是值为空字符串


