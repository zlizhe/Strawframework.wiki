![Strawframework](https://web.zlizhe.com/sflogo.png)

# Strawframework Version 3.x

*选择右边的菜单查看子主题*

## 开始

### 开发环境

PHP Version 7.2 或以上

Mysql 5.5 或以上

Mongodb 3/4 或以上

Nginx 1.2 或以上

### 框架结构

```
Strawframework # 框架主体
    ├── Base # 基类
    │   ├── Cache.php # 缓存基类
    │   ├── Container.php # 容器类
    │   ├── Controller.php # 控制器基类
    │   ├── DataViewObject.php # Dvo 基类
    │   ├── Error.php # 错误异常 基类
    │   ├── Logic.php # Logic 基类
    │   ├── Log.php # 日志基类
    │   ├── Model.php # Model 基类
    │   ├── RequestObject.php # Ro 基类
    │   ├── Result.php # 返回结果 基类
    │   ├── Service.php # Service 基类
    │   └── View.php # 视图基类
    ├── Cache # 缓存操作类
    │   ├── Redis.php # Redis 基类
    │   └── File.php # File 基类
    ├── Common # 公共类框架用
    │   ├── Code.php # 返回值
    │   ├── Funs.php # 框架用方法
    │   ├── Main.php # 启动类
    │   └── Valid.php # 验证类
    ├── composer.json
    ├── composer.lock
    ├── Db # 数据库操作类
    │   ├── Mongodb.php
    │   ├── MysqlPDO.php
    │   └── Mysql.php
    ├── dynamicReturnTypeMeta.json # PHPstorm helper 若需要复制该文件至项目根目录安装 Plugin DynamicReturnTypePlugin
    ├── Factory # 工厂类
    │   ├── RequestFactory.php # Ro 工厂
    │   └── ResultFactory.php # Result 工厂 (未启用)
    ├── LICENSE
    ├── Protocol # 接口类
    │   ├── Cache.php # 缓存接口
    │   ├── Db.php # 数据库接口
    │   ├── Lang.php # 语言包接口(未启用)
    │   └── Result.php # 返回接口
    ├── Straw.php # 核心类
    └── vendor # 扩展包
        ├── autoload.php
        └── composer # 第三方包
```

### 项目结构

```
├── Protected # 所有业务相关的代码
│   ├── Common # 公共代码库
│   │   ├── Code.php # 返回值库
│   │   └── Util.php # 公用库
│   ├── Config # 配置文件
│   │   └── development # development 环境的配置
│   │       ├── caches.php
│   │       ├── config.php # 主配置文件
│   │       ├── databases.php
│   │       └── log.php
│   ├── Controller # 控制器
│   │   └── v0 # 按版本或 Module 划分
│   │       └── User.php # 某一个控制器
│   ├── Dvo # Data View Object
│   │   ├── Relation.php # 某一个 Dvo
│   │   └── User.php
│   ├── Error # 错误异常类
│   │   └── User.php # 某一个异常类
│   ├── Lang # 语言包
│   │   └── v0 # 同 Controller 版本或 Module
│   │       └── zh_CN # 语言包的语言(至少要含有配置中的默认语言包语言)
│   │           └── UserError.php # 某一个语言包
│   ├── Logic # Logic 类
│   │   └── User.php
│   ├── Model # Model 类
│   │   └── User.php
│   ├── Ro # Request Object
│   │   └── v0 # 同 Controller 版本或 Module
│   │       └── User.php # 某一个 Ro
│   └── Service # Service 类
│       └── Member.php
├── Public # 资源类可被 Web Service 访问到的文件夹, 可放置静态资源 css / js 等
│   ├── index.php
│   ├── Templates # 放置 HTML 模板
├── Runtime # 缓存文件夹
└── Strawframework # 框架主体
```

> 查看 [示例项目](https://github.com/StrawberryTeam/straw_test) 了解项目如何构建

## 配置

*建立 try_files 规则, 创建环境变量, 加载对应环境配置*

以下是一个示例 nginx 配置, 注释的项目为启用 http2 所需配置

```nginx
server {
    listen 80;
    #HTTP2 Conf
    #listen 443 ssl http2;
    #ssl on;
    #ssl_certificate /PUBLIC_KEY/fullchain.pem;
    #ssl_certificate_key /PRIVATE_KEY/privkey.pem;
    #ssl_ciphers "EECDH+CHACHA20:EECDH+CHACHA20-draft:EECDH+AES128:RSA+AES128:EECDH+AES256:RSA+AES256:EECDH+3DES:RSA+3DES:!MD5";
    #ssl_session_cache shared:SSL:5m;
    #ssl_session_timeout 1h;
    server_name HOST_NAME;
    index index.php;
    root /data/www/PROJECT_NAME/Public;

    #Rewrite
    location / {
        try_files $uri $uri/ /index.php?$uri&$args;
    }

    location ~ \.php {
        try_files $uri =404;
        fastcgi_pass unix:/tmp/php-cgi.sock;
        fastcgi_index index.php;
        fastcgi_split_path_info ^(.+\.php)(.*)$;
        include fastcgi.conf;
        fastcgi_param  APP_ENV development; #当前开发环境
    }
}
```

> Nginx 需要指向 Root 至 PROEJCT_NAME/Public/index.php

> 设定了 *fastcgi_param* 为 **APP_ENV** 表明加载 /Protected/Config/development/ 下的配置

### 主配置 config.php

> 如 APP_ENV 设定为 development, 本配置位于 /Protected/Config/development/config.php

```php
return [
    'site_name' => 'StrawTest',
    //网站主域名
    'site_domain' => 'zlizhe.com',
    //首选语言包 - => _
    'default_lang' => 'zh_CN',
    //传入参数格式
    'input_type' => 'form', //form(urlencoded) | json 2种方式都可以传2进制
    //返回参数格式
    'output_type' => 'json', //json | xml | html | jsonp
    //默认数据库类 即 databases 下的 某一个 key (并不代表数据库类型, 如 2个 mongodb 可以同时写在 databases 下使用不同的 key 名即可)
    'database' => 'mongo',
    //默认缓存类 即 caches 下的某一个 key
    'cache' => 'redis',
    //默认缓存时间 5min = 300
    'cache_expire' => 0,
    //加载其他配置文件
    'ext' => [
        'databases',
        'caches',
        'log'
    ]
];
```

### Databases 配置

扩展配置 databases 将加载 /Protected/Config/development/databases.php

```php
return [
    //mongo (这里 mongo 仅是一个自定义代号, 不会对数据库类型做出定义)
    'mongo' => [
        'DB_TYPE' => 'mongodb', //数据库类型
        'DB_HOST' => '127.0.0.1', //读写分离多台逗号分割,　第一台为主写其他读 127.0.0.1,127.0.0.2,127.0.0.3
        'DB_USER' => '', //数据库用户 
        'DB_PWD'  => '', //密码
        'WRITE_MASTER' => false, //读写分离
        'DB_PREFIX' => '', //通用表前缀
        'DB_NAME' => 'kiwi_pro', //数据库名
        'DB_PORT' => 27017 //端口
    ],

    //mysql example
    'mysql' => [
        'DB_TYPE' => 'mysql', //数据库类型
        'DB_HOST' => '127.0.0.1', //读写分离多台逗号分割,　第一台为主写其他读 127.0.0.1,127.0.0.2,127.0.0.3
        'DB_USER' => 'root', //数据库用户 
        'DB_PWD'  => '123456', //密码
        'WRITE_MASTER' => false, //读写分离
        'DB_PREFIX' => '', //通用表前缀
        'DB_NAME' => '', //数据库名
        'DB_PORT' => 3306 //端口
    ],
];
```


### 获取配置

```php
Straw::$config
```

> 返回一个含有所有配置的数组


## 常量

|常量名|说明
|-|-
|CONTROOLER_NAME|获取当前控制器名称
|ACTION_NAME|获取当前方法名
|VERSION_NAME|获取当前VERSION|MODULE
|$_ENV['APP_ENV']|获取当前环境,默认为 PRODUCTION
|APP_DEBUG|True 调用模式不生成缓存(手动指定的Redis缓存除外) False 生产环境模式
|DEFAULT_DB|当前配置默认的数据库项目(未设定为空)
|DEFAULT_CACHE|当前配置默认的缓存项目(未设定为空)
|DEFAULT_CACHEEXPIRE|当前配置默认的缓存时间Second(未设定为空)
|SYS_LANG|当前系统语言
|DEFAULT_LANG|当前配置默认的语言
|PROTECTED_PATH|当前业务代码路径
|LIBRARY_PATH|框架代码路径
|PUBLIC_PATH|静态资源路径
|TEMPLATES_PATH|模板路径
|RUNTIME_PATH|生成缓存路径

## 内置方法

```php
Funs::getInstance()->FunName();
```

> 方法定义于 /Strawframework/Common/Funs.php

## 快速直达链接

> 查看右侧菜单浏览全部内容 👉

|&nbsp;|&nbsp;|&nbsp;|&nbsp;
|-|-|-|-
|[URL访问](V3-Router-Controller#Request-Router)|[必填项检查](V3-Router-Controller#Required)|[获取传入值](V3-Router-Controller#获取传入值-Ro)|[获取所有传入值](V3-Request-Object#获取-Ro-子类的所有属性-(所有传入字段值))
|[Ro配置](V3-Request-Object#属性与传入字段)|[数据类型转换](V3-Request-Object#手动类型转换)|[Service/Logic配置](V3-Service-Logic#申明)|[Service调用](V3-Service-Logic#Service-调用)
|[Logic调用](V3-Service-Logic#Logic-调用)|[Dvo配置](V3-Data-View-Object#属性与传入字段)|[Ro复制至Dvo](V3-Service-Logic#从-Ro-复制)|[Dvo别名](V3-Service-Logic#设置别名)
|[输出数据](V3-Output#输出)|[输出Code](V3-Output#常用-Code)|[Error](V3-Output#Error)|[语言配置](V3-Language#语言配置)