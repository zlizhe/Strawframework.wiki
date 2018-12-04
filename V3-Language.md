# Language

## 配置

配置于 /Protected/Config/ENV/config.php

```
//development 环境的 位置
/Protected/Config/development/config.php
```

### 配置项目

默认语言

```
'default_lang' => 'zh_CN',
```

## Output

### 语言配置

配置于 /Protected/Lang/VERSION/LANG/NAME.php

```
/Protected/v0/zh_CN/UserError.php
```

**Error 语言包约定**

Error 语言包以 Error名称+Error 命名, 如 User 的语言包为 UserError.php, 如果拦截错误见 [Error 拦截器](V3-Output#Error)


> 其中 VERSION 与 Controller 相同, LANG 取系统语言, 若该语言所需语言包不存在则调用配置项目 default_lang 语言包, 所以必须至少保证 default_lang 语言包存在

语言包直接返回一个 占位符 => 语言(可含%s,%d,%f等占位符) 数组

```php
return [
    'SEX_INVALID' => 'Input sex %s not in %s.',
    'AGE_INVALID' => 'Input age %d invalid.',
    'MODIFY_PARAM_INVALID' => 'Modify param %s can not found in %s and %s on room %d.',
];
```

**Error 语言包占位符需要与错误码占位符完全相同   [Error 拦截器](V3-Output#Error)**