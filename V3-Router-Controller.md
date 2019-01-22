# Router Controller

## 申明

子类位于 /Protected/Controller/VERSION/NAME.php

继承 Strawframework\Base\Controller

## Router Controller
> 作为 Router 的 Controller 类必须携带注释 @Ro

```php
namespace Controller\v0;
use Strawframework\Base\Controller;
/*
* 这里是 User Controller 的 Ro (Article)
* @Ro(name='Article')
*/
class User extends Controller
```

每个 Controller 只做一件事, 如 获取用户列表, App / Web 均需要此接口但参数有所不同, 这时应使用 2个 Controller

*Controller 只负责转发当前的业务逻辑至 Service (见 [Service](V3-Service-Logic#Service)), 必要时携带 Ro 传入对象 $this->getRequests()*


> 申明 Ro 后即可通过 Url /VERSION/CONTROLLER_NAME/URI 访问至 类下的方法(不申明 Ro 的 Controller 类仅可用于内部调用), 该 Class 下所有 方法 使用的传入值(即 Article Ro)于 Ro/VERSION/Article 处申明

```php
namespace Ro\v0;
use Strawframework\Base\RequestObject;
/**
 * User Ro 
 * 由 User Controller 申明所以 User Ro 负责 User Controoler 下所有方法的传入值处理
 */
class User extends RequestObject
```

***

> [关于 Ro 申明见 Request Object](V3-Request-Object)

***


## Request Router
每个 Controoler Method 若用于 Router Action (即被URL请求)必须申明为 **public** 并携带 @request 注释


**必填** 最终访问 URL GET */VERSION/CONTROLLER_NAME/URI*

```php
/**
* 最终会被 GET /v0/user/ 请求到该方法
* @Request (uri="/", target='get')
*/
public function allUser()

/**
* 最终会被 GET /v0/user/list 请求到该方法
* @Request (uri="/list", target='get')
*/
public function user()
```

> 支持 get post put delete

```php
/**
* 最终会被 POST /v0/user/ 请求到该方法
* @Request (uri="/", target='post')
*/
public function addUser()
```

## Required

**可选** 本访问必填字段申明, 逗号分割多个字段, 字段名应为 **Ro 处申明的属性名(Property, 必须是该 Ro 类的 Property), 非实际传入字段名** (非常重要, 如字段名下划线分割(first_name) Ro 字段名驼峰法表示(firstName), 在这里必须使用 Ro 字段名(firstName) 来申明为必填字段)

```php
@Required(column='id,title')
```

```php
/**
* POST /v0/user/ 
* /Ro/v0/User.php 中定义的 userName, sex 与 age 不能为空(若请求该方法自动检查)
* @Request(uri='/', target='post')
* @Required (column='userName, sex, age')
*/
public function addUser()
```

## 获取传入值 Ro

在 Controller 子类中如上述 Controller/User.php User Controller addUser 方法中

```php
$this->getRequests(); //含有所有可用并已传入值的 Request Object 
```

```php
$this->getRequests()->getColumnName(); //指定名称获取每个字段值
$this->getRequests()->getFirstName(); //获取上例中的 first_name 传入字段
```

> RequestObject::$call 获取未经处理 (未经过 Ro 子类) 的接收参数值, 若无非常必要的理由不使用该数据 [获得传入字段值](V3-Request-Object#获得传入字段值)


***

> 输出错误请见 [Error](V3-Output#Error)

> 输出页面请见 [View](V3-View)

> 输出数据请见 [Result](V3-Output)


***

➡️ [Request Object](V3-Request-Object)