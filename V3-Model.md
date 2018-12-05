# Model

## 申明

子类位于 /Protected/Model/NAME.php

继承 Strawframework\Base\Model

```php
namespace Model;
use Strawframework\Base\Model;
/**
 * 用户关系表
 */
class User extends Model {
```

## 表前缀定义

*表前缀/表名/字段名 应使用小写字母+下划线分隔表式*

```php
protected $pre = 'straw_';
```

> 不设置此参数使用 [数据库配置](Cookbook-For-Version-3#Databases-配置)中的 DB_PREFIX 项目, 若未设置此项则无前缀

## 表名定义

```php
protected $table = 'member_user';
```

> 不设置此参数在使得 Model 名称作为表名(若设置前缀将加入前缀), 如此子类表名将为 user

## 连接数据库

```php
public function __construct() {
    //连接的库 Tag
    parent::__construct('mongo');
}
```

设置本 Model 连接的数据库 tag 详见 [数据库配置](Cookbook-For-Version-3#Databases-配置), 不设置此项目则连接配置选项中的 database tag

## 调用

在 **Logic** （且仅能在 Logic）内调用 Model 下的方法


```php
// 调用 在 Logic 下调 User Model 下 addUser方法
$this->getModel('User')->addUser($dvo);
```

Model 应用于对数据表查询的最细粒度, 每个 Model 应对应一张数据表, 当前 Model 下的方法也应查询本表或以本表作为主表的数据请求, 交由 Logic 进行再处理

Model 支持的方法 insert / getOne / getAll 等 不同数据库见 [Mysql](V3-Model#Mysql) | [Mongodb](V3-Model#Mongodb) 仅支持传入一个 Dvo [Data View Object](V3-Data-View-Object) 作为查询条件或写入对象

由于 Model 下的方面需要传入一个或多个 Dvo 所以应在 Logic 子类中创建 Dvo 并传入 Model, Model 将返回的 Dvo 或 含有 Dvo 的数组于 Logic 进行分析处理

## 操作方法

### query

```php
$this->query([QUERY_LIST])
```

> 传入条件数组可含有 [条件构建](V3-Service-Logic#条件构建)占位符或 Pdo 占位符

传入一个条件语句

### data

```php
$this->data([BIND_LIST])
```

> 传入 [条件构建](V3-Service-Logic#条件构建) 或 Pdo bind

### field

```php
$this->field('id,title'|['id'=>true,'title'=>false])
```

> 需查询的字段名 逗号分割, 数组形式或指定 true 展示, false 不展示该字段(false 仅 Mongodb 支持)

### order

```php
$this->order('id DESC'|['id' => 'desc', 'cid' => 'desc'])
```

> 查询按 id DESC 或 多组 ['id' => 'desc', 'cid' => 'desc'] 排序, 不同数据库如 Mongodb 时虽然会对 DESC > -1 做出处理, 但依然建议直接使用该数据库方法如 ['id' => -1]

### offset

```php
$this->offset(10)
```

> 查询开始量

### limit

```php
$this->limit(20)
```

> 查询最大数量


### options

```php
$this->options([OPTIONS_LIST])
```

> 添加附加选项, 若连接的数据库驱动支持或需要此项目时, 输入预期选项进行操作

### cache

```php
$this->cache($cacheKey, $expTime = DEFAULT_CACHEEXPIRE)
```

> 传入缓存 key $cacheKey, 传入 true(bool) 则自动生成缓存 key (使用这种方式无法精确删除缓存数据只能依靠过期时间自动清除) 与 过期时间(Second) 默认的过期时间是配置项目 cache_expire 见  [主配置项目](Cookbook-For-Version-3#主配置-config.php)

**以上操作均可为空并可连续调用**

```php
$this->field('id,title')->data($query)->options($options)->query($dvo)->order(['id' => -1])->offset(0)->limit(10)->cache('LIST_KEY', 30)
```

以上为 Model 构建若要执行操作需要最后执行

### insert

写入新数据, 可使用 options 修饰

```php
insert($dvo);
```

传入一个 Dvo 或 含有 Dvo 的数组

```php
$this->options($options)->insert([$dvo, $dvo2])
```

> 若传入一个含有 Dvo 的数组 [$dvo1, $dvo2, $dvo3] 则会批量插入3条数据

### getOne

获取一条符合条件的数据, 可使用 options field data 修饰

```php
getOne();
```

query 需要传入一个 Dvo
data 可选择传入一个 [条件构建](V3-Service-Logic#条件构建)

```php
$this->field('id,title')->data($query)->options($options)->query($dvo)->getOne();
```

### getAll

获取符合条件的所有数据，可使用 offset limit order field options data 修饰

```php
getAll();
```

query 需要传入一个 Dvo
data 可选择传入一个 [条件构建](V3-Service-Logic#条件构建

```php
$this->data($query)->query($dvo)->limit(20)->getAll();
```

### count

获取符合条件的所有数据总量，可使用 options data 修饰

```php
count($countField = '*')
```

countField 为空取 主键总数 (默认且推荐) 可传入字段名进行统计

query 需要传入一个 Dvo
data 可选择传入一个 [条件构建](V3-Service-Logic#条件构建)

```php
$this->data($query)->query($dvo)->count($filed = '');
```

> 可传入统计字段名 (Mysql)

### update

更新符合条件 ($criteria) 的数据为新数据 ($setData), 可使用 options 修饰

```php
update($setData, $criteria, $cacheKey = '')
```

Update 接受一个新数据 (必须是 Dvo) 和一个条件 Dvo

```php
$this->update($dvo, $filter);
```

第一参数为 Dvo 第二参数为条件 Dvo 第三参数传入缓存 key 则会在更新成功后**删除该缓存值**

### delete

删除符合条件 ($criteria) 的行

```php
delete($criteria, $cacheKey = '');
```

```php
$this->delete($dvo)
```

Delete 接受一个条件 Dvo 第二参数传入缓存 key 则会**删除该缓存值**

### 获得最新的查询SQL(DEBUG)

```php
$this->getLastSql();
```

通过此方法获取最新查询的 SQL 语句(该语句为拼装数据非执行语句, 仅用于调试使用)

## 数据库专用方法

```php
$this->getQuery();
```

可使用 query data options 修饰

开始一个到具体数据库驱动的方法

如 Mysql 执行 Sql, Mongodb aggregate

调用数据库专用方法见 [Mysql](V3-Model#Mysql) | [Mongodb](V3-Model#Mongodb)


## Mysql

### 执行 SQL

在 Model 中通过调用 getQuery() 来执行部分安全的 SQL 查询

```php
$this->query("SELECT * FROM `user` WHERE user_name = ':userName'")->data([':userName' => 'zacklee'])->getQuery();
```

> query 中传入 sql 语句, data 中传入一个 Pdo 绑定数组用于绑定数据

> Mysql 中可以用 Pdo 绑定来替代 [条件构建](V3-Service-Logic#条件构建) 进行数据绑定, 禁止直接将变量拼接进 sql 语句

## Mongodb

### Aggregate

在 Model 中通过调用 getQuery() 来执行 aggregate

```php
$this->options(['method' => 'aggregate'])->query([
    ['$group' => ['_id' => '$state', 'count' => ['$sum' => 1]]],
    ['$sort' => ['count' => -1]],
    ['$limit' => 5],
    ['$match' => [
        'user_name' => ':userName'
    ]]
])->data([
    ':userName' => 'zacklee'
])->getQuery();
```

> options 中指定 'method' 参数为 'aggregate', query 中传入 aggregate 条件, 若传入 $match 则需要使用 data 方法传入 [条件构建](V3-Service-Logic#条件构建) 进行数据绑定

> 关于 aggregate Mongodb php 的说明 https://docs.mongodb.com/php-library/master/tutorial/crud/#complex-queries-with-aggregation

> https://docs.mongodb.com/manual/core/aggregation-pipeline/


### 其他查询

*Example*

**bulkWrite**

为 options 传入 method "bulkWrite" 执行操作

```php
$this->options(['method' => 'bulkWrite'])->query([
    [ 'deleteMany' => [ $filter ] ],
    [ 'deleteOne'  => [ $filter ] ],
    [ 'insertOne'  => [ $document ] ],
    [ 'replaceOne' => [ $filter, $replacement, $options ] ],
    [ 'updateMany' => [ $filter, $update, $options ] ],
    [ 'updateOne'  => [ $filter, $update, $options ] ],
])->getQuery();
```

> Mongodb 若需要传入变量都需要通过 data 方法 [条件构建](V3-Service-Logic#条件构建) 进行数据绑定 

> 支持的查询 https://docs.mongodb.com/php-library/master/reference/class/MongoDBCollection/


***

➡️ [Mysql](V3-Model#Mysql)
➡️ [Mongodb](V3-Model#Mongodb)
➡️ [Cache](V3-Cache)