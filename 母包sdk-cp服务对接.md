<h1 style="text-align:center">任玩游戏</h1>
<h1 style="text-align:center">SDK 服务器接口</h1>
<p style="text-align:center">1.1.0</p>
<p style="text-align:center">2017-1-11</p>

<p style="margin-top:10cm;"></p>

修订记录

|修订日期|版本|说明|作者|
|--------|----|----|----|
|2016-1-21|1.0.0|文档初版|曾庆铭|
|2016-2-1|1.0.1|修改 `验证用户信息有效性` URL|陈少明|
|2017-1-3|1.0.2|格式调整；新增回调字段；|骆绍豪|
|2017-1-11|1.1.0|格式调整；新增回调版本说明|陈少明|
|2017-8-25|1.2.0|添加新接口: `主动查询订单状态`|骆绍豪|

<div class="page-break"></div>

## 目录

1. [概述](#1-overview)  
    1.1. [术语](#11-terminology)  
    1.2. [目的](#12-purpose)  
    1.3. [通用](#13-general)  
2. [接口列表](#2-apis)  
    2.1. [验证用户信息有效性](#21-userinfo)  
    2.2. [支付到账通知](#22-payment-callback)  
    2.3. [主动查询订单状态](#23-payment-status)  
3. [附录](#3-appendix)  
    3.1. [如何生成签名（Sign）](#31-signing)  
    3.2. [货币代码（Currency Codes）](#32-currency-codes)  
    3.3. [渠道标识码（Provider Ids）](#33-provider-ids)

<div class="page-break"></div>

<a name="1-overview"></a>
## 1. 概述

<a name="11-terminology"></a>
### 1.1. 术语
* `CP` - 游戏开发商
* `SDK`，`SDK 客户端` - 任玩游戏提供给 `CP` 的客户端 SDK
* `SDK 服务器` - 任玩游戏提供的服务器，与 `SDK` 以及 `CP 服务器` 进行通讯

<a name="12-purpose"></a>
### 1.2. 目的
本文档主要针对 `SDK 服务器` 各个接口的说明及调用方法。开发人员可以通过阅读本文档并结合 `测试 DEMO` 接入 `SDK`。

<a name="13-general"></a>
### 1.3. 通用
* 所有的 `请求` 和 `响应` 内容的字符集皆为 `utf-8`；
* `url` 里的所有参数值 `必须` 做 `urlencode` 编码；
* 如果 `POST` 请求的 `Content-Type` 是 `application/x-www-form-urlencoded`，`body` 里的所有参数也 `必须` 做 `urlencode` 编码。

<div class="page-break"></div>

<a name="2-apis"></a>
## 2. 接口列表

<a name="21-userinfo"></a>
### 2.1. 验证用户信息有效性
通过 `SDK 客户端` 获取 `Access Token` 成功后，可以用它向 `SDK 服务器` 请求用户资源，示例如下：

```text
GET https://gameportal.com/resource/userinfo?access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v
```

> 测试环境下请调用测试服务器接口，示例如下：
```
GET http://passport.test.com/resource/userinfo?access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v
```

如果请求成功，服务器将返回类似如下格式的 `JSON` 数据：

```json
{
    "id":"1000",                // 用户唯一标识
    "passport_id":"1000",       // id 的别名，值与 id 一致
    "username":"Fishdrowned",
    "email":"fishdrowned@gmail.com",
    "mobile":"137XXXXXXXX",
    "avatar": "http://avatar.static.com/uploads/avatar/4d/Z9/4cCx.png",
    "nickname":"Fishdrowned",
    "sex": 0,                   // 0 - 未知，1 - 男，2 - 女
    "province": 1, 
    "province_name":"北京市",
    "city": 2,
    "city_name":"市区"
}
```

如果请求失败，服务器将返回类似如下格式的 `JSON` 数据：

```json
{
    "status":401,
    "error":"unauthorized",
    "error_message":"Access token is not valid"
}
```

<div class="page-break"></div>

<a name="22-payment-callback"></a>
### 2.2. 支付到账通知
用户完成支付之后，`SDK 服务器` 会给 CP 服务器发起 `POST` 回调，通知订单处理结果，示例如下：

```text
POST http://game-cp.com/callback

trade_id=orderid123456&
appgame_order_id=agorderid123456&
client_id=lsdpuqrwqljw&
currency=CNY&
amount=10&
amount_in_currency=10&
status=complete&
time=1392803618&
provider=Appgame&
private_info=private_info&
version=1.1&
sandbox=0&
sign=the_callback_sign
```

> 注：
>
> * `http://game-cp.com/callback` 由 CP 提供，在调用 SDK 发起支付时，用 `MasterPayInfo.setDeveloperUrl()` 传入。
> * 建议使用 `https` 回调地址以提高安全性。

CP 收到通知之后请处理支付结果，并返回字符串 `ok` 表示已收到通知。

若 `SDK 服务器` 发送通知请求之后，未得到 `ok` 响应，则会在一段时间内尝试重新发起请求。

尝试重发间隔为：1 分钟，2 分钟，10 分钟，30 分钟，1 小时，2 小时，4 小时，12 小时，24 小时，最多重发 9 次。

<div class="page-break"></div>

回调参数解释：

|字段名称|必现|字段说明|
|--------|----|--------|
|`trade_id`|Y|CP 提交的订单号|
|`appgame_order_id`|Y|支付系统生成的订单号|
|`client_id`|Y|应用ID，用户标识游戏|
|`amount`|Y|交易金额，以"元"为单位|
|`amount_in_currency`|Y|经过汇率计算的交易金额，以汇率的币种为单位|
|`currency`|Y|交易货币代码，如 `CNY`<br>详情请见 [3.2. 货币代码](#32-currency-codes)|
|`status`|Y|订单支付状态：<ul><li>`complete` - 完成</li><li>`failed` - 失败</li><li>`canceled` - 已取消</li></ul>|
|`time`|Y|发起回调请求的时间戳，格式为 Unix Timestamp，单位为秒|
|`provider`|Y|支付渠道标识码，根据 CP 接入的渠道而异<br>详情请见 [3.3. 渠道标识码](#33-provider-ids)|
|`private_info`|N|此字段取决于 CP 发起支付请求时：<ul><li>若提供 `private_info`，则原值返回;</li><li>若未提供，则无此参数。</li></ul>|
|`version`|Y|回调版本号<ul><li>`1.0` - 使用 `Client Secret` 进行签名</li><li>`1.1` - 使用 `Server Secret` 进行签名</li></ul>|
|`product_id`|N|当渠道为 Apple（IOS） 时出现，用于校验商品是否有效|
|`sandbox`|N|当渠道为 Apple（IOS） 时出现，用于判断订单是否在沙箱环境中。<ul><li>`0` - 正式支付</li><li>`1` - 沙箱支付</li></ul>|
|`sign`|Y|通知请求签名，用于验证通知有效性<br>详情请见 [3.1. 如何生成签名（Sign）](#31-signing)|

<div class="page-break"></div>

<a name="23-payment-status"></a>
### 2.3. 主动查询订单状态
CP服务器通过本接口使用 `trade_id` 来查询订单状态，示例如下：

```text
GET https://gamepay.com/api/order/status-by-client?
trade_id=orderid123456&
client_id=lsdpuqrwqljw&
t=1503644544&
sign=the_callback_sign
```

参数解释：

|字段名称|必填|字段说明|
|--------|----|--------|
|`trade_id`|Y|CP 提交的订单号|
|`client_id`|Y|应用ID，用户标识游戏|
|`t`|Y|10位时间戳，精确到秒|
|`sign`|Y|通知请求签名，用于验证通知有效性<br>详情请见 [3.1. 如何生成签名（Sign）](#31-signing)|

> 如果请求*成功*，返回类似如下格式的 JSON 数据：

```json
{
  "status": "success",
  "error_code": 0,
  "error_message": "",
  "data": {
    "sandbox": "0",               //是否沙箱订单，0 否，1 是
    "status": "complete",         //状态：pending 待支付 , processing, complete 完成, failed 失败 , canceled 取消
    "created_at": "1431482352",
    "completed_at": "1431484620"
  },
  "error": 0
}
```

> 假如失败，返回如下 JSON

```json
{
  "status": "failed",
  "error_code": 4001,
  "error_message": "订单不存在",
  "error": 4001
}
```


<div class="page-break"></div>

<a name="3-appendix"></a>
## 3. 附录

<a name="31-signing"></a>
### 3.1. 如何生成签名（Sign）

将所有参数键值对（参数=值，不包含sign本身）按照参数名从小到大顺序排序，用 `&` 符号连接起来，计算出MD5值，连接上 `Server Secret` <sup>[[1]](#mark-1)</sup> 再次计算 MD5 值即为签名值：

```text
sign = md5(md5("参数1=值1&参数2=值2") + server_secret)
```

> 务必注意：签名的参数和值为原值，不能进行 `urlencode` 操作  
> <a name="mark-1"></a>注 [1]：在 `1.0` 版本中使用 `Client Secret` 进行签名，`1.1` 版本中使用 `Server Secret`

PHP 例子：

```php
<?php
/**
 * 生成签名
 * @param array  $params    回调参数
 * @param string $secret    秘钥
 * @return string
 */
function createSign(array $params, $secret)
{
    unset($params['sign']); // 不包含 sign 本身
    ksort($params);         // 按照参数名排序
    $kv = [];               // 键值对
    foreach ($params as $k => $v) {
        $kv[] = $k . '=' . $v;
    }
    $signString = implode('&', $kv);        // 用 & 符号连接
    return md5(md5($signString) . $secret); // 计算签名
}
```

<a name="32-currency-codes"></a>
### 3.2. 货币代码（Currency Codes）
货币代码采用 [ISO 4217](https://en.wikipedia.org/wiki/ISO_4217)（[中文](https://zh.wikipedia.org/zh-cn/ISO_4217)） 的定义。

常见货币代码示例：

```
CNY - 人民币
USD - 美元
EUR - 欧元
RUB - 俄罗斯卢布
```

<a name="33-provider-ids"></a>
### 3.3. 渠道标识码（Provider Ids）
```html
Appgame     -    
Qihoo360    -    奇虎 360
Baidu       -    百度
Huawei      -    华为
Xiaomi      -    小米
Uc          -    UC
Oppo        -    Oppo
Vivo        -    Vivo
Wandoujia   -    豌豆荚
Jinli       -    金立
Lenovo      -    联想
Coolpad     -    酷派
Meizu       -    魅族
Ftnn        -    4399
Anzhi       -    安智
Songguo     -    松果
Pyw         -    朋友玩
Xtone       -    87873
Downjoy     -    当乐
Kaopu       -    靠谱
Pptv        -    Pptv
Kugou       -    酷狗
Ysdk        -    腾讯应用宝 Ysdk
Gfan        -    机锋
Guopan      -    果盘
Muzhiwan    -    拇指玩
Sina        -    新浪
Sogou       -    搜狗
Iqiyi       -    爱奇艺
Letv        -    乐视
Haima       -    海马玩
Zhuoyi      -    卓易
Youku       -    优酷
Yayawan     -    丫丫玩
Zszst       -    07073
Nubia       -    努比亚
Ccplay      -    虫虫
Jiqu        -    极趣
Oefsy       -    185手游
Mayi        -    火星蚂蚁
Duoku       -    百度多酷
Google      -    Google
Dianyou     -    点游
Migu        -    咪咕
Gm88        -    怪猫
Tongbulv    -    布卡
Acfun       -    A站
Qidian      -    阅文
```
