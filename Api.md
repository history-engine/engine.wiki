


# 用户相关

## 登录

使用用户名和密码等里

接口地址：/user/login

接口参数：
|参数|类型|描述|
|---|---|---|
| username | string | 用户名或邮箱 |
| password | string | 密码 |

接口返回：
| 错误代码 | 含义 |
| --- | --- |
| 0 | 正常 |
| 6 | 用户名或密码为空 |
| 9 | 用户不存在或用户密码错误|

data json字段：
| 字段 | 类型 | 描述 |
| --- | --- | --- |
| jwt_token | string | jwt 认证信息 |

## 注册


# 后台

# SingleFile
## 报错HTML