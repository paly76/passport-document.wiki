# 账号中心 SSO 接入文档
**假设账号中心服务器地址是 http://passport.com/ ，应用地址是 http://client.com/**

**账号中心测试服务器地址是 http://passport.test.com/ ，开发时可以用此服务器，正式上线再切换到正式服务器**

## 前言
SSO 接入是基于 Web 的用户同步登录机制，让用户只需在一个应用登录，即可使其他通过 SSO 连接到**账号中心**的应用自动登录。

## 目录 Table of Contents
1. [在账号中心后台创建 SSO 应用](#1-在账号中心后台创建-sso-应用)
1. [SSO 登录入口](#2-sso-登录入口)
1. [应用开发 SSO 接入程序](#3-应用开发-sso-接入程序)
1. [应用开发 SSO 检查程序](#4-应用开发-sso-检查程序)
1. [附1. 微信登录并自动跳转入口](#5-附1-微信登录并自动跳转入口)

## 1. 在账号中心后台创建 SSO 应用
管理员登录 http://passport.com/admin/ssosite ，新建 SSO 应用，填写：
* 应用名称；
* 应用接入地址（由应用方提供，例如 http://client.com/sso.php ）；
* 应用 Secret；

创建成功后，把新创建的 SSO 应用 **ID** 和 **Secret** 告知应用方。

## 2. SSO 登录入口
在应用页面上放置**SSO**登录入口，让用户可经由**账号中心**登录。登录入口 URL 格式如下：
```code
http://passport.com/sso?
sso_action=login&
return_url=http://client.com
```
参数解释：
```code
sso_action		SSO 动作，可为 login 或者 logout
return_url		返回地址，登录成功后页面会跳转回此地址。
```

## 3. 应用开发 SSO 接入程序
应用经由**账号中心**登录成功之后，**账号中心**会在页面跳转之前，通过浏览器以 JSONP 方式通知当前应用，通知格式如下：
```code
GET http://client.com/sso.php?  （具体地址请参考应用接入地址）
user_id=123&
username=用户名&
email=email@domain.com&
nickname=用户昵称&
avatar=http://avatar.static.com/uploads/avatar/4d/Z9/4cCx.png&
sso_action=login&
login_type=normal&
sso_token=the_sso_token&
callback=jQueryxxxx
```
参数解释：
```code
user_id			账号中心的 user_id
username		用户名
email			用户电子邮箱
nickname		用户昵称
avatar			用户头像
sso_action		SSO 动作，可为 login 或者 logout
login_type		登录类型，可为 normal（普通登录），Mp（微信客户端，通过公众号），或者 Wechat（微信 Web，通过二维码）
sso_token		SSO 验证码，内容为：md5(md5(ID + Secret) + username)
callback		账号中心页面的 JSONP 回调函数。可将成功或失败的消息文本传回账号中心
```
应用在收到通知之后，可将该用户设为为登录状态（若不存在则创建并登录）。  
此后便可通过自身 Session 判断用户是否登录。

若收到 **sso_action**=**logout** 的通知，则将当前用户设为未登录状态。

## 4. 应用开发 SSO 检查程序
应用若非直接经由**账号中心**登录，则需要通过检查程序判断用户是否已经登录。  
检查由应用向**账号中心**通过浏览器以 JSONP 方式发起请求，请求格式如下：
```code
GET http://passport.com/sso?
site_id=ID&
sso_action=check&
sso_token=the_sso_token&
time=1448250721&
sign=the_sign_value&
callback=callback_function
```
参数解释：
```code
site_id			在第一步中获取到的 SSO 应用 ID
sso_action		SSO 动作，为固定值“check”
sso_token		SSO 验证码，内容为：md5(md5(ID + Secret))
callback		回调函数，用于处理账号中心的返回结果
time			UNIX Timestamp，有效期 10 分钟
sign			md5(md5(已排序键值对) + secret)
				已排序键值对指：
				将请求参数的键值对（参数=值，不包含 sign 本身）顺序排序，用 & 符号连接起来，形式为：
				参数1=值1&参数2=值2
```
返回值示例：
```javascript
{
	"user_id":"123",
	"username":"用户名",
	"email":"email@domain.com",
	"site_id":"1",
	"sso_token":"the_sso_token", /* 把请求的 sso_token 值原样返回 */
	"nickname":"用户昵称",
	"avatar":"http://avatar.static.com/uploads/avatar/2p/JO/1.png",
	"time":1448250721, /* UNIX Timestamp */
	"sign":"the_sign_value" /* md5(md5(已排序键值对) + secret) */
}
```
若用户未登录，则返回值为：
```json
{
	"error":true,
	"message":"no user login"
}
```

## 5. 附1. 微信登录并自动跳转入口：
微信客户端登录：
```code
http://passport.com/social/mp?return_url=返回地址
```

PC 二维码扫码登录：
```code
http://passport.com/social/wx?return_url=返回地址
```
调用此页面可自动跳转到微信登录授权页面，授权登录成功后，会自动跳转到“返回地址”，之后可使用 SSO 检查程序来检测登录情况。

## 6. 附2. 签名函数
```php
<?php
function apiSign(array $data, $secret) {
    ksort($data);
    unset($data['sign']);
    $sign = array();
    foreach ($data as $k => $v) {
        $sign[] = $k . '=' . $v;
    }
    $sign = implode('&', $sign);
    return md5(md5($sign) . $secret);
}
```