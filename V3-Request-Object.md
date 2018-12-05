# Request Object

## 申明

子类位于 /Protected/Ro/VERSION/name.php

继承 Strawframework\Base\RequestObject

```php
namespace Ro\v0;
use Strawframework\Base\RequestObject;
/**
 * User Ro
 */
class User extends RequestObject
```

> Ro 类的 VERSION 与 使用该 Ro 类的 CONTROLLER 共享 (如 /v0/user CONTROLLER 的 Ro 是 /v0/user Ro)

## 属性与传入字段

定义 获取 (get post put delete) 的数据名称, 定义 *protected* 属性并携带 注释 @Column(name='传入字段名称', type='预期字段类型')

```php
/**
* @Column (name='id', type='string')
*/
protected $id;
```

Ro 的属性名称(如这里的 $id)可与真实字段名称(name='id') 不同

> 预期字段类型支持 'int', 'float', 'bool', 'string', 'array' (部分类型仅当 Input 格式为 JSON 时支持 [Input JSON](V3-Input#Json))

## 批量过滤

在 Ro 子类中重写方法 defaultFilters() 返回含有一个或多个过滤方法(仅 PHP 自带处理方法) 来实现对传入字段值的自定义过滤, 这样会对所有该 Ro 传入字段值进行过滤, 不建议添加超过 3 个过滤方法, 默认的过滤方法为 trim

```php
// 返回一个或多个过滤方法
protected function defaultFilters(): array {
    return ['trim'];
}
```

## 自定义过滤

针对某一传入值可做单独的过滤处理

```php
/**
* 用户名称
* @Column (name='user_name', type='string')
*/
protected $userName;
//我是 userName 属性 (传入字段为 user_name) 的自定义过滤器
public function setUserName($v) {
    return strip_tags($v);
}
```

> set 属性名 方法接收这个属性对应的字段传入值数据作为第一个参数, 需要 return 处理完成后的结果

> 对传入字段对应属性 userName 使用 strip_tags() 方法过滤

## 自定义取值

```php
//我是 id 属性 (传入字段为 id) 的自定义取值器
public function getId() {
    return 'NewId';
}
```

> 使用自定义取值器后, 在 Controller 子类中通过 $this->getRequest()->getId(); 即直接返回自定义取值器的内容

## 手动类型转换

```php
/**
* $value 待转换数据源
* $type 目标类型
* @return 转换类型后的数据
*/
$res = RquestObject::convert($value, $type);
```

## 获取 Ro 子类的所有属性 (所有传入字段值)

```php
\Ro\v0\User()->getRos();
```

任意 Ro 子类调用 getRos() 方法返回该子类已传入字段的所有传入值 (array), 格式为 [PropertyName => Value] (Value 是通过 get 方法取值, 会被自定义取值器与自定义过滤器命中)

## 获得传入字段值

```php
RequestObject::$call
```

在任意位置通过此返回可获取当前传入字段值的原始返回结果集(未进行处理), 没有必要不要通过此方法获取值, 通常应当在 Controller 子类中通过 $this->getRequests() [获取传入字段值](V3-Router-Controller#获取传入值-Ro) (这可以获取所有必要值)

***

> Ro 传入字段值若需要自动验证是否为空见 [方法必填项验证](V3-Router-Controller#Required)


***

➡️ [Service](V3-Service-Logic#Service)