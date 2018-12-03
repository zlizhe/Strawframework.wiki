# Output

## 配置

Ouput 配置于 /Protected/Config/ENV/config.php

```
//development 环境的 位置
/Protected/Config/development/config.php
```

### 配置项目

```
'output_type' => 'json',
```

> 可选的项目包括 json / xml / html / jsonp

## 输出

推荐输出内容的位置为 Controller 层, Error 项目可于任意位置抛出

建议定义 Code 类于 /Protected/Common/Code.php 见 [扩展或改写 Code](#扩展或改写-Code)
```
use Common\Code;
```

若未定义 Common\Code 则使用 Code 基类

```
use Strawframework\Common\Code
```

```
return new Result(状态码|错误码, '消息内容(可空)', [内容数组(可空)]);
```

### 手动指定输出

```
// Json 输出
return new Result(Code::SUCCESS, '', $userInfo)->toJson()

// xml 输出
return new Result(Code::FAIL, '', $userInfo)->toXml()

// html 展示
return new Result(Code::FAIL, '有个错误产生了')->toHtml()

// jsonp 输出
return new Result(Code::SUCCESS, '', $userInfo)->toJsonp([$fromParam])
```

> Jsonp 参数 $fromParam 可指定通过参数获取 JSONP 方法名，默认为 callback, 即返回 callback({JSON_TEXT}) 方法包含的 JSONP 文本, 若传入 ->toJsonp('callable') 则使用 callable({JSON_TEXT}) 返回

> html | ->toHtml() 的样式仅推荐用于错误信息展示, 如需要展示页面资源请见 [View](V3-View)

## Code

Strawframework 内置返回值位于 /Strawframework/Common/Code.php

> 所有返回 Code 除 Html 输出类型外, 均已 http code 展示 该 Code, 如 返回 return new Result(Code::SUCCESS, '', $userInfo); 则 http code 为 *200*

### 常用 Code

```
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

```
namespace Common;
class Code extends \Strawframework\Common\Code{
    //替换 SUCCESS
    const SUCCESS = 201;
}
```

## Error