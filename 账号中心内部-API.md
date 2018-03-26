# 账号中心内部 API
假设 **账号中心服务器** 地址是 **https://passport.com/**，**应用服务器** 地址是 **http://app.com/**，**第三方应用** 地址是 **http://client.com**

**注意**
* 本系列 API 仅供内部使用，不对外公开。
* 本系列 API 设计用于被 **应用服务器** 调用，禁止从客户端发起请求。

## 目录 Table of Content
1. [解析 Access Token 获取 User Info](#1-解析-access-token-获取-user-info)
1. [根据 Username 获取 User Info](#2-根据-username-获取-user-info)
1. [根据 Client Id 获取 Client Info](#3-根据-client-id-获取-client-info)
1. [获取第三方支付渠道列表](#4%E8%8E%B7%E5%8F%96%E7%AC%AC%E4%B8%89%E6%96%B9%E6%94%AF%E4%BB%98%E6%B8%A0%E9%81%93%E5%88%97%E8%A1%A8)

## 1. 解析 Access Token 获取 User Info
第三方客户端与 **应用服务器** 之间可用 **Access Token** 进行用户验证，本接口用于解析 **Access Token** 信息。

	GET https://passport.com/internal-resource/user-info
	access_token=the_access_token&
	app=INTERNAL-app-id
	time=1432807337&
	sign=the_sign_value

参数说明：

	access_token			客户端从 OAuth 服务器获取到，并传递给应用服务器的 Access Token
	app						应用与账号中心约定的，以大写“INTERNAL-”开头的 APP ID
	time					UNIX 时间戳，10分钟内有效
	sign					请求签名，生成规则为：md5(access_token + app + time + secret)，其中 secret 为 INTERNAL-app-id 对应的 APP Secret

返回值：

```json
{
    "id":"1000",
    "passport_id":"1000",
    "username":"username",
    "email":"email@domain.com",
    "mobile":"13579246801",
    "avatar":"http://passport.com/uploads/avatars/xxx.png",
    "nickname":"用户昵称",
    "social":false,
    "client_info":{
        "id":"the_client_id",
        "secret":"the_client_secret",
        "name":"客户端/游戏名称",
        "endpoint":"http://client.com/",
        "scopes":{
            "userinfo":"您的用户信息，包括昵称，EMail和头像等；"
        }
    }
}
```

错误返回值：

```json
{
    "error":"invalid_request",
    "error_description":"Invalid sign."
}
```

## 2. 根据 Username 获取 User Info

	GET https://passport.com/internal-resource/user-info-by-username
	app=INTERNAL-app-id&
	time=1432807337&
	username=username&
	sign=the_sign_value

参数说明：

	app					应用与账号中心约定的，以大写“INTERNAL-”开头的 APP ID
	time					UNIX 时间戳，10分钟内有效
	username			需要获取用户信息的 username
	sign					请求签名，生成规则为：md5(app + time + username + secret)，其中 secret 为 INTERNAL-app-id 对应的 APP Secret

成功时返回：

```json
{
    "id":"1000",
    "passport_id":"1000",
    "username":"username",
    "email":"email@domain.com",
    "mobile":"13579246801",
    "avatar":"http://passport.com/uploads/avatars/xxx.png",
    "nickname":"用户昵称",
    "social":false
}
```

## 3. 根据 Client Id 获取 Client Info

	GET https://passport.com/internal-resource/client-info-by-clientId
	app=INTERNAL-app-id&
	client=INTERNAL-app-id&
	time=1432807337&
	sign=the_sign_value

参数说明：

	client					需要获取的 client 的 app id
	app					应用与账号中心约定的，以大写“INTERNAL-”开头的 APP ID
	time					UNIX 时间戳，10分钟内有效
	sign					请求签名，生成规则为：md5(app + client + time + secret)，其中 secret 为 INTERNAL-app-id 对应的 APP Secret

成功时返回：

```json
{
    "client_info": {
        "entity_id": 37,
        "id": "the_client_id",
        "secret": "the_client_secret",
        "name": "客户端/游戏名称",
        "status": "normal",
        "created_at": "2017-06-01 06:29:49",
        "updated_at": "2017-06-01 06:29:49",
        "endpoint": "http://lo.newpay/admin/auth/access",
        "raw_scopes": {
            "5": {
            "id": 5,
            "scope": "admin",
            "name": "admin",
            "description": "admin2",
            "created_at": "2016-05-18 10:31:24",
            "updated_at": "2016-08-29 04:03:33",
            "scope_id": 5
            }
        },
        "scopes": {
            "admin": "admin2"
        },
        "metadata": {
            "Acfun_app_secret": "",
            "Anzhi_app_secret": "",
            "Appgame_app_secret": "the_client_secret",
            "Appgame_pay_callback_version": "1.1",
            "Appgame_reyun_android_appid": "",
            "Appgame_reyun_ios_appid": "",
            "Appgame_server_secret": "",
            "Apple_bundle_id": "",
            "Apple_production_mode": "",
            "Apple_sandbox_accounts": "",
            "Apple_shared_secret": "",
            "Baidu_app_key": "",
            "Baidu_app_secret": "",
            "Ccplay_app_secret": "",
            "Coolpad_app_key": "",
            "Coolpad_pay_key": "",
            "Dianyou_security_key": "",
            "disabled_providers": "",
            "Douyu_server_secret": "",
            "Douyu2_app_secret": "",
            "Downjoy_app_key": "",
            "Downjoy_payment_key": "",
            "Duoku_app_secret": "",
            "Egame_app_key": "",
            "Egame_client_id": "",
            "Egame_client_secret": "",
            "Facebook_app_secret": "",
            "Ftnn_app_secret": "",
            "Gm88_payment_notify_key": "",
            "Google_google_play_developer_public_key": "",
            "Haima_app_secret": "",
            "Huo_app_key": "",
            "Jinli_app_key": "",
            "Jinli_private_key": "",
            "Jinli_public_key": "",
            "Jinli_secret_key": "",
            "Jiqu_cp_key": "",
            "Jolo_private_key": "",
            "Jolo_public_key": "",
            "Kaopu_secret_key": "",
            "Kugou_pay_key": "",
            "launch_control_begin_time": "",
            "launch_control_white_list": "",
            "Lenovo_private_key": "",
            "Mayi_app_key": "",
            "Meizu_app_secret": "",
            "Mgtv_app_key": "",
            "Nubia_app_key": "",
            "Nubia_secret_key": "",
            "Oefsy_secret_key": "",
            "Qidian_app_login_key": "",
            "Qidian_app_pay_key": "",
            "Qihoo360_app_secret": "",
            "Quanmin_secret_key": "",
            "Quick_callback_key": "",
            "Quick_md5_key": "",
            "Sogou_app_secret": "",
            "Sogou_pay_key": "",
            "Stargame_public_key": "",
            "Tongbulv_supplier_id": "",
            "Tongbulv_supplier_key": "",
            "Tt_app_secret": "",
            "Tt_charge_key": "",
            "Tt_game_id": "",
            "Uc_apikey": "",
            "universal_password": "",
            "Vivo_cp_key": "",
            "X7sy_app_key": "",
            "X7sy_public_key": "",
            "Xiaomi_app_secret": "",
            "Xmwan_client_id": "",
            "Xmwan_client_secret": "",
            "Yayawan_game_key": "",
            "Yayawan_game_secret": "",
            "Yayawan_payment_key": "",
            "Yijie_app_secret": "",
            "Youku_pay_key": "",
            "Ysdk_area_url": "",
            "Ysdk_currency_ratio": "",
            "Ysdk_gift_deliver_url": "",
            "Ysdk_gift_deliver_v2_url": "",
            "Ysdk_gift_is_debug": "",
            "Ysdk_qq_app_id": "",
            "Ysdk_qq_app_key": "",
            "Ysdk_user_url": "",
            "Yuanzheng_public_key": "",
            "Zszst_secret_key": ""
        }
    }
}
```

失败时返回：

```json
{
    "error":"invalid_request",
    "error_description":"Invalid sign."
}
```

## 4.获取第三方支付渠道列表

	GET https://passport.com/internal-resource/providers
	app=INTERNAL-app-id&
	time=1432807337&
	sign=the_sign_value

参数说明：

	app					应用与账号中心约定的，以大写“INTERNAL-”开头的 APP ID
	time					UNIX 时间戳，10分钟内有效
	sign					请求签名，生成规则为：md5(app + client + time + secret)，其中 secret 为 INTERNAL-app-id 对应的 APP Secret

成功时返回：

```json
{
  "status": "success",
  "list": [
    {
      "code": "Weixin",
      "name": "微信二维码",
      "enabled": true
    },
    {
      "code": "Mp",
      "name": "微信公众号",
      "enabled": true
    },
    {
      "code": "Appgame",
      "name": "",
      "enabled": true
    },
    {
      "code": "Qihoo360",
      "name": "奇虎360",
      "enabled": true
    },
    {
      "code": "Baidu",
      "name": "百度",
      "enabled": true
    },
    {
      "code": "Xiaomi",
      "name": "小米",
      "enabled": true
    },
    {
      "code": "Huawei",
      "name": "华为",
      "enabled": true
    },
    {
      "code": "Yingyongbao",
      "name": "应用宝 MSDK ",
      "enabled": true
    },
    {
      "code": "Uc",
      "name": "九游 UC",
      "enabled": true
    },
    {
      "code": "Weibo",
      "name": "微博",
      "enabled": true
    },
    {
      "code": "Qq",
      "name": "腾讯QQ",
      "enabled": true
    },
    {
      "code": "Oppo",
      "name": "OPPO",
      "enabled": true
    },
    {
      "code": "Vivo",
      "name": "VIVO",
      "enabled": true
    },
    {
      "code": "Wandoujia",
      "name": "豌豆荚",
      "enabled": true
    },
    {
      "code": "Jinli",
      "name": "金立",
      "enabled": true
    },
    {
      "code": "Lenovo",
      "name": "联想",
      "enabled": true
    },
    {
      "code": "Coolpad",
      "name": "酷派手机",
      "enabled": true
    },
    {
      "code": "Meizu",
      "name": "魅族",
      "enabled": true
    },
    {
      "code": "Ftnn",
      "name": "4399",
      "enabled": true
    },
    {
      "code": "Anzhi",
      "name": "安智",
      "enabled": true
    },
    {
      "code": "Songguo",
      "name": "松果",
      "enabled": true
    },
    {
      "code": "Pyw",
      "name": "朋友玩",
      "enabled": true
    },
    {
      "code": "Xtone",
      "name": "87873",
      "enabled": true
    },
    {
      "code": "Pptv",
      "name": "PPTV",
      "enabled": true
    },
    {
      "code": "Downjoy",
      "name": "当乐",
      "enabled": true
    },
    {
      "code": "Kaopu",
      "name": "靠谱",
      "enabled": true
    },
    {
      "code": "Kugou",
      "name": "酷狗",
      "enabled": true
    },
    {
      "code": "Ysdk",
      "name": "应用宝 YSDK",
      "enabled": true
    },
    {
      "code": "Gfan",
      "name": "机锋",
      "enabled": true
    },
    {
      "code": "Guopan",
      "name": "果盘",
      "enabled": true
    },
    {
      "code": "Kuaifa",
      "name": "快发",
      "enabled": true
    },
    {
      "code": "Ouwan",
      "name": "偶玩",
      "enabled": true
    },
    {
      "code": "Muzhiwan",
      "name": "拇指玩",
      "enabled": true
    },
    {
      "code": "Sina",
      "name": "新浪",
      "enabled": true
    },
    {
      "code": "Sogou",
      "name": "搜狗",
      "enabled": true
    },
    {
      "code": "Letv",
      "name": "乐视",
      "enabled": true
    },
    {
      "code": "Iqiyi",
      "name": "爱奇艺",
      "enabled": true
    },
    {
      "code": "Haima",
      "name": "海马玩",
      "enabled": true
    },
    {
      "code": "Zhuoyi",
      "name": "卓易",
      "enabled": true
    },
    {
      "code": "Youku",
      "name": "优酷",
      "enabled": true
    },
    {
      "code": "Apple",
      "name": "Apple",
      "enabled": true
    },
    {
      "code": "Yayawan",
      "name": "丫丫玩",
      "enabled": true
    },
    {
      "code": "Zszst",
      "name": "07073",
      "enabled": true
    },
    {
      "code": "Nubia",
      "name": "拇指玩",
      "enabled": true
    },
    {
      "code": "Yuanzheng",
      "name": "远征",
      "enabled": true
    },
    {
      "code": "Ccplay",
      "name": "虫虫",
      "enabled": true
    },
    {
      "code": "Jiqu",
      "name": "极趣",
      "enabled": true
    },
    {
      "code": "Oefsy",
      "name": "185手游",
      "enabled": true
    },
    {
      "code": "Mayi",
      "name": "火星蚂蚁",
      "enabled": true
    },
    {
      "code": "Facebook",
      "name": "Facebook",
      "enabled": true
    },
    {
      "code": "Google",
      "name": "Google",
      "enabled": true
    },
    {
      "code": "Duoku",
      "name": "百度多酷",
      "enabled": true
    },
    {
      "code": "Dianyou",
      "name": "点游",
      "enabled": true
    },
    {
      "code": "Migu",
      "name": "咪咕",
      "enabled": true
    }
  ]
}
```

失败时返回：

```json
{
    "error":"invalid_request",
    "error_description":"Invalid sign."
}
```
