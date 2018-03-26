# 支付系统 SDK API 文档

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

> 一、银联支付

1. [发起支付请求](http://git.com/php-developer/php-documents/wikis/pay/parts/unionpay#1-发起支付请求)
1. [主动查询支付结果](http://git.com/php-developer/php-documents/wikis/pay/parts/unionpay#2-主动查询支付结果)

> 二、微信支付

1. [发起支付请求](http://git.com/php-developer/php-documents/wikis/pay/parts/wxpay#1-发起支付请求)
1. [主动查询支付结果](http://git.com/php-developer/php-documents/wikis/pay/parts/wxpay#2-主动查询支付结果)

> 三、易宝支付

1. [专业版](http://git.com/php-developer/php-documents/wikis/pay/parts/yeepay)
1. [标准版](http://git.com/php-developer/php-documents/wikis/pay/parts/yeepay-standard)

> 四、支付宝支付 

1. [支付宝移动支付请求（Alipay MobilePayRequest）](http://git.com/php-developer/php-documents/wikis/pay/parts/alipay#1-支付宝移动支付请求alipay-mobilepayrequest)
1. [支付宝手机网站支付请求（Alipay MobileWebPayRequest）](http://git.com/php-developer/php-documents/wikis/pay/parts/alipay#2-支付宝手机网站支付请求alipay-mobilewebpayrequest)

> 五、爱贝支付

1. [爱贝支付请求（IAppPayRequest）](http://git.com/php-developer/php-documents/wikis/pay/parts/iapppay#1-爱贝支付请求iapppayrequest)

> 六、抵用券支付

1. [用户抵用卷（Coupon）](http://git.com/php-developer/php-documents/wikis/pay/parts/coupon#1-用户抵用卷coupon)

> 七、余额支付

1. [余额支付（BalancePay）](http://git.com/php-developer/php-documents/wikis/pay/parts/balancepay#1-余额支付balancepay)
1. [附加使用余额支付（UseBalance）](http://git.com/php-developer/php-documents/wikis/pay/parts/balancepay#2-附加使用余额支付usebalance)

> 八、IOS 内购

1. [IOS内购支付](http://git.com/php-developer/php-documents/wikis/pay/parts/iospay#1-ios%E5%86%85%E8%B4%AD%E6%94%AF%E4%BB%98)

> 九、天宏支付

1. [天宏APP支付](http://git.com/php-developer/php-documents/wikis/pay/parts/thpay)
    * [发起支付请求](http://git.com/php-developer/php-documents/wikis/pay/parts/thpay#1-发起支付请求)
    * [主动查询支付结果](http://git.com/php-developer/php-documents/wikis/pay/parts/thpay#2-主动查询支付结果)

2. [天宏网页支付](http://git.com/php-developer/php-documents/wikis/pay/parts/thpay_web)
    * [打开支付页面](http://git.com/php-developer/php-documents/wikis/pay/parts/thpay_web#1-打开支付页面)

> 十、Xpay支付

1. [发起支付请求](http://git.com/php-developer/php-documents/wikis/pay/parts/xpay#1-发起支付请求)

> 十一、常规接口

1. [支付回调（Callback）](#1-支付回调callback)
1. [用户消费记录（Order）](#2-用户消费记录order)
1. [取消订单请求（CancelOrder）](#3-取消订单请求cancelorder)
1. [用户设定（Settings）](#4-用户设定settings)
1. [沙箱模式（sandboxModel）](#5-%E6%B2%99%E7%AE%B1%E6%A8%A1%E5%BC%8F-sandboxmodel)
1. [可用支付方式查询](#6-%E5%8F%AF%E7%94%A8%E6%94%AF%E4%BB%98%E6%96%B9%E5%BC%8F%E6%9F%A5%E8%AF%A2-payments)
1. [通用订单状态](#7-通用订单状态)



<hr>



# 十、常规接口

## 1. 支付回调（Callback）
> 用户完成支付之后，支付系统会给开发商服务器发起 POST 回调，通知订单处理结果。

回调请求如下：

```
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

收到通知之后请处理支付结果，并返回字符串 `ok` 表示已收到通知。

若 `SDK 服务器` 发送通知请求之后，未得到 `ok` 响应，则会在一段时间内尝试重新发起请求。

尝试重发间隔为：1 分钟，2 分钟，10 分钟，30 分钟，1 小时，2 小时，4 小时，12 小时，24 小时，最多重发 9 次。

<div class="page-break"></div>

回调参数解释：

|字段名称|必现|字段说明|
|--------|----|--------|
|`trade_id`|Y|提交的订单号|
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


其中回调请求签名的生成方法请见 [如何生成请求签名（Sign）](#如何生成请求签名sign)


## 2. 用户消费记录（Order）
### 2.1 消费过的客户端（游戏）列表
接口 **order/payedClientList**，调用方法：

	POST http://pay.com/api/order/payedClientList
	access_token=the_passport_access_token

> 参数解释：

	access_token (必要参数)		- 客户端在 OAuth 服务器获得的 access_token
> 如果请求成功，支付系统将返回类似如下格式的 JSON 数据：

	{
		"clients":[
			{"client_id":"the_client_id1", "client_name":"Game 1"},
			{"client_id":"the_client_id2", "client_name":"Game 2"}
		]
	}

> 返回结果解释：

	clients				- 客户端列表数组，每个元素标示一个客户端。如果用户未曾支付过，则为空数组
	client_id			- 客户端ID
	client_name			- 客户端名称

### 2.2 订单列表
> 接口 **order/orderList**，调用方法：

	POST http://pay.com/api/order/orderList
	access_token=the_passport_access_token&
	client_id=current&
	condition=["pending", "complete"]&
	position=10&
	page_size=20

> 参数解释：

	access_token (必要参数)		- 客户端在 OAuth 服务器获得的 access_token
	client_id (必要参数)		- 取值范围为："current"，"all"，或者具体某个客户端 ID
	condition (必要参数)		- 取值订单的状态(canceled, complete, failed, pending, processing)JSON格式
	position (必要参数)		- 上一次订单列表请求返回的 position。首次请求请设为 0（用于瀑布式加载）
	page_size (可选参数)		- 每次请求返回的订单数量，默认值为 20

> 如果请求成功，支付系统将返回类似如下格式的 JSON 数据：

	{
		"order_list":[
			{
				"trade_id":"orderid123456",
				"appgame_order_id":"agorderid123456",
				"client_name":"Game 1",
				"product_name":"The Product Name",
				"amount":10,
				"payment_method":"The Payment Method",
				"status":"complete",
				"created_at":1341324896,
				"completed_at":1341324996,
				"failed_at":null,
				"coupon_code":"CPFLGJWIHI77JL48NN",
				"coupon_amount":6,
				"balance_amount":0,
				"cash_paid":4,
			}
		],
		"position":10
	}

> 返回结果解释：

	order_list				- 订单列表数组，每个元素标示一个订单。如果用户未曾支付过，则为空数组
	trade_id				- 开发商提交订单号
	appgame_order_id		- 支付系统生成的订单号
	client_name				- 客户端（游戏）名称
	product_name			- 商品名称
	amount					- 订单金额，单位：元
	payment_method			- 支付方式
	status					- 订单支付状态：complete - 完成；failed - 失败；pending - 待确认；processing - 处理中
	created_at				- 订单创建时间
	completed_at			- 订单完成时间（如未完成则为 null）
	failed_at				- 订单失败时间（如未失败则为 null）
	coupon_code				- 抵用券代码（如无抵用券则为 ""）
	coupon_amount			- 抵用券金额（如无抵用券则为 0）
	balance_amount			- 余额支付金额
	cash_paid				- 现金支付金额
	position				- 当前列表位置，若为 -1 则表示已达最后一页


> 如果请求失败，支付系统将返回类似如下格式的 JSON 数据：

	{
		"error_code":"600020",
		"error_msg":"参数[access_token]不能为空"
	}



## 3. 取消订单请求（CancelOrder）

用户可取消处于 **pending** 状态的订单，以回收该订单中的抵用券。

订单被取消后，将处于 **canceled** 状态，同时通知开发商。

**特别注意**：用户取消订单后，如果继续在支付网关（例如支付宝）上完成支付，因为涉及到财务冲突，以及用户已提前知晓该订单已被本人取消，支付款项 **不会** 被计入原订单，原订单会继续保留 **canceled** 状态。

若用户因为误操作导致上述事件发生，可联系客服人员说明情况退款。

> 接口 **order/cancel**，调用方法：

	POST http://pay.com/api/order/cancel
	access_token=the_passport_access_token&
	trade_id=orderid123456&
	sign=the_signature&

> 参数解释：

	access_token (必要参数)		- 客户端在 OAuth 服务器获得的 access_token
	trade_id (必要参数)			- 开发商提交订单号
	sign (必要参数)				- SDK 请求签名，请见 [如何生成请求签名]

> 如果请求成功，支付系统将返回类似如下格式的 JSON 数据：

	{
		"trade_id":"orderid123456",
		"appgame_order_id":"agorderid123456",
		"amount":"10",
		"status":"canceled"
	}

> 返回结果解释：

	trade_id				- 开发商提交订单号
	appgame_order_id		- 支付系统生成的订单号
	amount					- 金额，单位：元
	status					- 订单支付状态：canceled - 已取消

> 如果请求失败，支付系统将返回类似如下格式的 JSON 数据：

	{
		"error_code":"4008",
		"error_msg":"无法取消订单"
	}



## 4. 用户设定（Settings）

### 4.1 获取用户设定

> 接口 settings

```
GET http://pay.com/api/settings
access_token=the_passport_access_token&
sign=the_signature
```

> 参数解释

```
access_token	(必要参数)		- 客户端在 OAuth 服务器获得的 access_token
sign			(必要参数)		- SDK 请求签名，请见 [如何生成请求签名]
```

> 如果请求**成功**，返回类似如下格式的 JSON 数据：

```json
{
	"password": true,
	"debit_bound": true,
	"credit_bound": false
}
```

> 返回结果解释：

```
password		- 用户是否已设置支付密码，true 或者 false
debit_bound		- 用户是否已绑定储蓄卡，true 或者 false
credit_bound	- 用户是否已绑定信用卡，true 或者 false
```
`debit_bound` 和 `credit_bound` 值会影响忘记密码流程，详见 [13.4 忘记密码](#134-忘记密码)

> 如果发生*错误*，返回类似如下格式的 JSON 数据：

    {
        "error_code": "600020",
        "error_msg" : "用户无效"
    }

### 4.2 设置支付密码

> 接口 settings/password

    POST http://pay.com/api/settings/password
    access_token=the_passport_access_token&
    password=xxxxx&
    password_confirmation=xxxxx&
    sign=the_signature
    
> 参数解释

    access_token (必要参数)             - 客户端在 OAuth 服务器获得的 access_token
    password(必要参数)                  - 密码，必须大于等于6位
    password_confirmation(必要参数)     - 确认密码，必须和password一样
    sign (必要参数)			            - SDK 请求签名，请见 [如何生成请求签名]
    
> 如果请求*成功*，返回类似如下格式的 JSON 数据：

    {
        "status":"success"
    }
    
> 如果发生*错误*，返回类似如下格式的 JSON 数据：

    {
        "error_code": "600020",
        "error_msg" : "密码不能为空"
    }
    

### 4.3 修改支付密码

> 接口 settings/changePassword

    POST http://pay.com/api/settings/changePassword
    access_token=the_passport_access_token&
    old_password=xxxxx&
    password=xxxxx&
    password_confirmation=xxxxx&
    sign=the_signature
    
> 参数解释

    access_token (必要参数)             - 客户端在 OAuth 服务器获得的 access_token
    old_password(必要参数)              - 旧密码
    password(必要参数)                  - 密码，必须大于等于6位
    password_confirmation(必要参数)     - 确认密码，必须和password一样
    sign (必要参数)			            - SDK 请求签名，请见 [如何生成请求签名]
    
> 如果请求*成功*，返回类似如下格式的 JSON 数据：

    {
        "status":"success"
    }
    
> 如果发生*错误*，返回类似如下格式的 JSON 数据：

```json
{
	"error_code": "600020",
	"error_msg" : "旧密码不正确"
}
```

### 4.4 忘记密码
用户设置了支付密码之后，可通过忘记密码接口来重设密码。

通过 [4.1 获取用户设定](#41-获取用户设定) 可得知用户是否已设置支付密码。

如果用户未设置支付密码，则不应调用忘记密码接口。
> 接口 **settings/forgetPassword**

```
POST http://pay.com/api/settings/forgetPassword
type=the_type&
access_token=the_passport_access_token&
password=xxxxx&
password_confirmation=xxxxx&
id_card=xxxx&
owner=xxxx&
cvv2=xxxx&
validthru=xxxx&
phone=xxxxx&
cardno=xxxxx&
login_password=xxxx&
sign=the_signature
```

> 参数解释

```
type			(必要参数)			- 根据什么来重设密码：debit - 储蓄卡资料；credit - 信用卡资料；login - 登录密码
```
不同的 `type`，请求参数有所不同。

根据储蓄卡资料重设密码，[4.1 获取用户设定](#41-获取用户设定) `debit_bound` 为 **true** 时可用：
```
type			(必要参数)			- debit
access_token	(必要参数)			- 客户端在 OAuth 服务器获得的 access_token
password		(必要参数)			- 密码，必须大于等于 6 位
password_confirmation	(必要参数)	- 确认密码，必须和 password 一样
id_card			(必要参数)			- 身份证号码，例如： 440602199012120999
owner			(必要参数)			- 用户姓名，例如：骆大哥
phone			(必要参数)			- 手机号码，例如：13800138000
cardno			(必要参数)			- 储蓄卡卡号，例如：6228480000000000
sign			(必要参数)			- SDK 请求签名，请见 [如何生成请求签名]
```

根据信用卡资料重设密码，[4.1 获取用户设定](#41-获取用户设定) `credit_bound` 为 **true** 时可用：
```
type			(必要参数)			- credit
access_token	(必要参数)			- 客户端在 OAuth 服务器获得的 access_token
password		(必要参数)			- 密码，必须大于等于 6 位
password_confirmation	(必要参数)	- 确认密码，必须和 password 一样
cvv2			(必要参数)			- 信用卡背后3位数字，例如：123
validthru		(必要参数)			- 信用卡有效期，例如：0916
phone			(必要参数)			- 手机号码，例如：13800138000
cardno			(必要参数)			- 信用卡卡号，例如：6228480000000000
sign			(必要参数)			- SDK 请求签名，请见 [如何生成请求签名]
```

根据登录密码重设密码，[4.1 获取用户设定](#41-获取用户设定) `debit_bound` 和 `credit_bound` 皆为 **false** 时可用：
```
type			(必要参数)			- login
access_token	(必要参数)			- 客户端在 OAuth 服务器获得的 access_token
password		(必要参数)			- 密码，必须大于等于 6 位
password_confirmation	(必要参数)	- 确认密码，必须和 password 一样
login_password	(必要参数)			- Passport 登录密码
sign			(必要参数)			- SDK 请求签名，请见 [如何生成请求签名]
```

> 如果请求 **成功**，返回类似如下格式的 JSON 数据：

```json
{
	"status":"success"
}
```

> 如果发生 **错误**，返回类似如下格式的 JSON 数据：

```json
{
	"error_code": "600020",
	"error_msg" : "身份信息验证失败"
}
```

## 5. 沙箱模式 sandboxModel

沙箱模式：填写指定信息的时候，跳过支付网关（即无需实际支付），完成支付过程。

> 以下3种支付支持使用沙箱模式

    1、储蓄卡支付（DebitPay）
    2、信用卡支付（CreditPay）
    3、绑卡支付（BindPay）
    
#### 1) 储蓄卡支付 指定填写信息：

    'phone'   => '13800138000',         //电话
    'cardno'  => '6228480000000001'     //卡号
    
#### 2) 信用卡支付 指定填写信息：

    'phone'   => '13800138000',         //电话
    'cardno'  => '6228480000000000'     //卡号
    
#### 3) 绑卡支付 指定填写信息：

    'bind_id' => '1111111111'           //绑卡号
    
其余信息请参考相应的支付说明。


## 6. 可用支付方式查询 Payments

> 接口 settings/payments

    POST http://pay.com/api/settings/payments
    access_token=the_passport_access_token&
    sign=the_signature
    
> 参数解释

    access_token (必要参数)             - 客户端在 OAuth 服务器获得的 access_token
    sign (必要参数)			            - SDK 请求签名，请见 [如何生成请求签名]
    
> 如果请求*成功*，返回类似如下格式的 JSON 数据：

    {
        "status":"success",
        "client_id": "INTERNAL-tester",
        "switch": {
            "wxpay": "1",                       //微信支付
            "unionpay": "1",                    //银联支付
            "yeepay_standard": "1",             //易宝（标准版）  
            "yeepay": "1",                      //易宝（专业版）  
            "balance_pay": "1",                 //余额支付
            "iapppay": "1",                     //爱贝支付   
            "alipay": "1",                      //支付宝 
            "yeepay_card": "1",                 //易宝非银行卡 
            "provider_pay": "1",                //渠道支付
            "thpay": "1"                        //天宏支付    
        }
    }
    // 字符串1: 该支付渠道可用
    // 字符串0: 该支付渠道不可用
    
> 如果发生*错误*，返回类似如下格式的 JSON 数据：

```json
{
	"status": "failed",
	"message" : "客户端不存在"
}
```

## 7. 通用订单状态

    GET http://pay.com/api/order/status
    access_token=the_passport_access_token&
    trade_id=xxxx
    
> 参数解释

    access_token (必要参数)             - 客户端在 OAuth 服务器获得的 access_token
    trade_id (必要参数)                 - 订单 trade_id

> 如果请求*成功*，返回类似如下格式的 JSON 数据：

```json
{
  "status": "success",
  "error_code": 0,
  "error_message": "",
  "data": {
    "sandbox": "0",           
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
