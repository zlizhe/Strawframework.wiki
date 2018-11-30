# Request Object

## 申明

子类位于 /Ro/VERSION/name.php

继承 Strawframework\Base\RequestObject

```
namespace Ro\v0;
use Strawframework\Base\RequestObject;
/**
 * User Ro
 */
class User extends RequestObject
```

> Ro 类的 VERSION 与 使用该 Ro 类的 CONTROLLER 共享 (如 /v0/user CONTROLLER 的 Ro 是 /vo/user RO)

## 属性与传入字段

定义 获取 (get post put delete) 的数据名称, 定义 *protected* 属性并携带 注释 @Column(name='传入字段名称', type='预期字段类型')

```
/**
* @Column (name='id', type='string')
*/
protected $id;
```

> 预期字段类型支持 'int', 'float', 'bool', 'string', 'array' (部分类型仅当 Input 格式为 JSON 时支持 [Input JSON](V3-Input#Json))

## 批量过滤

在 Ro 子类中重写方法 defaultFilters() 返回含有一个或多个过滤方法(仅 PHP 自带处理方法) 来实现对传入字段值的自定义过滤, 这样会对所有该 Ro 传入字段值进行过滤, 不建议添加超过 3 个过滤方法, 默认的过滤方法为 trim

```
// 返回一个或多个过滤方法
protected function defaultFilters(): array {
    return ['trim'];
}
```

## 自定义过滤

## 手动类型转换

## 获取 Ro 子类的所有属性 (所有传入字段值)

## 获得传入字段值

```
RequestObject::$call
```

在任意位置通过此返回可获取当前传入字段值的原始返回结果集(未进行处理), 没有必要不要通过此方法获取值, 通常应当在 Controller 子类中通过 $this->getRequests() [获取传入字段值](V3-Router-Controller#获取传入值 Ro) (这可以获取所有必要值)