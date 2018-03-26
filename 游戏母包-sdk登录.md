# 游戏母包 SDK 登录文档

**假设 SDK 服务器地址是 https://gameportal.com/ ，应用的地址是 http://client.local/**

**账号中心测试服务器地址是 http://passport.test.com/ ，开发时可以用此服务器，正式上线再切换到正式服务器**

## 目录 Table of Content
1. [渠道登录](#1-渠道登录)  
1. [CP 服务端登录验证接口](#2-CP-服务端登录验证接口)  
1. [刷新 Access Token](#3-刷新-access-token)  
1. [非渠道注册用户绑定指定渠道](#4-非渠道注册用户绑定指定渠道)  

## 1. 渠道登录

SDK 客户端登录渠道成功之后，把渠道登录信息传给 SDK 服务器。

SDK 客户端需要提供相应的渠道ID（ provider_id ），渠道ID 包括：

```
1.      Appgame
2.奇虎360     Qihoo360
3.百度        Baidu
4.华为        Huawei
5.小米        Xiaomi
6.应用宝      Yingyongbao
7.uc九游      Uc
8.vivo        Vivo
9.OPPO        Oppo
10.豌豆荚     Wandoujia
11.金立       Jinli
12.联想       Lenovo
13.酷派       Coolpad
14.魅族       Meizu
15.微博       Weibo
16.QQ         Qq
17.4399       Ftnn
18.安智       Anzhi
19.松果       Songguo
20.朋友玩     Pyw
21.87873      Xtone
22.PPTV       Pptv
23.当乐       Downjoy
24.靠谱       Kaopu
25.酷狗       Kugou
26.腾讯YSDK   Ysdk
27.机锋       Gfan
28.果盘       Guopan
29.快发       Kuaifa
30.偶玩       Ouwan
31.拇指玩     Muzhiwan
32.新浪       Sina
33.搜狗       Sogou
34.乐视       Letv
35.爱奇艺     Iqiyi
36.海马玩     Haima
37.卓易       Zhuoyi
38.优酷       Youku
39.丫丫玩     Yayawan
40.07073     Zszst
41.努比亚     Nubia
42.远征       Yuanzheng
43.虫虫       Ccplay
44.极趣       Jiqu
45.185手游    Oefsy
46.火星蚂蚁   Mayi
47.Facebook  Facebook
48.Google    Google
49.百度移动   Duoku   
50.Apple     Apple   
51.点游      Dianyou   
52.咪咕      Migu   
53.怪猫      Gm88   
54.布卡      Tongbulv
55.A站       Acfun
56.阅文      Qidian
57.芒果TV    Mgtv
58.小7       X7sy
58.1 小7 2  X7sy2   -  小七新版本
59.TT语音    Tt
60.QuickSDK  Quick
61.斗鱼      Douyu
62.今日头条      Toutiao
63.星游传媒      Stargame
64.斗鱼全民直播   Douyu2
65.爱游戏   Egame
66.爱乐     Huo
67.熊猫玩    Xmwan
68.全民    Quanmin
69.易接    Yijie
70.聚乐    Jolo
71.三星    Samsung
72.泡椒    Paojiao
73.惠游    Huiyou
74.游娱    Youai
75.七匣子  Qixz
76.花生    Huashy
77.迈得道格 Smartinfo
78.爱应用  Iapps
79.大象    Daxgame
80.浩动    Eagle
81.爱玩堂   Play800
82.一玩    Yiwan
83. 乐嗨嗨  Lehihi
84. 啪啪游戏厅 Xygame
85. 腾讯精品 Msdk
86. 夜神 Yeshen
```

> 请求示例

```
POST https://gameportal.com/social/provider-login
provider_id=Qihoo360
data=base64_encoded_user_info
client_id=the_client_id
t=1448527155
sign=security_sign
```

> 参数解释

```
provider_id （必要参数）        - 可在以上渠道选一个
data (必要参数)                 - Base64 编码过的 JSON 字符串，即：
                                    base64('{"app_id":"xxxx","app_key":"xxxxx","access_token":"xxxxxxxxxxxxx"}"
client_id (必要参数)            - 客户端在 SDK 服务器注册的 id
t (必要参数)                    - Unix时间戳，精确到秒
extra_data (可选参数 - SDK 联运统计所用)    - 额外参数，JSON格式（无需Base64），其中可包含：
    game_server_id          - 游戏服务器ID
    device                  - 设备类型
    device_id               - 设备ID
    sdk_version             - SDK版本
    os                      - 设备系统
    osver                   - 设备系统版本
sign (必要参数)                 - 安全令牌，生成方法为：md5(md5(data + client_id + t) + client_secret)   [注意：此处data为base64之后的data]
```

> data 参数详解

其中，data 参数根据不同的 provider_id 会不一样:

```
Appgame         - data = {
                            "access_token":"xxxxxx", 
                            "cps_id":"..."              // CPS 广告商 ID
                         }

Weixin          - data = {
                            "openid":"xxxx",            //用户标识
                            "access_token":"xxxxxx"     //访问TOKEN
                         }

Qihoo360        - data = {
                            "access_token":"xxxxxx"
                         }

Baidu           - data = {
                            "app_id":"xxxxx",           // 百度AppID
                            "app_key":"xxxxx",          // 百度SecretKey
                            "access_token":"xxxxxx"
                         }

Huawei          - data = {
                            //版本1, V7.1.1.301 之前
                            "access_token":"xxxxxx",
                            
                            //版本2, V7.1.1.301 之后
                            "version": "v2",
                            "gameAuthSign": "xxxxx",
                            "playerId": "xxxx",
                            "displayName": "xxxx",
                            "appId": "xxxx",
                            "ts": "xxxxxx"

                            //版本3, V7.1.1.301 之后
                            "version": "v3",
                            "gameAuthSign": "xxxxx",
                            "playerId": "xxxx",
                            "displayName": "xxxx",
                            "appId": "xxxx",
                            "cpId":"xxx",
                            "playerLevel":"xxx",
                            "ts": "xxxxxx"
                         }

Xiaomi          - data = {
                            "app_id":"xxxxx", 
                            "app_secret" : "xxxxxxx",
                            "session" : "xxxxx",
                            "nickname" : "xxxxxxx",
                            "uid":"xxxxxx"
                         }

Yingyongbao     - data = {
                            "app_id":"xxxxx",
                            "app_key":"xxxxx",
                            "type": "qq",               //qq或者 wechat ， 应用宝登录分2种
                            "openid" : "xxxxxxxxxxx",   //用户识别ID
                            "access_token":"xxxxxx"     
                         }

Uc              - data ={
                            "sid": "xxxx",          //用户唯一标识
                            "game_id": "xxx",       //游戏编号
                            "api_key": "xxx"        //apiKey
                        }

Vivo            - data = {
                            "access_token":"xxxxxxx",   //版本2.2.1之前传 access_token, 2.2.1之后（含2.2.1）传  authtoken
                            "version":"1"        //版本2.2.1前默认是1，2.2.1之后（含2.2.1）传 2
                         }

Oppo            - data = {
                            "ssoid" : "123456",
                            //"app_key" : "xxxxxxx",            //新版SDK无需传这个值
                            //"app_secret" : "xxxxxxx",          //新版SDK无需传这个值
                            "access_token" : "xxxxxxx"
                         }

Wandoujia       - data = {
                            "uid" : "xxxx",
                            "appkey_id" : "xxxxxxx",
                            "access_token" : "xxxxxxx"
                         }

Jinli           - data = {
                            "access_token" : "xxxxxxx"
                         }

Lenovo          - data = {
                            "app_id" : "xxxx",
                            "access_token" : "xxxxxxx"
                         }

Coolpad         - data = {
                            "app_id" : "xxxxxxx",
                            "authorization_code" : "xxxxxxx"  //客户端从酷派账户SDK登录接口的回调中获得authorization code
                         }

Meizu           - data = {
                            "app_id" : "xxxx",
                            "app_secret": "xxxx",
                            "session_id" : "xxxx",
                            "uid" : "xxxx"              //SDK 登录后返回用户唯一ID标识
                         }

Weibo           - data = {
                            "uid" : "xxx", //应用返回的UID，用户唯一标识
                            "access_token":"xxxxx"
                         }

Qq              - data = {
                            "openid" : "xxx",           //用户标识
                            "app_id": "xxx",            //应用ID
                            "access_token": "xxxx"      //访问TOKEN
                         }

Ftnn            - data = {                     //4399渠道
                            "state" : "xxxx",  //登录后SDK获取的服务端TOKEN
                            "uid" : "12345"    //用户id
                         }

Anzhi           - data = {
                            "app_key" : "xxxx",
                            "app_secret" : "xxxx",
                            "sid": "xxxx" //用户标识
                         }

Songguo         - data = {
                            "openid":"xxx", //用户唯一标识
                            "oauth_url":""//SDK返回的验证地址 ，需要 base64 加密
                         }

Pyw             - data = {
                            "version": "v1", //朋友玩SDK版本 2.2.6 以后请使用 v2, 之前使用 v1
                            "uid": "xxxx", //用户唯一标识
                            "token": "xxxx" //登录凭证
                         }

Xtone           - data = {
                            "game_id" : "xxxxx", //应用 ID(后台注册分配)
                            "game_key" : "xxx", //token校验key
                            "uid" : "xx",       //用户Uid
                            "token" : "xxx"    //用户校验码
                         }

Pptv            - data = {
                            "user_id" : "user_id",              //用户标示，用 SDK 获取原样传递
                            "username" : "username",            //用户名，用 SDK 获取的 username 原样传递   
                            "token" : "token",                  //用户身份，从 SDK 获取的 token 值原样传递
                            "ext" : "ext",                      //额外参数，从 SDK 获取原样传递
                            "platform" : "platform",            //平台编号
                            "sub_platform" : "sub_platform",    //自平台编号
                            "gid" : "gid"                       //游戏标示
                         }

Downjoy         - data = {
                            "appid" :"xxx", //游戏接入时分配的应用 id
                            "appkey":"xxx", //游戏接入时分配的应用 key
                            "token": "xxx", //身份令牌 access_token
                            "umid" : "xxx"  //提供的 cp 的用户 id,最长 64 字符
                         }

Kaopu           - data = {  // 以下参数均有 SDK 登录后回调获取
                            "username" : "xx",
                            "userid" : "xx",
                            "iconurl" : "xx",
                            "tag": "xx",
                            "imei": "xxx",
                            "token": "xxx",
                            "verify_url" : "xx"  //验证URL ，SDK接口获取
                         }

Kugou           - data = {
                            "OpenId" : "xxxxxx",        //用户唯一标识 ( 从前端获取：user.getOpenId();  )
                            "Token" : "xxxx",          //getToken()获取
                         }

Ysdk            - data = {
                            "type": "qq", //qq 或者 wx（微信）
                            "appid": "xxxx",
                            "appkey": "xxxx",
                            "openid": "xxxx", //用户唯一标识
                            "openkey": "xxxx", //登录的token
                         }

Gfan            - data = {
                            "token": "xxxxxx"
                         }

Guopan          - data = {
                            "game_uin" : "xxxxx",
                            "appid": "xxxx", 
                            "appkey": "xxxx", //SERVER_KEY，后台
                            "token": "xxxx"
                         }

Kuaifa          - data = {
                            "token": "xxx", 
                            "openid": "xxxx",
                            "gamekey": "xxx", 
                            "security_key": "xxxx"
                         }

Ouwan           - data = {
                            "openid": "xxx",
                            "timestamp":"xxx",
                            "sign": "xxx",
                            "secret": "xxx"
                         }

Muzhiwan        - data = {
                            "token": "xxxx",
                            "appkey": "xxxx"
                         }

Sina            - data = {
                            "suid": "xxxx", //用户唯一标识
                            "appkey": "xxxx",
                            "deviceid":"xxxx",
                            "token": "xxxx",
                            "signature_key":"xxxx" //登录秘钥
                         }

Sogou           - data = {
                            "gid": "xxx", //游戏ID
                            "user_id": "xxx",
                            "session_key": "xxxx", 
                         }

Letv            - data = {
                            "client_id": "client_id",       //应用 AppId
                            "uid": "uid",                   //乐视 uid
                            "access_token": "access_token"  //用户访问授权 token
                         }

Iqiyi           - data = {
                            "uid":"xxx",                    //SDK登录返回
                            "time":"xxx",                   //SDK登录返回
                            "sign":"xxx",                   //SDK登录返回
                            "key":"xxx",                    //应用KEY
                         }

Haima           - data = {
                            "appid": "xxx",                 //应用ID
                            "t": "xxx",                     // validateToken
                            "uid": "xxx",                   //uid
                         }

Zhuoyi          - data = {
                            "uid": "xxxx",                  //用户ID
                            "accesss_token": "xxxx",        //卓易登录token
                            "app_id": "xxxx",               //应用ID
                            "key": "xxxx",                  //server_key
                         }

Youku           - data = {
                            "sessionid": "xxxxx",
                            "appkey": "xxxxx",
                            "paykey": "xxxx"
                         }
                         
Yayawan         - data = {
                            "app_id": "xxx",
                            "uid": "xxx",
                            "token": "xxx"
                         }
                         
Zszst           - data = {
                            "username": "xxx",
                            "pid": "xxx",
                            "token": "xxx"
                         }
                         
Nubia           - data = {
                            "uid": "xxx",
                            "session_id": "xxx",
                            "game_id": "xxxx",
                            "app_id": "xxx"             //应用ID
                         }
                         
Yuanzheng       - data  = {
                            "uid": "xxx",               //登录返回的uid
                            "token":"xxx"               //登录返回的token
                          }
                          
Ccplay          - data  = {
                            "uid": "xxx",               //登录返回的uid
                            "token":"xxx"               //登录返回的token
                          }

Jiqu            - data  = {
                              "account_id": "xxx",       //用户ID
                              "app_id"  : "xxx",         //游戏id
                              "token" : "xxx"            //用户注册或登录后返回的参数
                           }
                           
Oefsy           - data = {
                            "username" : "xxxx",        //185用户名
                            "token" : "xxxx"            //登录后 token
                         }

Mayi            - data = {
                            "uid": "xxx",               //登录之后的获取的 uid
                            "token": "xxx"              //登录之后的获取的token
                         }
                         
Facebook        - data = {
                            "app_id": "xxxx",           //应用id
                            "access_token": "xxxx"      //用户授权后获取的授权标识
                         }

Google          - data = {
                            "token": "xxxxx"            //用户登录后获取的授权标识 
                         }
                         
Duoku           - data = {
                            "appid": "xxxx",            //应用ID
                            "appkey": "xxxx",           //应用Key
                            "uid": "xxxxx",             //用户ID
                            "sessionid": "xxxx"         //用户SessionId
                         }
                         
Apple           - data = {  
                            "publicKeyURL": "xxxxxx",   
                            "playerID": "xxxxxx",
                            "bundleID": "xxxxxx",
                            "signature": "xxxxxx",
                            "timestamp": "xxxxxx",
                            "salt": "xxxxxx",
                         }
//请参考文档: https://developer.apple.com/library/mac/documentation/GameKit/Reference/GKLocalPlayer_Ref/index.html#//apple_ref/occ/instm/GKLocalPlayer/generateIdentityVerificationSignatureWithCompletionHandler:

Dianyou         - data = {
                            "userid": "xxxxxxxx",               //登录账户 uid
                            "userCertificate": "xxxxxxxxx"      //登录账户验证信息 
                         }
//通过 Login 的回调 ILoginCallBack 中的 CPAUserDataBean 来获取登 录成功用户的 uid 和 userCertificate

Migu            - data = {
                            "user_id": "xxxxxx"            //用户登录后ID
                         }
咪咕登录回调地址: http://passport.test.com/social/migu-login-callback 

Gm88            - data = {
                            "uid": "xxxxxx"             //用户登录后ID
                         }

Tongbulv        - data = {
                            "uid": "xxxxxx",            //用户ID
                            "access_token": "xxxx"      //登录token
                         }
                         
Acfun           - data = {
                            "accessToken": "xxxxx"      //登录token
                         }
                         
Qidian          - data = {
                            "accessToken": "xxxxx"      //登录token
                         }
                         
Mgtv            - data = {
                            "ticket": "xxxx",           //登陆凭证
                            "uuid": "xxxx"              //用户全局 ID
                         }
                         
X7sy            - data = {
                            "tokenkey": "xxxx"          //登陆凭证
                         }

X7sy2            - data = {
                            "tokenkey": "xxxx"          //登陆凭证
                         }

Xygame            - data = {
                            "token": "xxxx" ,         //登陆凭证
                            "uid": "xxxx"          //啪啪openuid
                         }

Yeshen            - data = {
                            "token": "xxxx" ,         //登陆凭证
                            "uid": "xxxx"          //夜神openuid
                         }
                         
Tt              - data = {
                            "uid": "xxxx",              //用户ID
                            "sid": "xxxx"               //登陆凭证
                         }
                         
Quick           - data = {
                            "uid": "xxxxx",             //用户ID
                            "provider": "xxxxx",        //QuickSDK 渠道标识
                            "token": "xxxxx",           //游戏客户端从SDK客户端中获取的token值
                            "product_code": "xxxxx"     //Quick后台查看游戏信息里可获取此值
                         }
                         
Douyu           - data = {
                            "game_id": "xxx",           //游戏ID
                            "sid": "xxxx"               //登陆时获取的 Session
                         }

Lehihi           - data = {
                            "username": "xxx",           //用户名称
                            "token": "xxxx",               //登陆时获取的 token
                            "pid": "xxxx",               //渠道pid
                         }
                         
Toutiao         - data = {
                            "client_key": "xxx",           //游戏ID
                            "uid": "xxxx"               //登陆时获取的用户id
                            "access_token": "xxxx"               //登陆时获取的access_token
                         }
                         
Stargame          - data = {
                             "access_token": "xxxx"     //登陆时获取的access_token
                           }
                         
Douyu2            - data = {
                             "oauth2id": "xxxxx",       //相当于 app id
                             "sid": "xxxx"              //登录认证ID
                           }
                           
Egame             - data = {
                             "code": "xxxxx"        //用户登录后的授权code
                           }
                           
Huo               - data = {
                             "app_id": "xxxxx",         //游戏接入时分配的应用app_id
                             "mem_id": "xxxxx",         //登陆时提供给CP的用户ID
                             "user_token": "xxxxx",     //登陆获取的user_token
                           }
                           
Xmwan             - data = {
                                "code":"xxxxx"          //登录 code
                           }
                           
Quanmin           - data = {
                                "session_id: "xxxx",    //用户登录会话标识
                                "game_id": "xxxx"       //全民游戏ID
                           }

Yijie                  - data = {
                                 "sdk": "xxxx",   //渠道在易接服务器上的 ID。 由易接提供。
                                 "app": "xxxx",   //CP 游戏在易接服务器上的 ID。由易接提供。
                                 "uin":"xxxx",     //用户编号，用户登陆后，由易 接 SDK 返回给客户端。
                                 "sess": "xxxx"  //SessionId，用户登陆后，由易 接 SDK 返回给客户端。
                         }

Jolo                - data = {
                               "account": "xxxx",
                               "account_sign": "xxxx"
                            }

Samsung             - data = {
                                "sign_value": "xxxxxx",  //登录后获取的 signValue
                             }

Samsung 版本2             - data = {
                                "api_version": 2,    #固定传2
                                "token":""  #登录后获取到的token
                             }
                             
Paojiao             - data = {
                                "token": "xxxx",        //玩家在泡椒登录的token
                                "game_id": "xxxx"       //游戏接入时泡椒网提供的,对应泡椒平台推广游戏中的gameId
                             }
                             
Huiyou              - data = {
                                "token": "xxxxx",       //客户端返回的 token
                                "uid":"xxxxx"           //客户端返回的 uid
                             }
                             
Youai               - data = {
                                    "userType": "xxxxxx",           //用户类型 ID(渠道类型,兼容以 前帐号体系)
                                    "openId": "xxxxxx",             //平台渠道方返回用户ID
                                    "timestamp": "xxxxxx",          //时间戳,公共SDK发送到客户端的参数timestamp, 服务端可以判断 timestamp 是否 在有效的登录时间内
                                    "serverSign": "xxxxxx"          //签名
                              }
                              
Qixz                - data = {
                                   "uid": "xxxxxx"                  //七匣子用户唯一标识
                             }
                             
Huashy              - data = {
                                "userID": "xxxxx",      //用户ID
                                "token": "xxxx"         //登录凭证
                             }
                             
Smartinfo           - data = {
                                "tokenkey": "xxxx"      //4488平台服务器返回给4488sdk的值
                             }
                             
Iapps               - data = {
                                "uid": "xxxx",      //即登录返回的 userId
                                "t": "xxxx"         //即登录返回的 vtoken
                             }
                             
Daxgame             - data = {
                                "token": "xxxx"     //SDK返回的token
                             }
                             
Eagle               - data = {
                                "userID": "xxxx",   
                                "token": "xxxx"
                             }
                             
Play800             - data = {
                                "data": "xxxxx"   //客户端登陆成功返回的 json 字符串的 data 参数，需要 base64 加密
                              }
                              
Yiwan              - data = {
                                "uid": "用户ID", 
                                "token": "token" 
                            }
```

如果请求成功，服务器将返回类似如下格式的 JSON 数据：

```json
{
    "status":"ok",
    "is_new_user": true,                  //是否新用户，布尔值

    "access_token":"lfd7QK3uvZV8xOgoBYbmKNKD1JMmn9gnu70ePdBH",
    "token_type":"bearer",
    "expires":1423473111,
    "expires_in":3600,
    "refresh_token":"M02XNWFEQw8UncDfVkXWuNigZpi8sOJiOyjln7kx",
    "refresh_token_expires":1424074311,
    "refresh_token_expires_in":604800,
    
    "id":"1000",
    "passport_id":"1000",
    "username":"Fishdrowned",
    "email":"fishdrowned@gmail.com",
    "mobile":"137XXXXXXXX",
    "avatar": "http://avatar.static.com/uploads/avatar/4d/Z9/4cCx.png",
    "nickname":"Fishdrowned",
    
    // 渠道登录原始信息
    "provider_info": {
        "id" : "d73627a7c9cfa608db5b11c5f5348594",  //渠道 ID
        "provider": "Qihoo360"                      //渠道名称
        //.....
    }
}
```

如果请求失败，服务器将返回类似如下格式的 JSON 数据：

```json
{
    "status":"failed",
    "message":"Failed to get or create user"
}
```


## 2. CP 服务端登录验证接口
SDK 客户端登录成功之后，把用户信息和 Access Token 返回给 CP。CP 需要在服务端向 SDK 服务器发起登录验证，示例如下：

	GET https://gameportal.com/resource/userinfo?access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v

如果请求成功，SDK 服务器将返回类似如下格式的 JSON 数据：

```json
{
    "id":"1000",
    "passport_id":"1000",
    "username":"Fishdrowned",
    "email":"fishdrowned@gmail.com",
    "mobile":"137XXXXXXXX",
    "avatar": "http://avatar.static.com/uploads/avatar/4d/Z9/4cCx.png",
    "nickname":"Fishdrowned",
    "sex": 0, //0表示未知，1表示男，2表示女
    "province": 1, 
    "province_name":"北京市",
    "city": 2,
    "city_name":"市区",
    "social": false //是否通过第三方登录
}
```

如果请求失败，SDK 服务器将返回类似如下格式的 JSON 数据：

```json
{
    "status":401,
    "error":"unauthorized",
    "error_message":"Access token is not valid"
}
```

## 3. 刷新 Access Token
SDK 获取到的 Access Token 都有过期时间，默认是一小时（具体请参考 **expires**（Unix时间戳，单位：秒） 和 **expires_in**（Access Token 有效秒数））。Access Token 过期后，可通过像 SDK 服务器发送请求 **oauth/access_token** 来获取新的 Access Token，示例如下：

	POST https://gameportal.com/oauth/access_token?
	grant_type=refresh_token&
	client_id=the_client_id&
	client_secret=the_client_secret&
	refresh_token=XYZ123

如果请求成功，SDK 服务器将返回类似如下格式的 JSON 数据：

```json
{
    "access_token":"5TAXy7Vzuc7dUzlHdiW4TjeSxQxUSDL0ilSNTI0k",
    "token_type":"bearer",
    "expires":1423479469,
    "expires_in":3600,
    "refresh_token":"28OEqKQMVXqkQI2OQ4SyCfBAQFiAqfuWLvoUmraK",
    "refresh_token_expires":1424080669,
    "refresh_token_expires_in":604800
}
```

如果请求失败，SDK 服务器将返回类似如下格式的 JSON 数据：

	{"error":"invalid_request","error_description":"The refresh token is invalid."}

**注意：**

> Refresh Token 一样存在过期时间，默认是7天（具体参考 **refresh_token_expires** 和 **refresh_token_expires_in**）；  
> 请求 **oauth/refresh_token** 同样会产生新的 Refresh Token，旧 Refresh Token 自动失效；  
> Refresh Token 过期后，需重新返回执行 **1.1.** 。

## 4. 非渠道注册用户绑定指定渠道

本接口用于 `非渠道注册用户` 绑定指定渠道。例如: 用户A 使用匿名注册, 但是需要绑定渠道 `Apple` 

> 请求示例

```
POST https://gameportal.com/social/bind
access_token=access_token&
provider_id=Qihoo360&
data=base64_encoded_user_info&
t=1448527155&
sign=security_sign
```

> 参数解释

```
access_token (必要参数)      - 当前登录用户的 access_token
provider_id （必要参数）     - 请在 【1. 渠道登录】 中查找渠道ID
data (必要参数)              - Base64 编码过的 JSON 字符串，即：
                                    base64('{"app_id":"xxxx","app_key":"xxxxx","access_token":"xxxxxxxxxxxxx"}"
                              【具体请查看 1. 渠道登录 中的 data 字段说明】
t (必要参数)                 - Unix时间戳，精确到秒
sign (必要参数)              - 安全令牌，生成方法为：md5(md5(data + provider_id + t) + client_secret)   [注意：此处data为base64之后的data]
```

> 如果请求`成功`，服务器将返回类似如下格式的 JSON 数据：

```json
{
    "status":"ok",
    "user_info" : {
        "id":"1000",
        "passport_id":"1000",
        "username":"Fishdrowned",
        "email":"fishdrowned@gmail.com",
        "mobile":"137XXXXXXXX",
        "avatar": "http://avatar.static.com/uploads/avatar/4d/Z9/4cCx.png",
        "nickname":"Fishdrowned"
    },
    "provider_info": {
        "id" : "d73627a7c9cfa608db5b11c5f5348594",  //渠道 ID
        "provider": "Qihoo360"                     //渠道名称
      //  .....
    }
}
```

> 如果请求`失败`，服务器将返回类似如下格式的 JSON 数据：

```json
{
    "status":"failed",
    "message": "Missing params",
    "code": 40005
}
```
