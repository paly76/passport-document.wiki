# 游戏母包 SDK 支付文档

**假设支付系统服务器地址是 https://pay.com/ ，OAuth 服务器地址是 https://passport.com/ ，开发商（CP）的服务器地址是 http://game-cp.com/**

**测试服务器地址是 http://pay.test.com/ 和 http://passport.test.com/ ，开发时可以用此服务器，正式上线再切换到正式服务器**

## 如何生成请求签名（Sign）
将所有参数键值对（不包含 **sign** 本身）按照字母顺序排序，用 **&** 符号连接起来，计算出 MD5 值，连接上开发商的 OAuth 秘钥（即 **client_secret** ）再次计算 MD5 值即为签名值：  
md5(md5("参数1=值1&参数2=值2")+秘钥)
> 务必注意： 签名的参数和值为原值，不能进行 urlencode 等操作


## 关于订单号
本文档提及的订单号有两种，请勿混淆：
* 开发商生成的订单号，参数名为 **trade_id**；
* 支付系统生成的订单号，参数名为 **appgame_order_id**；

## 目录 Table of Content
1. [渠道支付（ProviderPay）](#1-渠道支付providerpay)
1. [渠道配置信息 provider_config](#2-渠道配置信息-provider_config)
1. [安智订单查询](#3-安智订单查询)
1. [YSDK 客户端回调](#4-ysdk-客户端回调)
1. [Google 客户端回调](#5-Google-客户端回调)
1. [渠道支付错误码](#6-渠道支付错误码)

## [附录](#附录-appendix)
A1. [货币代码（Currency Codes）](#a1-货币代码currency-codes)

## 1. 渠道支付（ProviderPay）

渠道标识（ provider ）包含：

```
1.        Appgame
2.  奇虎360     Qihoo360
3.  百度        Baidu
4.  华为        Huawei
5.  小米        Xiaomi
6.  应用宝      Yingyongbao
7.  UC         Uc
8.  Oppo       Oppo
9.  Vivo       Vivo
10.  豌豆荚      Wandoujia
11.  金立        Jinli
12.  联想        Lenovo
13.  酷派        Coolpad
14.  魅族        Meizu
15.  4399        Ftnn
16.  安智        Anzhi
17.  松果        Songguo
18.  朋友玩       Pyw
19.  87873       Xtone
20.  当乐       Downjoy
21.  靠谱       Kaopu
22.  Pptv       Pptv
23.  酷狗       Kugou
24.  腾讯Ysdk      Ysdk
25.  机锋      Gfan
26.  果盘      Guopan
27.  拇指玩    Muzhiwan
28.  新浪    Sina
29.  搜狗     Sogou
30.  爱奇艺   Iqiyi
31.  乐视     Letv
32.  海马玩   Haima
33.  卓易     Zhuoyi
34.  优酷     Youku
35.  丫丫玩     Yayawan
36.  07073     Zszst
37.  努比亚     Nubia
38.  远征      Yuanzheng
39.  虫虫      Ccplay
40.  极趣      Jiqu
41.  185手游   Oefsy
42.  火星蚂蚁   Mayi
43.  百度多酷   Duoku
44.  Google   Google
45.  点游     Dianyou
46.  咪咕     Migu
47.  怪猫     Gm88
48.  布卡     Tongbulv
49.  A站      Acfun
50.  阅文     Qidian
51.  芒果TV   Mgtv
52.  小7     x7sy
52.  小7 新版本   x7sy2
53.  TT     Tt
54.  QuickSDK  Quick
55.  斗鱼    Douyu
56.  今日头条    Toutiao
57.  星游传媒    Stargame
58.  斗鱼2    Douyu2
59.  爱游戏   Egame
60.  爱乐    Huo
61.  熊猫玩   Xmwan
62.  全民游戏  Quanmin
63.  易接   Yijie
64.  聚乐   Jolo
65.  三星   Samsung
66.  泡椒   Paojiao
67.  惠游   Huiyou
68.  游娱   Youai
69.  七匣子 Qixz
70.  花生 Huashy
71.  迈得道格 smartinfo
72.  爱应用  Iapps
73.  大象  Daxgame
74.  浩动  Eagle
75.  爱玩堂  Play800
76.  一玩   Yiwan
77.  乐嗨嗨  Lehihi
78. 啪啪游戏厅  Xygame
79. 腾讯精品 Msdk
80. 夜神 Yeshen
81. 漫画人 Manhuaren
```

渠道回调地址(注意有些渠道可能不支持ssl)：

```
1. 奇虎360     http://pay.test.com/api/providerPay/qihoo360Callback
2. 百度        http://pay.test.com/api/providerPay/baiduCallback
3. 华为        http://pay.test.com/api/providerPay/huaweiCallback
4. 小米        http://pay.test.com/api/providerPay/xiaomiCallback
5. 应用宝      无
6. UC         http://pay.test.com/api/providerPay/ucCallback
7. Oppo       http://pay.test.com/api/providerPay/oppoCallback
8. Vivo       http://pay.test.com/api/providerPay/vivoCallback
9. 豌豆荚      http://pay.test.com/api/providerPay/wandoujiaCallback
10. 金立      http://pay.test.com/api/providerPay/jinliCallback
11. 联想      http://pay.test.com/api/providerPay/lenovoCallback
12. 酷派      http://pay.test.com/api/providerPay/coolpadCallback
13. 魅族      http://pay.test.com/api/providerPay/meizuCallback
14. 4399     http://pay.test.com/api/providerPay/ftnnCallback
15. 安智      http://pay.test.com/api/providerPay/anzhiCallback/<client_id> （需根据不同游戏修改 <client_id>）
16. 松果      http://pay.test.com/api/providerPay/songguoCallback
17. 朋友玩    http://pay.test.com/api/providerPay/pywCallback
18. 87873    http://pay.test.com/api/providerPay/xtoneCallback
19. 当乐     http://pay.test.com/api/providerPay/downjoyCallback
20. 靠谱     http://pay.test.com/api/providerPay/kaopuCallback
21. Pptv     http://pay.test.com/api/providerPay/pptvCallback
22. 酷狗     http://pay.test.com/api/providerPay/kugouCallback
23. 腾讯Ysdk http://pay.test.com/api/providerPay/ysdkCallback (客户端发起）
24. 机锋     http://pay.test.com/api/providerPay/gfanCallback
25. 果盘     http://pay.test.com/api/providerPay/guopanCallback
26. 拇指玩     http://pay.test.com/api/providerPay/muzhiwanCallback
27. 新浪     http://pay.test.com/api/providerPay/sinaCallback
28. 搜狗     http://pay.test.com/api/providerPay/sogouCallback
29. 爱奇艺    http://pay.test.com/api/providerPay/iqiyiCallback
30. 乐视     http://pay.test.com/api/providerPay/letvCallback
31. 海马玩     http://pay.test.com/api/providerPay/haimaCallback
32. 卓易     http://pay.test.com/api/providerPay/zhuoyiCallback
33. 优酷     http://pay.test.com/api/providerPay/youkuCallback
33. 丫丫玩     http://pay.test.com/api/providerPay/yayawanCallback
33. 07073     http://pay.test.com/api/providerPay/zszstCallback
33. 努比亚     http://pay.test.com/api/providerPay/nubiaCallback
34. 远征     http://pay.test.com/api/providerPay/yuanzhengCallback
35. 虫虫     http://pay.test.com/api/providerPay/ccplayCallback
36. 极趣     http://pay.test.com/api/providerPay/jiquCallback
37. 185手游  http://pay.test.com/api/providerPay/oefsyCallback
37. 火星蚂蚁  http://pay.test.com/api/providerPay/mayiCallback
38. 百度多酷  http://pay.test.com/api/providerPay/duokuCallback
39. Google  http://pay.test.com/api/providerPay/googleCallback      //由客户端主动发起 , 具体看: # 5. Google 客户端回调
40. 点游    http://pay.test.com/api/providerPay/dianyouCallback     
41. 咪咕    http://pay.test.com/api/providerPay/miguCallback
42. 怪猫    http://pay.test.com/api/providerPay/gm88Callback
43. 布卡    http://pay.test.com/api/providerPay/tongbulvCallback
44. A站    http://pay.test.com/api/providerPay/acfunCallback
45. 阅文   http://pay.test.com/api/providerPay/qidianCallback
46. 芒果TV   http://pay.test.com/api/providerPay/mgtvCallback
47. 小7   http://pay.test.com/api/providerPay/x7syCallback
47. 小7 新版本   http://pay.test.com/api/providerPay/x7sy2Callback
48. TT     http://pay.test.com/api/providerPay/ttCallback
49. QuickSDK  http://pay.test.com/api/providerPay/quickCallback/<client_id> （需根据不同游戏修改 <client_id>）
50. 斗鱼  http://pay.test.com/api/providerPay/douyuCallback
50. 今日头条  http://pay.test.com/api/providerPay/toutiaoCallback
51. 星游传媒  http://pay.test.com/api/providerPay/stargameCallback
52. 斗鱼2  http://pay.test.com/api/providerPay/douyu2Callback / http://pay.test.com/api/providerPay/douyu2Query
53. 爱游戏  http://pay.test.com/api/providerPay/egameCallback
54. 爱乐  http://pay.test.com/api/providerPay/huoCallback
55. 熊猫玩  http://pay.test.com/api/providerPay/xmwanCallback
56. 全民游戏 http://pay.test.com/api/providerPay/quanminCallback
57. 易接  http://pay.test.com/api/providerPay/yijieCallback
58. 聚乐  http://pay.test.com/api/providerPay/joloCallback
59. 三星  http://pay.test.com/api/providerPay/samsungCallback
60. 泡椒  http://pay.test.com/api/providerPay/paojiaoCallback
61. 惠游  http://pay.test.com/api/providerPay/huiyouCallback
62. 游娱  http://pay.test.com/api/providerPay/youaiCallback
63. 七匣子  http://pay.test.com/api/providerPay/qixzCallback
64. 花生  http://pay.test.com/api/providerPay/huashyCallback
65. 迈得道格  http://pay.test.com/api/providerPay/smartinfoCallback
66. 爱应用  http://pay.test.com/api/providerPay/iappsCallback
67. 大象 http://pay.test.com/api/providerPay/daxgameCallback
68. 浩动 http://pay.test.com/api/providerPay/eagleCallback
69. 爱玩堂 http://pay.test.com/api/providerPay/play800Callback
79. 一玩 http://pay.test.com/api/providerPay/yiwanCallback
80. 乐嗨嗨  http://pay.test.com/api/providerPay/lehihiCallback
81. 啪啪游戏厅 http://pay.test.com/api/providerPay/xygameCallback
82. 夜神 http://pay.test.com/api/providerPay/yeshenCallback
83. 漫画人 http://pay.test.com/api/providerPay/manhuarenCallback
```

> 接口 **providerPay/payRequest**，调用方法：

	POST http://pay.com/api/providerPay/payRequest
	access_token=the_passport_access_token&
	trade_id=orderid123456&
	provider=Qihoo360&
	provider_config=& //详情见 [2. 渠道配置信息 provider_config]
	developerurl=http://game-cp.com/callback&
	amount=2&
	currency=CNY&
	amount_in_currency=2&
	product_name=the_product_name&
	game_server_id=server_id&
	terminalid=terminalid&
	sign=the_signature&
	extra_data={"private_info":"private_info"}

> 参数解释：

    access_token (必要参数)            - 客户端在 OAuth 服务器获得的 access_token
    trade_id (必要参数)                - 开发商提交订单号
    provider (必要参数)                - 渠道标识
    provider_config (可选参数)         - 渠道配置信息JSON格式
    developerurl (必要参数)            - 开发商的回调地址，用来接收支付结果的回调地址
    amount (可选参数)                  - 交易金额，以“元”为单位，必须大于零
    currency (可选参数)                - 货币代码，详情参考附录 A1. 货币代码（Currency Codes）。不填则默认为 CNY
    amount_in_currency (可选参数)      - 交易金额，以 currency 指定的货币为单位，必须大于零。不填则默认为 amount
    ## amount 和 currency + amount_in_currency 必须出现其中一组, 即:如果没有 amount , 必须传 currency 和 amount_in_currency ##
    product_name (必要参数)            - 商品名称，最长50位。
    game_server_id (必要参数)          - 游戏服务器id，最长10位
    terminalid (必要参数)              - 设备标识符，最长20位
    sign (必要参数)                    - SDK 请求签名，请见 [如何生成请求签名]
    extra_data (必要参数)              - 额外参数，其中包含：
        private_info (可选参数)        - CP 提供的文本信息，将在回调中原值返回
        role_id (必要参数)             - 用户角色ID

## 2. 渠道配置信息 provider_config

	: - provider_config = {"cps_id":"xxx"}
	奇虎: - provider_config = {"appKey":"appKey", "appSecret":"appSecret"}
	百度: - provider_config = {"appId":"appId", "secretKey":"secretKey"}
	小米: - provider_config = {"appId":"appId", "secretKey":"secretKey"}
	华为: - provider_config = {"payPublicKey":"payPublicKey"}
	应用宝: - provider_config = {"appid":"appid", "appkey":"appkey", "pay_appid":"pay_appid", "pay_appkey":"pay_appkey", "server_name":"server_name"} // server_name是MSDK服务器域名// 调试环境: msdktest.qq.com 正式环境: msdk.qq.com
	UC:    - provider_config = {"accountId"::"xxxxxx"}   //建议新版不要传 apikey 这个参数，由服务端统一保存； 另外，订单生成后会返回 uc_sdk_params， 客户单需要根据里面的内容来发起 UC的支付
	OPPO: - provider_config = {"appkey":"appkey"}
	VIVO: - provider_config = {"cpkey":"cpkey","cpId":"cpId","appId":"appId"}
    豌豆荚:     //不用传
	金立: - provider_config //不用传
	联想: - provider_config = {"priKey":"priKey"}//（联想提供的充值私钥）
    酷派: - provider_config = //无需传 provider_config 由后台保存 pay key 
	魅族: - provider_config = {"appSecret":"appSecret"}
	4399: - provider_config = {"secrect":"secrect"}
	安智: - provider_config = {"appSecrect":"appSecrect", "appKey":"appKey"}
	松果: - provider_config = {"secrectKey":"secrectKey"}
	朋友玩: - provider_config = {"apiSecret":"apiSecret"}
	87873: - provider_config = {"gameId":"gameId", "gameKey":"gameKey"}
	当乐: - provider_config = {"paymentKey":"paymentKey"}
	靠谱: - provider_config = {"secrectKey":"secrectKey"}//（松果兄弟）key
	PPTV: - provider_config = //无需传 provider_config 由后台保存 pay key 和 app key
	酷狗: - provider_config = {"payKey":"payKey"}
	腾讯Ysdk: - provider_config = {
	                                  "appid":"appid", 
	                                  "appkey":"appkey", 
	                                  "pay_appid":"pay_appid", 
	                                  "pay_appkey":"pay_appkey", 
	                                  "server_name":"server_name", // server_name是YSDK服务器域名, 调试环境: ysdktest.qq.com 正式环境: ysdk.qq.com
	                                  "callback":{ //callback 需要用到的参数
                                          "type": "xxx",
                                          "openid": "xxx",
                                          "openkey" : "xxx",
                                          "ts": "xxx",
                                          "pf": "xxx",
                                          "pfkey": "xxx",
                                          "zoneid": "xxx",
                                      }
	                              }
        腾讯Msdk: - provider_config = {
	                                  "appid":"appid", 
	                                  "appkey":"appkey", 
	                                  "pay_appid":"pay_appid", 
	                                  "pay_appkey":"pay_appkey", 
	                                  "server_name":"server_name", // server_name是YSDK服务器域名, 调试环境: msdktest.qq.com 正式环境: msdk.qq.com
	                                  "payitem":"payitem",  - 参数说明参考米大师介绍——道具直购模式介绍
	                                  "goodsmeta":"goodsmeta", 
	                                  "goodsurl":"goodsurl", 
	                                  "callback":{ //callback 需要用到的参数
                                          "type": "xxx",
                                          "openid": "xxx",
                                          "openkey" : "xxx",
                                          "ts": "xxx",
                                          "pf": "xxx",
                                          "pfkey": "xxx",
                                          "zoneid": "xxx",
                                      }
	                              }
	机锋: - provider_config = {"uid":"uid"}//平台给的用户ID 
	果盘: - provider_config = {"serverKey":"serverKey"}// server secret key
	拇指玩: - provider_config = {"signKey":"signKey"}//签名KEY
	新浪: - provider_config = {"appSecret":"appSecret", "appKey":"appKey"}//app_secret app_key
	搜狗: - provider_config //无需传 provider_config
	爱奇艺: - provider_config = {
	                                "user_id":"xxxx",    //爱奇艺用户ID
	                                "role_id":"xxxx",   //爱奇艺角色ID, 没有则留空
	                                "key": "xxxxx"      //支付key
	                            }
	乐视: - provider_config = {"key": "xxxxx"} //商户密钥
	海马玩: - provider_config = {"app_key": "xxxxx"} //商户密钥
	卓易: - provider_config = {"key": "app_server_key"} //商户密钥
	优酷: - provider_config = {"paykey": "paykey"} //商户密钥
	丫丫玩  - provider_config //无需传 provider_config , 由 服务端保存 Game Secret
    07073  - provider_config //无需传 provider_config , 由 服务端保存 app_key
    努比亚  - provider_config = {
                                    "app_id": "xxx",        // 应用 ID
                                    "uid": "xxx"            // 登录后获取的用户ID
                                } 
    远征   - provider_config //无需传 provider_config , 由 服务端保存 public key
    虫虫   - provider_config //无需传 provider_config , 由 服务端保存 sercret
    极趣   - provider_config //无需传 provider_config , 由 服务端保存 cp key
    185手游 - provider_config //无需传 provider_config , 由 服务端保存 cp key 【 支付时, 请设置 type3 参数为 appgame_order_id 】
    火星蚂蚁 - provider_config  //无需传 provider_config , 由 服务端保存 App Key
    百度多酷 - provider_config = {
                                    "appid": "xxx",         //应用ID
                                    "appkey": "xxxx"        //应用Key
                                }
    Google - provider_config //无需传 provider_config
    点游   - provider_config //无需传 provider_config
    咪咕   - provider_config = {  
                                    "user_id": "xxxx"       //咪咕用户ID
                               } //结果返回值中, 字段 extra_data 包含 cpparam 字符串 , 请将本字符串传入透传参数
    怪猫   - provider_config //无需传 provider_config
    布卡   - provider_config //无需传 provider_config； 向渠道提交订单时，请往 cpparam 参数填入 appgame_order_id 
    A站    - provider_config //无需传 provider_config
    阅文   - provider_config //无需传 provider_config
    芒果TV - provider_config //无需传 provider_config
    小7    - provider_config //无需传 provider_config
    小7 新   - provider_config = {
                                    "guid": "xxx"         //小七返回的用户id
                                }
    漫画人   - provider_config = {
                                    "buyerId": "xxx"         //用户id,
                                    "channel": "xxx"         //支付渠道,目前有“alipay:支付宝，wxpay:微信，paypal:贝宝，heepay:汇付宝”支付方式
                                    "product_id": "xxx"         //商品id,没有填1,
                                    "proxy_type": "xxx"         //0：浏览器【汇付宝，贝宝】,1:客户端【支付宝，微信】
                                    "quantity": "xxx"         //物品的数量
                                }
    啪啪游戏厅   - provider_config = {
                                    "uid": "xxx",         //用户id
                                    "sdktype": 1,         //android传1,ios传2,ios越狱传3
                                }
    TT     - provider_config //无需传 provider_config
    Quick  - provider_config //无需传 provider_config
    Douyu  - provider_config //无需传 provider_config， 需要往斗鱼的透传参数传入我们的 appgame_order_id
    Toutiao  - provider_config //无需传 provider_config
    Stargame  - provider_config //无需传 provider_config
    Douyu2  - provider_config = {  //需要往斗鱼的透传参数传入我们的 appgame_order_id
                                                        "area_id": "xxx", //游戏区ID
                                                        "role_name": "xxxx" //游戏角色名
                                                    }
    Egame   - provider_config //无需传 provider_config
    Huo     - provider_config //无需传 provider_config
    Xmwan   - provder_config = {
            "access_token": "xxxxx",
            "refresh_token": "xxxxx",
    }
    Quanmin - provider_config //无需传 provider_config, 透传参数传入我们的 appgame_order_id
    Yijie   - provider_config //无需传 provider_config
    Jolo    - provider_config //无需传 provider_config
    Samsung    - provider_config //无需传 provider_config
    Paojiao    - provider_config //无需传 provider_config  ，透传参数传入我们的 appgame_order_id
    Huiyou    - provider_config //无需传 provider_config
    Youai    - provider_config //无需传 provider_config
    Qixz    - provider_config //无需传 provider_config  ，透传参数传入我们的 appgame_order_id
    Huashy  - provider_config = {                       //生成订单后在 extra_data 有相应的返回值
            "userID": "xxxx",           //用户ID
            "server_id": "xxxx"         //服务器ID
    }
    迈得道格 - provider_config //无需传 provider_config
    爱应用  - provider_config //无需传 provider_config
    大象    - provider_config = {
        "cpRoleId": "xxxx",
        "cpServerId": "xxxx"
    }
    浩动    - provider_config = {
        "userID": "xxxx",           //用户ID
        "roleID": "xxxx",           //游戏内角色ID
        "roleName": "xxxx",         //游戏内角色名称
        "roleLevel": "xxxx",        //角色等级
        "serverID": "xxxx",         //玩家所在的服务器ID
        "serverName": "xxxx"        //玩家所在的服务器名称
    }
    爱玩堂  - provider_config //无需传 provider_config
    一玩    - provider_config //无需传 provider_config           //需要在 透传参数 传入我们的 appgame_order_id

> 如果请求成功，支付系统将返回类似如下格式的 JSON 数据：

	{
		"trade_id":"orderid123456",
		"appgame_order_id":"agorderid123456",
		"amount":"10",
		"provider":"Qihoo360",
		"callback_url":"https://pay.com/api/providerPay/qihoo360Callback",
		"status":"pending",
		"created_at":"1457418333",
		"extra_data": {
                "jinli":{"status":"200010000","description":"成功创建订单","out_order_no":"201311290000005", "api_key":"DDFDAEC3DBF544DD99EB9F508B429905","submit_time":"20131210154013 ","order_no":"52a690d10cf223aa543968e0"},
                "vivo":{"respCode":"200","respMsg":"","signMethod":"signMethod","signature":"signature","accessKey":"accessKey","orderNumber":"orderNumber","orderAmount":"orderAmount"},
                "cpParam": "0000010000300300",  //当为咪咕渠道时, 返回一个16位的订单号用于支付时透传参数
                "huashy": {         //花生渠道
                    "orderID": "花生渠道服务生成透传字段(订单号)，回给客户端", 
                    "extension": "花生渠道服务生成透传字段(内容有三种格式)回给客户端"
                }
		},
	}

> 如果请求成功，支付系统将返回类似如下格式的 JSON 数据(这是Ysdk和Msdk特有的)：

	{
		"ret":0,
		"billno":"agorderid123456",
		"balance":10
	}


> 返回结果解释：

	trade_id			- 开发商提交订单号
	appgame_order_id		- 支付系统生成的订单号
	amount				- 金额，单位：元
	callback_url			- 回调地址
	status				- 订单支付状态：pending - 待确认
	created_at			- 订单创建时间
	extra_data			- 扩展信息
	ret			        - 返回码： 0：表示成功, >=1000 表示失败 1004：余额不足 1018：登陆校验失败 其它：失败
	billno			        - 订单号（我们系统的appgame_order_id）
	balance			        - 预扣后的余额

> 如果请求失败，支付系统将返回类似如下格式的 JSON 数据：

	{
		"error_code":"400",
		"error_msg":"provider 为空或者暂时不支持该渠道"
	}

## 3. 安智订单查询
> 接口 ** providerPay/anzhiQuery**，调用方法：

	POST http://pay.test.com/api/providerPay/anzhiQuery
	access_token=the_passport_access_token&
	tradenum=orderid123456&
	appgame_order_id=orderid123456&
	sign=the_signature

> 参数解释：

	access_token (必要参数)		- 客户端在 OAuth 服务器获得的 access_token
	tradenum (必要参数)			- 安智系统订单号
	appgame_order_id (必要参数)		- 支付系统生成的订单号
	sign (必要参数)				- SDK 请求签名，请见 [如何生成请求签名]

> 如果请求成功，支付系统将返回类似如下格式的 JSON 数据：

	{
		"status":"complete"
	}

> 返回结果解释：

	status		- 订单支付状态：complete - 完成；failed - 失败；pending - 待确认；processing - 处理中；canceled - 已取消

> 如果请求失败，支付系统将返回类似如下格式的 JSON 数据：

	{
		"error_code":"10",
		"error_msg":"请求参数错误"
	}

## 4. YSDK 客户端回调

> 接口 ** providerPay/ysdkCallback ，调用方法：

    POST http://pay.test.com/api/providerPay/ysdkCallback
    access_token=the_passport_access_token&
    appgame_order_id=appgame_order_id&
    callback_type=normal&
    type=type&
    openid=openid&
    openkey=openkey&
    ts=ts&
    pf=pf&
    pfkey=pfkey&
    zoneid=zoneid&
    sign=the_signature

> 参数解释：

	access_token (必要参数)             -  appgame 的 oauth2.0 获取 access_token
	appgame_order_id (必要参数)         - 支付系统生成的订单号
	callback_type (必要参数)            - 回调类型，取值为：正常回调 - normal，补单 - replenish
	type(必要参数)                      - 支付平台: 可选参数: qq 或者 wx
	openid(必要参数)                    - 从手Q登录态或微信登录态中获取的openid的值
	openkey(必要参数)                   - 从手Q登录态中获取的pay_token的值或微信登录态中获取的access_token 的值
	ts(必要参数)                        - UNIX时间戳
	pf(必要参数)                        - 登录获取的pf值
	pfkey(必要参数)                     - 登录获取的pfkey值
	zoneid(必要参数)                    - 账户分区ID_角色ID
	sign (必要参数)                     - SDK 请求签名，请见 [如何生成请求签名]

> 如果请求成功，支付系统将返回类似如下格式的 JSON 数据：

```json
	{
		"status":"success"
	}
```

> 如果请求失败，支付系统将返回类似如下格式的 JSON 数据：

```json
	{
	    "status":"fail",
		"error_code":1004,
		"error_msg":"余额不足"
	}
```

## 5. Google 客户端回调

> 接口 ** providerPay/googleCallback ，调用方法：

    POST http://pay.test.com/api/providerPay/googleCallback
    access_token=the_passport_access_token&
    INAPP_PURCHASE_DATA=INAPP_PURCHASE_DATA&
    INAPP_DATA_SIGNATURE=INAPP_DATA_SIGNATURE&
    sign=the_signature

> 参数解释：

	access_token (必要参数)             -  appgame 的 oauth2.0 获取 access_token
	INAPP_PURCHASE_DATA (必要参数)      - Google Play SDK getBuyIntent() 方法返回的值
	INAPP_DATA_SIGNATURE (必要参数)     - Google Play SDK getBuyIntent() 方法返回的值
	sign (必要参数)                     - SDK 请求签名，请见 [如何生成请求签名]

> 如果请求成功，支付系统将返回类似如下格式的 JSON 数据：

```json
	{
		"status":"success"
	}
```

> 如果请求失败，支付系统将返回类似如下格式的 JSON 数据：

```json
	{
	    "status":"fail",
		"error_code":10000,                 //10001: 订单号不存在 ; 10002: 签名错误;  10003: 订单未完成
		"error_msg":"缺少参数: xxxx"
	}
```

## 6. 渠道支付错误码
支付系统渠道支付 错误码error_code说明:
    
   {"error_code":"600021","error_msg":"用户无效","error":"unauthorized"}//示例

<table>
<tr><th>无(不返回这个参数)</th><td>成功</td></tr>
<tr><th>600020</th><td>参数[access_token]不能为空</td></tr>
<tr><th>600021</th><td>用户无效</td></tr>
<tr><th>600022</th><td>参数[签名]错误！</td></tr>
<tr><th>600023</th><td>provider 为空或者暂时不支持该渠道</td></tr>
<tr><th>600024</th><td>developerurl 不能为空</td></tr>
<tr><th>600025</th><td>trade_id 为空 或者超过 50 位</td></tr>
<tr><th>600026</th><td>金额错误</td></tr>
<tr><th>600027</th><td>product_name 为空 或者超过 50 位</td></tr>
<tr><th>600028</th><td>game_server_id 超过 10 位</td></tr>
<tr><th>600029</th><td>terminalid 超过 20 位</td></tr>
<tr><th>4003</th><td>订单已失败，请勿重复提交/订单已完成，请勿重复提交/订单已失败，请勿重复提交</td></tr>
</table>

## 附录 Appendix
### A1. 货币代码（Currency Codes）
货币代码采用 [ISO 4217](https://en.wikipedia.org/wiki/ISO_4217)（[中文](https://zh.wikipedia.org/zh-cn/ISO_4217)） 的定义。

常见货币代码示例：
```
CNY - 人民币
USD - 美元
EUR - 欧元
RUB - 俄罗斯卢布
```

小米，UC，OPPO 等渠道支付使用特殊货币结算，我们沿用 ISO 4217 为这些货币创建代码：

第一位为字母 X，第二位为渠道名称首字母，第三位为货币名称首字母。

列表如下：
```
XXM - 小米 - X，米币 - M
XUU - UC - U，U点 - U
XOK - OPPO - O，可币 - K
XYY - Yingyongbao - Y，元宝 - Y
```
如果新代码第二位、第三位和现有代码有重复，则取名称的第二个字母，若还有重复则取第三字母，以此类推。

例如，假设有一个渠道叫做“小妹”，推出的货币叫做“妹币”，那么渠道名称将为“Xiaomei”，首字母和小米重复，第二位将取第二个字母“I”，“妹币”的代码将为：XIM
