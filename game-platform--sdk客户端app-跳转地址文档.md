# sdk客户端app 跳转地址文档

```code
正式服务器地址是 http://sdk.4gvv.com/jump/
api接口全部为小写
```

返回json格式参考:
```code
{
   "error":0,   -  错误代码,非0为失败/错误,成功显示h5页面,不成功返回json
   "msg":"", - 错误信息
}
```

常用错误码:
```code
{
   0    - 没错误
   1000 - access token 不正确或未正常登陆
   2000 - 内部服务器错误
}
```


## 目录
1. [礼包](#1-package)
2. [活动](#2-active)
3. [攻略](#3-raiders)
4. [客服](#4-services)
5. [sdk初始化](#5-sdkInit)


<a name="1-package"></a>
## 1. 礼包

名称：
```code
welfare-gift
```
参数：
```code
access_token - 用户token
game_id - 游戏id
server_id - 服务器id
server_name - 服务器名称
role_id - 角色id
role_name - 角色名称

```

<a name="2-active"></a>
## 2. 活动

名称：
```code
artice-index
```
参数：
```code
access_token - 用户token
game_id - 游戏id
server_id - 服务器id
server_name - 服务器名称
role_id - 角色id
role_name - 角色名称

```

<a name="3-raiders"></a>
## 3. 攻略

名称：
```code
artice-raiders
```
参数：
```code
access_token - 用户token
game_id - 游戏id
server_id - 服务器id
server_name - 服务器名称
role_id - 角色id
role_name - 角色名称

```


<a name="4-services"></a>
## 4. 客服

名称：
```code
services-index
```
参数：
```code
access_token - 用户token
game_id - 游戏id
server_id - 服务器id
server_name - 服务器名称
role_id - 角色id
role_name - 角色名称

```

<a name="5-sdkInit"></a>
## 5. sdk初始化

名称：
```code
http://sdk.4gvv.com/sdkInit
```
参数：
```code
appkey - 游戏appid
```

返回：
```code
{
      visitor_time: 15   -   游客提醒时间
}
```