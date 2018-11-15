# 部署 AGA Module

> AGA Module 是针对服务运行的, 每同服务需要分别部署

## 检查本服务中是否已经部署 AGA Module

检查文件 agamodule.php 是否存在于本服务器根目录 protected/controllers/agamodule.php 如果存在则跳至 [开始使用 AGA Module 生成新的 API 模块]

## 部署新的 AGA Module

复制本服务根目录 strawframework/tmp/AGModule_source/AGAModule 下的所有文件 （protected, public 2个文件夹） 至 本服务根目录, 即相当于 AGAModule 目录的 ../../../ 

## 开始使用 AGA Module 生成新的 API 模块

>AG Module 下的所有模块 必须在 public/index.php APP_DEBUG 参数为 true 并且在开发环境中才能打开


* 打开 AGA Module 模块, 访问 本服务域名/agamodule, 如 http://school-api.xwg.cc/agamodule
* API 名称 如果需要创建新的模块于本服务 填写该栏位
>如我们需要创建 userController 模块API来执行与 user相关的逻辑, 此栏位填写 user 即可

* 数据库配置名 与 相关数据表名称 当我们使用 Mysql 数据库并且需要创建对应表的 Model相关逻辑 填写这些栏位

> 这里是一个示例配置文件 protected/config/config.php

```
return [
    'db' => [
        //mysql db
        'winterspring' => [
            'DB_TYPE' => 'mysql',
            'DB_HOST' => '127.0.0.1',
            'DB_USER' => 'root',
            'DB_PWD'  => '',
            'DB_PREFIX' => '',
            'DB_NAME' => 'ws_passport',
            'DB_PORT' => 3306,
            'DB_CHARSET' => 'UTF8',
        ],
    ],
    //省略了与数据库无关的配置
    'config' => [
        //default database
        'database' => 'winterspring',
    ]
]
```


> 创建 Model 之前我们首先要配置好 config 中有关数据库相关的配置 并保证 DB_TYPE => mysql, config => database 是我们的数据库配置 key 

这里我们需要在 名为 “ws_passport” 的数据库下创建 名为 “user” 数据表来存储用户数据, “group” 数据表来存储用户组数据

1. 创建 “user” “group” 表 于 ws_passport 数据库 并创建好需要使用的字段名类型与索引
2. 数据库配置名 由于我们的 ws_passport 配置 key 为默认的 winterspring 这里无需更改
3. 相关数据表名称 由于我们需要为 “user” 与 “group” 分别创建 Model 类, 这里填写 user,group 即可完成配置


* 建议相关联的 Controller 类 “API 名称” 与 Model “相关数据表名称” 同时生成
* “API 名称” 与 “相关数据表名称” 可分别分开生成
* 生成完初始化模块文件后, 请修改相关逻辑在使用, 代码中 "@" 符号开头的字符 需要手动替换为可用变量或字符串
