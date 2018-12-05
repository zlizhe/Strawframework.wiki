## Form

支持的 Http Method

|方法名|说明|其他
|-|-|-
|get|查询类接口|通过 get 方法取值
|post|新增类接口|通过 post 方法取值
|put|编辑类接口|通过 get 方法取条件值 put body 取编辑内容
|delete|删除类接口|通过 get / delete body (批量等内容多时) 方法取条件值 

*post / put / delete 传值时需要通过 x-www-form-urlencoded 编码*

> Content-Type:"application/x-www-form-urlencoded"

post / put 方法支持二进制文件传送

Token 等公共验证方法放入 Header 中传送

## Json

待添加

## Url 构建

```
/VERSION/CONTROLLER/ROUTER
```

Version 为业务定义, Controller 为控制器名称, Router 为 Controller Router

Example

* 获取一个新的用户

```
GET /v0/user?id=5bfd52f652c0ce084a1c3682
```

* 添加新用户

```
POST /v0/user
[{"key":"user_name","value":"小红123","description":""},{"key":"sex","value":"female","description":""},{"key":"age","value":"13","description":""}]
```

* 编辑用户信息

```
PUT /v0/user?id=5bfd52f652c0ce084a1c3682
[{"key":"user_name","value":"小光1"}]
```

* 删除用户

```
DELETE /v0/user?id=5bfd52f652c0ce084a1c3682
[可以使用 body 传送]
[{"id":"5bfd52f652c0ce084a1c3682"}]
```


***

➡️ [Router Controller](V3-Router-Controller)