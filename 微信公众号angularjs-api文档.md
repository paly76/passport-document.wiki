# 微信公众号angularjs api文档

```code
正式服务器地址是 http://sdk.4gvv.com/wechat/api/
api接口全部为小写
```

返回json格式参考:
```code
{
   "error":0,   -  错误代码,非0为失败/错误
   "msg":"", - 错误信息
   "result":"",  -  返回结果数组
}
```

常用错误码:
```code
{
   0    - 没错误
   1000 - access token 不正确或未正常登陆
   2000 - 内部服务器错误
   3101  - 礼包不存在
   3102  - 礼包已领完
}
```


## 目录
1. [绑定列表](#1-bindList)
2. [用户解绑](#2-unbind)
3. [切换用户](#3-switch)
4. [默认用户](#4-default)
5. [绑定用户](#5-bind)
6. [更改密码](#6-pass)
7. [游戏列表](#7-games)
8. [礼包列表](#8-package)
9. [礼包详情](#9-package-info)
10. [领取礼包](#10-package-rec)
11. [我的礼包](#11-my-package)
12. [热门游戏](#12-games)
13. [游戏详情](#13-games-info)
14. [订单列表](#14-orders)
15. [用户详情](#15-account-info)
16. [地区列表](#16-account-area)
17. [更新用户资料](#17-account-updateInfo)
18. [绑定和解绑手机](#18-account-bind-mobile)
19. [修改邮箱] (#19-account-email)
20. [实名认证](#20-account-identi)
21. [找回密码](#21-account-findpass)
22. [手机注册](#22-account-mobilereg)


<a name="1-bindList"></a>
## 1. 绑定列表

名称：
```code
user/bindList
```
参数：
```code
page - 页数
size - 每页数量
```

返回：
```code
{
      error: 0,
      result: {
            totalPage: 2,
      packages: [
            {
                  id: 2,
                  passport_name: "用户名称",
                  is_default: "是否默认账户",
                  status: "是否绑定"
            }
            ]
      }
}
```

<a name="2-unbind"></a>
## 2. 用户解绑

名称：
```code
user/unbind
```

参数：
```code
bindId - 绑定id
```

返回：
```code
{
      error: 0,
      msg:'解绑成功'
}
```

<a name="3-switch"></a>
## 3. 切换用户

名称：
```code
user/switchUser
```

参数：
```code
bindId - 绑定id
```

返回：
```code
{
      error: 0,
      msg:'切换成功'
}
```

<a name="4-default"></a>
## 4. 默认用户

名称：
```code
user/switchUser
```

参数：
```code
无
```

返回：
```code
{
      error: 0,
      result: {
            id: '绑定id', 
            passport_name: "绑定用户名"  ,
            wx_nickname:"微信昵称",
            wx_avatar:"微信头像"
      }
}
```

<a name="5-bind"></a>
## 5. 绑定用户

名称：
```code
user/bind
```

参数：
```code
username - 用户名
password - 密码
```

返回：
```code
{
      error: 0,
      msg:'绑定成功'
}
```

<a name="6-pass"></a>
## 6. 更改密码

名称：
```code
user/changePass
```

参数：
```code
old - 旧密码
new - 新密码
```

返回：
```code
{
      error: 0,
      msg:'修改成功'
}
```


<a name="7-games"></a>
## 7. 游戏列表

名称：
```code
package/games
```

参数：
```code
无
```

返回：
```code
{
error: 0,
result: [
      {
            name: "游戏名",
            appkey: "游戏id"
      }
]
}
```

<a name="8-package"></a>
## 8. 礼包列表

名称：
```code
package
```
参数：
```code
page - 页数
size - 每页数量
```

返回：
```code
{
      error: 0,
      result: {
            totalPage: 2,
      packages: [
            {
                  id: 2,
                  name: "礼包名称",
                  info: "礼包介绍",
                  total: 2,    -   礼包数量
                  use: 0,      -   已领礼包数量
                  use_way: "",   -   礼包使用方法
                  start_time: 1510329600,   -   开始时间
                  end_time: 1511539200,     -  结束时间
                  status: 1      -     状态,0-可以领取,1-已领取,4-不符合领取条件,9-已领完,2-未开始,3-已结束
                  icons: "游戏icon",
                  game_name: "游戏名称",
                  down_url: "游戏下载地址"
            }
            ]
      }
}
```

<a name="9-package-info"></a>
## 9. 礼包详情

名称：
```code
package/info
```

参数：
```code
package_id - 礼包id
```

返回：
```code
{
      error: 0,
      result: {
            info: {
                  id: 1,
                  name: "礼包名称",
                  info: "礼包介绍",
                  total: 3, - 礼包数量
                  use: 0, - 已领礼包数量
                  use_way: "使用方法",
                  start_time: "2017-11-07 00:00:00", - 开始时间
                  end_time: "2017-11-15 00:00:00", - 结束时间
                  use_status: "剩余100%"  -   剩余百分比
                  codes: [
                        ""   -  礼包码数组,没领取过的返回空
                  ],
                  games:{
                        name:'游戏名称',
                        icons:'游戏icon',
                        down_url:'游戏下载地址,没有返回空',
                  }
            }
      }
}
```

<a name="10-package-rec"></a>
## 10. 领取礼包

名称：
```code
package/recPackage
```

参数：
```code
package_id - 礼包id
```

返回：
```code
{
      error: 0,
      result: {
            status: 1,  -   是否领取成功,1为成功
            codes: [
                        ""   -  礼包码数组,没领取过的返回空
                  ]
      }
}
```

<a name="11-my-package"></a>
## 11. 我的礼包

名称：
```code
package/myPackage
```
参数：
```code
page - 页数
size - 每页数量
```

返回：
```code
{
      error: 0,
      result: {
            totalPage: 2,
      packages: [
            {
                  id: 2,
                  name: "礼包名称",
                  info: "礼包介绍",
                  time: 2017-10-11,    -   领取时间
                  code: "礼包码",  
                  icons: "游戏icon",
                  game_name: "游戏名称",
                  down_url: "游戏下载地址"
            }
            ]
      }
}
```

<a name="12-games"></a>
## 12. 热门游戏

名称：
```code
games
```
参数：
```code
page - 页数
size - 每页数量
```

返回：
```code
{
      error: 0,
      result: {
            totalPage: 2,
      packages: [
            {
                  id: 2,
                  short_name: "游戏名称",
                  wx_banner: "图片url"
            }
            ]
      }
}
```

<a name="13-games-info"></a>
## 13. 游戏详情

名称：
```code
games/info
```
参数：
```code
game_id - 游戏id
```

返回：
```code
{
      error: 0,
      result: {
            short_name: "游戏名称",
            icons: "游戏icons",
            one_word: "一句话",
            down_url: "下载链接",
            info: "游戏内容",
      }
}
```

<a name="14-orders"></a>
## 14. 订单列表

名称：
```code
orders
```
参数：
```code
position - 起始标志,默认为0
size - 每页数量
game_id - 游戏id,默认all
```

返回：
```code
{
      error: 0,
      result: {
            position: 2, #下一页的标记位置,默认为0
            packages: [
                  {
                        appgame_order_id: "订单id",
                        client_name: "游戏名称",
                        product_name: "产品名称",
                        amount: 金额,
                        payment_method: "支付方式",
                        status: "complete", #状态,complete-支付成功,pending-正在支付
                        created_at: "2017-09-05 16:33:57",
                        completed_at: "2017-09-05 16:33:58"
                  }
            ]
      }
}
```

<a name="15-account-info"></a>
## 15. 用户资料

名称：
```code
account/info
get 方式
```
参数：
```code
参数无
```

返回：
```code
{
      error: 0,
      result: {
            id: "1016143",
            passport_id: "1016143",
            username: "用户名",
            email: "邮箱地址",
            mobile: "手机号",
            avatar: "头像地址",
            nickname: "昵称",
            sex: 0, - 性别
            province: 0, - 省份id
            province_name: "未知", - 省份名称
            city: 0, - 城市id
            city_name: "未知", - 城市名称
            description: "", - 签名
            social: false,
            social_id: "",
            identification: false - 是否实名认证
      }
}
```

<a name="16-account-area"></a>
## 16. 地区列表

名称：
```code
account/area
```
参数：
```code
provinceId - 省份id,默认为0,为0标识获取省份列表,非0获取城市列表
```

返回：
```code
{
      error: 0,
      result:  [
                  {
                        id: "1",
                        name: "北京市"
                  }
            ]
}
```

<a name="17-account-updateInfo"></a>
## 17. 更新用户资料

名称：
```code
account/info
post 方式
```
参数：
```code
provinceId - 省份id
cityId - 城市id
nickname - 昵称
sex - 性别，可选值（ 0：未知； 1：男； 2：女）
description - 个性签名
```

返回：
```code
{
      error: 0,
      result: "success"
}
```



<a name="18-account-bind-mobile"></a>
## 18. 绑定和解绑用户手机

名称：
```code
account/bindMobile - 绑定手机
account/unBindMobile - 解绑手机
```
参数：
```code
mobile - 手机号
step - send_code-发送验证码,verify_mobile_captcha-验证验证码
code - 验证码,发送验证码时不用传
注:前缀为179123456的手机号的验证码为1791
```

返回：
```code
{
      error: 0,
      result: "success"
}
```

<a name="19-account-email"></a>
## 19. 修改邮箱

名称：
```code
account/email
```
参数：
```code
email - 邮箱地址
OAuth 服务器发送修改邮箱链接到新邮箱，用户进入新邮箱，点击链接，输入登录密码即可完成修改邮箱。
```

返回：
```code
{
      error: 0,
      result: "success"
}
```

<a name="20-account-identi"></a>
## 20. 实名认证

名称：
```code
account/identification
```
参数：
```code
real_name - 真实姓名
identification_type - 认证类型,暂时只有1-身份证
identification_number - 身份证号码
```

返回：
```code
{
      error: 0,
      result: "success"
}
```

<a name="21-account-findpass"></a>
## 21. 找回密码

名称：
```code
account/findPass
```
参数：
```code
获取验证码
step - send_code
mobile - 手机号

验证验证码
step - verify_mobile_captcha
mobile - 手机号
captcha - 验证码

设置新密码
step - mobile_change_password
mobile - 手机号
captcha - 验证码
password - 新密码
password_confirmation - 密码二次确认

流程:发送验证码 - 验证验证码 - 设置新密码
```

返回：
```code
{
      error: 0,
      result: "success"
}
```

<a name="22-account-mobilereg"></a>
## 22. 手机注册

名称：
```code
account/mobileReg
```
参数：
```code
发送验证码
step - send_code
mobile - 手机号

验证验证码
step - verify_mobile_captcha
mobile - 手机号
captcha - 验证码

修改密码
step - mobile_register
mobile - 手机号
initial_password - 返回的初始密码
password - 新密码

流程:发送验证码 - 验证验证码 - 设置新密码
```

返回：
```code
{
      error: 0,
      result: "success"
}
```

验证验证码成功返回：
```code
{
      error: 0,
      result: {
            "initial_password":"初始密码"
      }
}
```

