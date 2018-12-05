# Data View Object


## 申明

子类位于 /Protected/Dvo/NAME.php

继承 Strawframework\Base\DataViewObject

```php
namespace Dvo;
use Strawframework\Base\DataViewObject;
/**
 * User
 */
class User extends DataViewObject
```

定义内置空数组 $dvoObject, Strawframework 内部使用, 需在每个 Dvo 子类中定义

```php
public static $dvoObject = [];
```

## 属性与传入字段

定义 数据库字段名称, 定义 *protected* 属性并携带 注释 @Column(name='数据库字段名称', type='字段类型')

```php
/**
* 用户名称
* @Column (name='user_name', type='string')
*/
protected $userName;
```

Dvo 的属性名称(如这里的 $userName)可与真实字段名称(如这里的name='user_name') 不同

> Dvo 的字段类型支持 ['int', 'float', 'string', 'bool', 'array', 'object'] 其中 Object 支持 Callable 如 \MongoDB\BSON\ObjectId , \MongoDB\BSON\UTCDateTime 等需含命名空间

## 批量过滤

在 Dvo 子类中重写方法 defaultFilters() 返回含有一个或多个过滤方法(仅 PHP 自带处理方法) 来实现对传入字段值的自定义过滤, 这样会对所有该 Ro 传入字段值进行过滤, 不建议添加超过 3 个过滤方法, 默认的过滤方法为 trim

```php
// 返回一个或多个过滤方法
protected function defaultFilters(): array {
    return ['trim'];
}
```

## 自定义写入

针对某一传入值可做单独的过滤处理

```php
protected $setUpdateAt;
//这里的写入器不允许手动指定数据
public function setUpdateAt(): User
{
    $this->updateAt = new UTCDateTime();
    return $this;
}
```

> set 属性名 方法接收这个属性对应的字段传入值数据作为第一个参数(可无参数), 使用 return $this 方便 set Dvo 时连续调用

## 自定义取值

```php
public function getUpdateAt(): string
{
    return $this->updateAt->toDateTime()->format('Y-m-d H:i:s');
}
```

> 使用自定义取值器后, 调用 get 方法后会应用该方法后再返回处理后的数据

## Mongodb Dict

如应用数据库 [Mongodb](V3-Mongodb) 可定义字段为 数组(list | dict), 应当为这种类型的字段做 [自定义写入器](#自定义写入) 来规范 Mongodb 查询/写入 的字段类型 

```php
public function setFollowing(array $follow): User{

    $_convert = [
        'uid' => function($id) : ObjectId{
            return new ObjectId($id);
        },
        'follow_msg' => function($followMsg): String{
            return $followMsg;
        }
    ];

    foreach ($follow as $key => $value) {
        foreach ($value as $k => $v) {
            try {
                $follow[$key]->$k = $_convert[$k]($v);
            }catch (\Error $e){
                throw new \Error\User('INPUT_ERROR', $key . ' -> ' . $k);
            }
        }
    }

    $follow['follow_time'] = new UTCDateTime();
    $this->following = $follow;
    return $this;
}
```

following 字段数据如下

```json
"following": {
    "uid": ObjectId("5bfcd18952c0ce064a215d13"),
    "follow_msg": "Hello, Strawframework",
    "follow_time" : ISODate("2018-11-27T07:09:03.327Z")
}
```

以上应用字段 *following* (dict) 其中 uid 为一个 ObjectId, follow_msg 为一个 string 类型, follow_time 为 UTCTime 对象

## Mongodb List

```php
public function setOptions(array $options): User
{
    $this->options = array_map(function($option): string{
        $return $option
    }, $options);
    return $this;
}
```

options 字段数据如下

```json
"options": ["arti", "cut"]
```

以上应用字段 *options* (list) 所存 key 应为 string (每个 list 的 key 的类型应完全相同)


***

➡️ [Mysql](V3-Model#Mysql)
➡️ [Mongodb](V3-Model#Mongodb)
➡️ [Cache](V3-Cache)