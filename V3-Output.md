# Output

## 配置

Ouput 配置于 /Protected/Config/ENV/config.php

```
//development 环境的 位置
/Protected/Config/development/config.php
```

### 配置项目

```php
'output_type' => 'json',
```

> 可选的项目包括 json / xml / html / jsonp

## 输出

推荐输出内容的位置为 *Controller* 层, Error 项目可于任意位置抛出

建议定义 Code 类于 /Protected/Common/Code.php 见 [扩展或改写 Code](#扩展或改写-Code)
```php
use Common\Code;
```

若未定义 Common\Code 则使用 Code 基类

```php
use Strawframework\Common\Code
```

```php
return new Result(状态码|错误码, '消息内容(可空)', [内容数组(可空)]);
```

### 手动指定输出

设置 第三个参数为 True 手动指定输出类型

```php
// Json 输出
return new Result(Code::SUCCESS, '', $userInfo, true)->toJson()

// xml 输出
return new Result(Code::FAIL, '', $userInfo, true)->toXml()

// html 展示
return new Result(Code::FAIL, '有个错误产生了', true)->toHtml()

// jsonp 输出
return new Result(Code::SUCCESS, '', $userInfo, true)->toJsonp([$fromParam])
```

> Jsonp 参数 $fromParam 可指定通过参数获取 JSONP 方法名，默认为 callback, 即返回 callback({JSON_TEXT}) 方法包含的 JSONP 文本, 若传入 ->toJsonp('callable') 则使用 callable({JSON_TEXT}) 返回

> html | ->toHtml() 的样式仅推荐用于错误信息展示, 如需要展示页面资源请见 [View](V3-View)

## Code

Strawframework 内置返回值位于 /Strawframework/Common/Code.php

> 所有返回 Code 除 Html 输出类型外, 均已 http code 展示 该 Code, 如 返回 return new Result(Code::SUCCESS, '', $userInfo); 则 http code 为 *200*

### 常用 Code

```php
//成功 需要取返回结果
const SUCCESS;

//成功创建 不需要返回
const CREATED;

//失败
const FAIL;

//找到内容, 但内容为空
const IS_EMPTY;

//转异步执行
const TO_ASYNC;

//未找到内容, 条件错误
const NOT_FOUND;

//账号无权限执行
const FORBIDDEN;

//不允许执行
const NOT_ALLOW;

//内部错误
const SERVER_ERROR;
```

### 扩展或改写 Code

定义 Code.php 于 /Protected/Common/Code.php 继承 Code 基类 \Strawframework\Common\Code 

```php
namespace Common;
class Code extends \Strawframework\Common\Code{
    //替换 SUCCESS
    const SUCCESS = 201;
}
```

## Dvo 输出

由 Model 查询返回的结果集将是一个 Dvo, 若需要输出该 Dvo 结果集可直接使用 Result 方法

```php
new Result(CODE, MSG, $dvo(DVO_OBJECT)); 
```

>Result 会自动解析 Dvo (调该 Dvo 的 get 方法, 批量过滤与自定义过滤器会命中) 成 Json (xml / html)

在业务逻辑中若需要对 Dvo 结果集进行变更可直接修改 Dvo Object (For/Foreach) 数组支持的方法该对象同样支持, (array)$dvo 可转换 Dvo 为数组(不建议转换)


## Error

创建任意 Error 拦截器 于 /Protected/Error/ 继承 Error 基类 \Strawframework\Base\Error

```php
/Protected/Error/User.php

<?php
namespace Error;
class User extends \Strawframework\Base\Error
```

每个 Error 拦截器可定义一个 Error code (11), 每个错误可以定义一个 Error code (01), 最终的错误显示 code 为 1101, 为区分不同业务的来源应为不同业务(Controller)创建不同的 Error 拦截器


```php
protected $code = '11';
```

> $code 为当前业务的 Error code, code = 10 为 Strawframework 保留 code

```php
//占位符 => 错误码
protected $errorCode = [
    'ID_INVALID' => '01'
];
```

申明 $errorCode 对应错误占位符 与 错误码

```php
public function __construct(string ...$msgKeyAndValue) {
    //第二个参数为语言包 
    parent::__construct($msgKeyAndValue, 'ArticleError');
}
```

> 调用父类方法时传入语言包名称, 加载语言包 /Protected/Lang/VERSION/LANG/ArticleError.php

> 语言包占位符需要与以上错误码占位符相同

```php
//Protected/Error/User.php
//错误码占位符
protected $errorCode = [
    'ID_INVALID' => '01'
];


//Protected/v0/zh_CN/UserError.php
//语言包定义
return [
    'ID_INVALID' => 'Article id %s invalid.',
];
```

创建错误语言包见 [Language Output](V3-Language#Output)

### 调用方法

```php
throw new \Error\Article('ID_INVALID', 'id'); //ID_INVALID 为占位符应在 ArticleError -> $errorCode 与 语言包 ArticleError 中存在
```

这个 Error 将返回 error_code 为 1101, 错误消息见语言包 [Language Output](V3-Language#Output)

> 有多个占位符可连续输入变量或常量

```php
throw new \Error\Article('USER_INVALID', 'userName', 'userId', ...);
```

> error_code 与 Result 中的返回的 http code 不一样, http code 代表这个请求的状态, error_code 一般位于返回体(json/xml/html) 正文代表着这个请求的具体错误原因, 有无 msg 都应能确认该错误

### 其他异常

*包括 系统级错误 / Fatal Error / 主动抛出的异常 / Strawframework 异常 会返回 _ 开头的错误信息来方便跟踪异常具体情况, _ 开头的信息在生产环境 (APP_DEBUG = false) 时不会展示, 不要利用这些信息做业务处理*

```php
throw new \Exception('Mongodb can not provide this method.');
```

使用 该方法 抛出的异常/错误, 在生产环境(APP_DEBUG = false)时不会展示消息内容, 会展示统一消息 "An error has occurred." 常用于框架内部的错误, 该方法请勿传入第二参数

```php
throw new Strawframework\Base\Error(ERROR_MSG); 
```
该方法抛出 Strawframework 内部的可显示异常或错误, 使用 error_code 10 来区分业务逻辑产生的错误


***

➡️ [Log](V3-Log)