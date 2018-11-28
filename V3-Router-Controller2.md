

## Router Controller

文件位于 Controller/VERSION/NAME.php

继承 Strawframework\Base\Controller

* Controller 类必须携带注释 @Ro

```
@Ro(name='Article')
```

> 该 Class 下所有 Action 需使用的传入值于 Ro/VERSION/Article 处申明

* 每个 Function 若用于 Router Action 必须申明为 **public** 并携带 @request 注释

```
@Request(uri='/article', target='get')
```

**必填** 最终访问 URL GET */version/controller/article*

> 支持 get post put delete

```
@Required(column='id,title')
```

**可选** 本访问必填字段申明, 逗号分割多个字段, 字段名应为 **Ro 处申明的名称, 非实际传入字段名** (非常重要, 如字段名下划线分割(first_name) Ro 字段名驼峰法表示(firstName), 在这里必须使用 Ro 字段名(firstName) 来申明为必填字段)

### 获取传入值 Ro

```
$this->getRequests(); //含有所有可用并已传入值的 Request Object 
```

```
$this->getRequests()->getColumnName(); //指定名称获取每个字段值
$this->getRequests()->getFirstName(); //获取上例中的 first_name 传入字段
```
>仅 Controller 内可获取
