# Service

## 申明

子类位于 /Protected/Service/NAME.php

继承 Strawframework\Base\Service

```php
namespace Service;
use Strawframework\Base\Service;
/**
 * 会员 Service
 */
class Member extends Service
```

## 调用

在 **Controller** （且仅能在 Controller）内调用 Service 下的服务

```php
// 调用 Member Service 下的 getUser() 方法
$this->getService('Member')->getUser();
```

Service 应用于验证业务逻辑上的错误, 如添加用户时验证用户是否存在等复杂行为, 取回 Logic 返回值并按需处理 (Logic 返回的应为该业务所需的所有数据集合并由 Service 进行再处理)

*同一个 Service 应设计用于多个 Controller 调用*

Service 可调用 Logic 用于验证或执行具体的业务逻辑, 一个 Service 可对应多个 Logic

# Logic

## 申明

子类位于 /Protected/Logic/NAME.php

继承 Strawframework\Base\Logic

```php
namespace Logic;
use Strawframework\Base\Logic;
/**
 * user logic
 */
class User extends Logic
```

## 调用

当前业务中需要的 **常量** 应定义于 Logic 类中

```php
//男
const SEX_MALE = 'male';
//女
const SEX_FEMALE = 'female';

//最小
const AGE_MIN = 1;
//最大年龄
const AGE_MAX = 99;
```

在 **Service** （且仅能在 Service） 中调用 Logic 执行业务逻辑操作

```php
$this->getLogic('User')->getUserViaId($uid);
```

Logic 类组装调用 Model 所需要的 DVO [Data View Object](V3-Data-View-Object), 并调用 Model 进行数据获取

> 如调用 UserModel 与 ArticleModel 中的数据组成该用户发布的文章列表, 应该在 Logic 中完成2个 Model 或 RelationModel 调用, 详情见 [Model](V3-Model)

## 组装 Dvo

如需要调用 Model 进行数据 查询/写入 必须首先组装 Dvo ( Model 类的操作方法只接收一个 Dvo 或 Dvo 组成的数组)

> 如何定义 Dvo 见 [Data View Object](V3-Data-View-Object)


### 创建 Dvo

```php
$dvo = new \Dvo\User();
```

Dvo 就创建完成了, 使用 Dvo set属性名 方法为 Dvo 赋值(这并不会对 Model 及数据库做出修改)

### 赋值

```php
$dvo->setUserName($name);
```

Dvo 中已经定义的属性都可以使用 set 方法进行赋值

### 连续赋值

```php
$dvo->setUserName($ro->getUserName())->setSex($ro->getSex())->setAge($ro->getAge());
```

### 从 Ro 复制

```php
$dvo = new \Dvo\User($ro);
```

传入第一个参数为 Ro 对象即可将该 Dvo 所需值从 Ro 复制, *Dvo 未定义的属性 Ro 存在时, 不会创建该属性*

#### 指定需复制的字段

```php
$dvo = new \Dvo\User($ro, 'id,userName');
```

第二个参数传入 逗号(,) 分隔的 Ro 属性名, 即可指定这些属性 Dvo 存在时从 Ro 复制

#### 指定需复制的字段名称

```php
$dvo = new \Dvo\User($ro, ['id' => 'id', 'userName' => 'user']);
```

第二个参数传入数组 ['RoName' => 'DvoName'] 指定 Ro 名称复制至 Dvo 的名称(Dvo 名称属性必须存在)

#### 设置别名

```php
$dvo->_setAlias('age', 'minAge', $ages['minAge'])
```

当需要给同一个 Dvo 属性设置多个参数时可使用设置别名, 第一个参数为原 Dvo 属性名, 第二个参数为 属性别名, 第三个参数为属性值

> 若第三个参数传入数组类型, 则会创建一个与 Dvo 属性类型相同的数组, 如属性为 age => string, 别名 ages 传入 [1,2,3], ages 别名为 ["1","2","3"]

### 条件构建

```php
$data['sex'] = ':sex';
```

Model 将绑定 Dvo 属性 sex 于 :sex 值