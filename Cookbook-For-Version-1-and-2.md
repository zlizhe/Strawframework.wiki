
_Newest Version 2.0_

Version 0.1 - 1.15 and Version 2.0

***

## 文件结构
``` bash
protected			API逻辑代码文件目录
	 config			本服务的配置文件目录
	 controllers		本服务所有入口文件目录
	 functions.php		本服务常用的方法
	 models		        本服务所有逻辑运算或数据库连接相关的文件目录
public				index.php 及 API日志目录
readme.md			更新说明文档
strawframework		        strawframework 核心文件
```

## 命名规则
* 文件夹名称全部小写，核心文件名称除扩展名 全部小写
* 文件名称中不包含关键字 controller / model
* 文件名称 首字母小写按语义大写如 schoolApi.php 
* 类名称 首字母大写按语义大写Controller结尾 如以上 schoolApi.php 类名应为 SchoolApiController
* 方法名/变量名 首字母小写按语义大写 如 public function getApi()
* 扩展类文件夹名称/文件名称 同以上文件名称规则 namespace vendor

## config 
```php
<?php


return [
    //数据库设置
    'db' => [
        //mysql example
        'winterspring' => [
            //数据库类型 目前可用的 mysql | mongodb | mongo(对应老扩展不建议继续使用)
            'DB_TYPE' => 'mysql',
            'DB_HOST' => '127.0.0.1',
            'DB_USER' => 'root',
            'DB_PWD'  => '',
            //数据表前缀,  model 类也可单独设置单一表前缀
            'DB_PREFIX' => '',
            //数据库名称
            'DB_NAME' => 'winterspring',
            'DB_PORT' => 3306,
            'DB_CHARSET' => 'UTF8',
        ],
        //分布式数据库配置 这里为 4台 mysql 第一台为写数据库 后3台为读数据库
        'winterspring_multi' => [
            'DB_TYPE' => 'mysql',
            'DB_HOST' => '192.168.0.101,192.168.0.102,192.168.0.103,192.168.0.104',
            'DB_USER' => 'root,root,root,root',
            'DB_PWD'  => '123456,123456,123456,123456',
            'DB_PREFIX' => '',
            'DB_NAME' => 'winterspring',
            'DB_PORT' => 3306,
            'DB_CHARSET' => 'UTF8',
        ],
        //mongo example
        'winterspring_mongo' => [
            'DB_TYPE' => 'mongodb',
            'DB_HOST' => '127.0.0.1',
            'DB_USER' => '',
            'DB_PWD'  => '',
            'DB_PREFIX' => '',
            'DB_NAME' => 'winterspring',
            'DB_PORT' => 27017
        ],
    ],

    //cache
    'cache' => [
        //redis cache example
        'winterspring_redis' => [
            'CACHE_TYPE' => 'redis',
            'CACHE_HOST' => '127.0.0.1',
            'CACHE_USER' => '',
            'CACHE_PWD' => '',
            'CACHE_PREFIX' => 'winterspring_',
            'CACHE_PORT' => 6379,
        ],
    ],

    //所有 modules
    'modules' => [
        //主要
        'winterspring' => 'www',
        //账号系统
        'passport' => 'passport',
        //后台管理 core
        'straw' => 'straw',
    ],

    //模块们使用的协议
    'module_protocol' => [
        //主要
        'winterspring' => 'http',
        //账号系统
        'passport' => 'http',
        //后台管理 core
        'straw' => 'http',
    ],

    //常用设置
    'config' => [
        //网站域名
        'site_domain' => 'xwg.cc',
        //本module
        'module_name' => 'winterspring',
        //路由方式
        // PATH_INFO 使用PATH格式Rewrite
        // default 兼容模式
        'router' => 'PATH_INFO',
        //default database
        'database' => 'winterspring',
        //是否启用 cache  false or name
        'cache' => 'winterspring_redis',
        //默认缓存时间 5min = 300
        'cache_expire' => 1,
    ],
];
```

## controller

### __construct

>Controller 文件名称为 protected/controllers/index.php 类名 首字母需要大写 名称后包含 Controoler 并继承 Controller 父类
>__construct 方法可重新父类的初始化方法 parent::__construct($isView=true); 为 false 时不加载模板相关页面

### 父类提供的数据

```php
 parent::$config; 本服务下的所有配置（非必要不用使用）

 $this->_availableModules;  所有 WinterSpring 中使用到的可通信的服务

 $this->_Gset['site_domain']; 本服务的主域

 $this->_Gset['module_name']; 本服务的名称
```

#### $isView = true

```php
  $this->assign('名称', '变量名'); 为模板赋值

  $this->display('', false); 加载模板文件 第一参数为文件路径为空时 即为 templates/CONTROLLER_NAME/ACTION_NAME.html 第二个参数为 false 时 view 不加载 header footer 否则需要保证 templates/ 中有 header.html 与 footer.html

  $this->_availableModules; 会以 availableModules 为名称输出到页面, $this->_Gset; 会以 _Gset 为名称输出到页面
```

#### API 常用
```php
 $this->_success($msg, $ref); 输出成功的 json 第一个参数为内容，第二个参数为跳转网址

 $this->_error($msg, $code); 输出失败的 json 第一个参数为内容， 第二个参数为错误代码

 $this->ajaxReturn($array); 输出 array 为 json
```
#### 加载 Model

##### 自动加载 Model 类
```php
$this->[MODEL_NAME]Module
[MODEL_NAME]为 MODEL 类名称, 如 user 表 userModel 类 即为 $this->userModel 自动创建该 Model 类对名
```

##### 手动创建 Model 对象 （自动缓存对象）
```php
 $this->loadM($modelName, $tableName = '', $prefix = '', $databaseTag = DEFAULT_DB)；
* @param string $modelName model类名称,如果是空字符串,则需要有table参数,以产生一个model基类,对指定table做操作,如果mname非空,通常table和pre都应该为null
* @param string $tableName 对应的数据表名称
* @param string $prefix 对应的数据表前置 
* @param string $databaseTag 对应的数据库配置标签 （对应 config.php 数据库配置）
```

##### New Model 对象
```php
 new UserModel();
```

## model


>不需要操作数据库的 逻辑类 Model 文件名称 protected/models/logic.php 类名 首字母需要大写 名称后包含 Model 不继承任何类

```php
 class LogicModel {}
```

>需要操作数据库的 Model 文件名 protected/models/test.php 类名 首字母需要大写 名称后包含 Model 并继承 Model 父类
```php
 class TestModel extends Model{}
```

### __construct
>__construct 方法需要重写父类的 parent::__construct($table = 'test', $pre = null); table 为本 model 需要操作的表名称 默认同model名, pre 为表前缀 （如果该数据库配置中已设置并且 model中未设置则使用数据库配置中的前缀，否则使用本model类的前缀，都不设置则不使用前缀, 在具体查询中还可以指定表或表前缀或不同的数据库tag)

### 快速查询
```php
 $this->_field = 'id'; //可选 指定需要查询的字段名称 默认为 'id'
 $this->_value = idValue; // 查询的数据 默认为 id = idValue
 $this->_ALL_; / $this->colName; // _ALL_ 输出所有字段 或 指定字段名称
```

### 快速更新
```php
 $this->_field = 'id'; //可选 指定需要更新的字段名称 默认为 'id'
 $this->_value = idValue; //更新时条件值 默认为 id = idValue
 $this->colName = value;  // colName 为更新字段名称 value 为更新字段值
```

### 插入新值
```php
 $this->insert($data); // [col => value]
```

### 批量插入
>_待更新_

### 更新数据
```php
$this->update($data, $condition, $args=[], $cacheKey = ''); 
$data 为更新值 [col => value] $condition 指定为更新条件 [id => 'id'] $args 可选 当数据库为 mongodb 时有效 （支持 ['set' => '$addToSet'] ['upsert' = 1]) ） $cacheKey 有值时更新并删除已缓存数据
```

#### 移除不安全字段
```php
Model::removeUnsafeField($fieldArr, $saveFieldArr); 
$fieldArr 需要更新的字段与值数组 $saveFieldArr 为可更新的字段数组 不在 $saveFieldArr 中的更新字段与值数组会被移除，该方法返回移除不安全字段与值数组后的数组
```

### 删除数据
```php
$this->delete($condition, $cacheKey = ''); $condition 指定为更新条件 [id => 'id'], $cacheKey 有值时更新并删除已缓存数据
```

### 获取最后执行的 SQL
```php
$this->getLastSql(); 返回最后执行的 sql 语句 当执行方法为 insert 时 返回的是未绑定值的 sql语句
```

### 查询方法

#### 通用解释


如本表

```bash
+--------------+------------------+------+-----+---------+----------------+
| Field        | Type             | Null | Key | Default | Extra          |
+--------------+------------------+------+-----+---------+----------------+
| uid          | int(11) unsigned | NO   | PRI | NULL    | auto_increment |
| name         | varchar(200)     | NO   | MUL |         |                |
| age          | varchar(10)      | NO   | MUL |         |                |
| password     | varchar(255)     | NO   |     |         |                |
+--------------+------------------+------+-----+---------+----------------+
```

* $query 查询条件
* 包括部分“更新” “删除” 方法中的 $condition 参数同样支持以下样式
1. 数组形式 ['uid' => $uid]
2. [1.2新增] 查询条件形式 age >= 0 OR age < 30 ''' 使用查询条件时对 输入字段名 spintf 绑定数据 并对绑定数据做过滤处理，非输入字段和输入值使用 pdo bind 见 data 方法 '''
3. [1.2新增] data 方法绑定数据 query 值使用 ? 或 :[string] 占位，传入 data() 数组参数 为绑定值 例: ? 绑定值 ['123'] :uid, :name 绑定值 [':uid' => 1, ':name' => 'lizhe'] 虽然不在建议对输入值做过滤 (pdo bind已经会做相关过滤 [http://php.net/manual/zh/pdo.prepare.php pdo.prepare])，但依然建议在必要时对 输入值/输入字段 做类型限制 / xss 防御
4. [1.2不在建议] 查询条件形式 age >= 0 OR age < 30 ''' 使用查询条件请使用 spintf 绑定数据 并对绑定数据做过滤处理详情见 数据过滤 '''
5. 为空时查询所有数据 (谨慎使用当数据量超过阈值时)，仅部分方法有效

* $field 查询字段
1. 为空时或为 * 时 自动获取本表中所有字段 生成 SELECT uid,name,age,password
2. 数组形式 ['uid', 'name', 'age'] 生成 SELECT uid,name,age
3. 数组禁用形式 ['password' => false] 生成 SELECT uid,name,age

* $cacheKey 缓存key
1. 为空时不生成任何缓存数据，每次查询均通过更新表获得数据
2. 为 true 自动生成 key 并缓存数据
3. 有值时自动以该值为 key 缓存数据
4. 缓存方式见 config

* $exp 缓存时间
1. 当 $cahceKey 不为空时有效
2. DEFAULT_CACHEEXPIRE 缓存时长 见 config
3. 缓存时间以秒为单位

#### 链式操作 (连贯操作) (用于所有查询方法)
##### ->query
```php
 ->query($where = "");
```
>$where 可为数组 即以数组形式生成
>$where 可为字符串 即以查询条件形式生成，为字符串时必须使用 ->data() 方法绑定数据

##### ->data
```php
->query(array $data); 
```
>$data 必须为数组, 仅当 query 输入值为字符串时有效
>当使用 ? 作为 query 占位符时按顺序置入 值 至 data 数组, 
```php
例 [1, 'lizhe', '%baidu.%', conv2int($num)]
```
>当使用 :[string] 作为 占位符时使用 [string] 或 :[string] 为 key 置入二维数组至 data, 
```php
例 [':uid' => 1, ':name' => 'lizhe', ':site' => '%baidu%']
```

##### ->field 
```php
->field($field); 
```
>$field 可为数组 即以数组形式生成
>$field 可为字符串 即以查询条件形式生成
>$field 以数组形式可含有二维数组值为 "false" 即不包含本 key 

##### ->order
```php
->order($order); 
```
>$order 可为数组允许多组值 例 
```php
['created_at DESC', 'id DESC']
```
>$order 可为字符串 例 
```php
['created_at DESC']
```
>当数据库类型为 Mongodb 时 $order 必须以 Mongodb格式 传入二维数组 例 ['created_at' => -1, 'id' => -1] , [1.2版本] 已去除 ASC DESC 关键字转换

##### ->offset
```php
->offset($offset);
```
>$offset 传入值为 int 类型正整数  控制取值范围的开始量

##### ->limit
```php
->limit($limit);
```
>$limit 传入值为 int 类型正整数  控制取值范围的偏移量

##### ->cache
```php
->cache($cacheKey, $exp = DEFAULT_CACHEEXPIRE);
```
>$cacheKey 可为 true 系统自动生成唯一 key
>$cahceKey 可为 字符串 
>$exp int 类型正整数 缓存有效时间 受 config 控制

>链式操作 (连贯操作) 可使用方法
```php
getOne() , getAll() , count($countField = '*') , getCol($col = 0) 
```

以上方法可用大链式操作最终结束方法中，每个链式必须有且只能有一个最终结束方法，并位于链式方法最尾端，其他中间方法无顺序要求，都是可选操作

>例
```php 
$this->query($query)->order($order)->offset($offset)->limit($count)->cache(true)->getAll()
$this->query('cid = :cid')->data(':cid' => $cid)->cache(true)->getOne()
```

#### 根据条件查询一条数据
```php
$this->getOne();
```

#### 根据条件查询所有数据 支持排序
```php
$this->getAll();
```

#### 根据条件查询数据条目数
```php
$this->count($countField = '*');
$countField //参数可为具体统计字段 (仅 Mysql 有效) 'id' 生成 SELECT count(id)
```

#### 根据条件查询一条数据中的一个字段值
```php
$this->getCol($col = 0);
$col //参数传具体字段名 'name' 即返回 name 字段值
```

#### [1.2新增部分功能]更复杂的查询 (JOIN SUM AVG) 仅 Mysql使用, Mongodb 请使用 getAll 完成复杂查询
```php
$this->getQuery($sql, $data, $cacheKey = '', $exp = DEFAULT_CACHEEXPIRE);
$sql 参数可定义具体 sql SELECT * FROM user LEFT JOIN group ON user.uid = group.uid
```
>使用查询条件请使用 $data 绑定数据 并对>绑定数据做过滤处理详情见 $data 数据绑定

### 数据做过滤处理, 安全查询
>[1.2以上版本不在建议] 所有参数为 $query $sql $condition 均需要处理
>[1.2以上版本] $query $sql $condition 使用字符串形式查询 对 输入 key 做过滤处理, 非输入 key 即输入值不在进行处理
>>_最基本原则： 能使用数组形式尽量使用数组形式, 在最后使用时处理数据，避免多次转义_

* 以数组形式出现的无需做处理，可按需做 [trim](http://php.net/manual/zh/function.trim.php)[htmlspecialchars](http://php.net/manual/zh/function.htmlspecialchars.php) [intval](http://php.net/manual/zh/function.intval.php)
```php
 ['name' => $name]
```

* [1.2以上版本不在建议] 以查询条件 SQL 语句出现的 必须使用 [sprintf](http://php.net/manual/zh/function.sprintf.php) 绑定数据，并对绑定数据做 [addcslashes](http://php.net/manual/zh/function.addcslashes.php) 处理 
``php
  sprintf('SELECT * FROM user WHERE name = %s', addcslashes($name));
```

* [1.2以上版本] 以查询条件 SQL 语句出现的 使用 链式操作 ->query() ? | :[string] 作为占位符 ->data() 绑定数据
```php
 ->query('name = :name AND age > :age AND site LIKE :site')->data([':name' => 'lizhe', ':age' => 10, ':site' => '%baidu.com']
```

* 所有获取到的数据 **不做** [addcslashes](http://php.net/manual/zh/function.addcslashes.php) 避免多次转义,主要用于
```php
 $_GET $_POST $_REQUEST $_COOKIE $_SESSION
```

## view
>_见 Javascript_

## cache
>_在 Model 中使用 cahce 见 Model 查询条件_

### 写入缓存
```php
 Cache::set($key, $value, $expire=0); 
```

### 读取缓存
```php
 Cache::get($key);
```

## functions

### Mongo 字段类型转换
```php
 convertTo($type, $data, $fileter=['trim'])；
```
>$type 支持的类型有 ['int', 'string', 'array', 'double']
>$data 为需要转换的数值
>$fileter 转换完成后用以下方法过滤 支持多重过滤 ['trim', 'htmlspecialchars']

### 汉字转拼音
```php
 word2py($word);
```

### 获取客户端 IP
```php
 getClientIp($type = 0, $adv=false);
/**
* @param integer $type 返回类型 0 返回IP地址 1 返回IPV4地址数字
* @param boolean $adv 是否进行高级模式获取（有可能被伪装）
*/
```

### 通过IP地址取得所在区域
```php
 getLocation($getip);
```

### 手机访问检测
```php
 isMobile();
```

### 客户端请求访问判断
```php
IS_GET IS_POST IS_PUT IS_DELETE IS_AJAX 
```

### 请求 API
```php
 getUrl($url = '', $method = "GET", $data = '');
```

### 页面跳转
```php
 redirect($url, $time=0, $msg='');
```

## 扩展

### 生成二维码
```php
 run($txt, $output=false, $level=QR_ECLEVEL_L, $size=6, $margin = 4, $saveandprint=false)
 /**
 *  生成二维码
 *  @param $txt 生成文本 或 链接
 *  @param $output 保存二维码为图像 png false 则直接输出
 *  @param $level 可恢复级别
 *  @param $size qrcode 大小
 */
 vendors\GenQrcode::run('我是数据');
```

### 生成验证码
```php
 $config = [
	'fontSize'    =>    32.9,    // 验证码字体大小
	'length'      =>    4,     // 验证码位数
	'useNoise'    =>    true, // 验证码杂点
	// 验证码字体使用 vendors/Verify/ttfs/5.ttf
	'useZh'     =>  false,           // 使用中文验证码 
	// 开启验证码背景图片功能 随机使用 vendors/Verify/bgs 目录下麵的图片
	'useImgBg'  =>  false,           // 使用背景图片 
	'useCurve'  =>  false,            // 是否画混淆曲线
	'imageH'    =>  0,               // 验证码图片高度
	'imageW'    =>  270,               // 验证码图片宽度
	'fontttf'   =>  '',              // 验证码字体，不设置随机获取
	'bg'        =>  array(255,255,255),  // 背景颜色
 ];

 $Verify = new vendors\verify($config); 
 $Verify->entry();
```

### Xdebug
```bash
 sudo pecl install xdebug
```

## 使用 '''AGA''' 自动生成一个 API模块
>AGA 是一个用以自动化生成API服务的模块, 以减少服务开发者的工作

* 部署与使用方式见 [AGA Module API模块代码生成器](AGA-Module-API模块代码生成器)