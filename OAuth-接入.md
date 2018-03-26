# 帐号中心 OAuth 文档

**假设 OAuth 服务器地址是 https://passport.com/ ，应用的地址是 http://client.local/**

**账号中心测试服务器地址是 http://passport.test.com/ ，开发时可以用此服务器，正式上线再切换到正式服务器**

## 目录 Table of Content
1. [WEB应用流程](#1-web-应用流程)  
	1.1 [获取 Authorization Code](#11-获取-authorization-code)  
	1.2. [获取 Access Token](#12-获取-access-token)  
	1.3. [通过 Access Token 获取用户资源](#13-通过-access-token-获取用户资源)  
	1.4. [刷新 Access Token](#14-刷新-access-token)  
1. [通过用户名与密码直接登录流程](#2-通过用户名与密码直接登录流程)  
	2.1. [获取 Access Token](#21-获取-access-token)  
	2.2. [通过 Access Token 获取用户资源](#22-通过-access-token-获取用户资源)  
	2.3. [刷新 Access Token](#23-刷新-access-token)
1. [手机短信验证码登录](#3-手机短信验证码登录)  
	3.1. [发送验证码](#31-发送验证码)  
	3.2. [验证验证码，获取 Access Token](#32-验证验证码-获取-Access-Token)
1. [用户注册接口](#4-用户注册接口)  
	4.1. [普通注册（用户名密码注册）](#41-普通注册用户名密码注册)  
	4.2. [手机注册](#42-手机注册)  
	4.3. [一键注册](#43-一键注册)  
1. [修改密码接口](#5-修改密码接口)  
1. [修改用户资料](#6-修改用户资料)
1. [退出登录](#7-退出登录)  
1. [绑定手机](#8-绑定手机)  
1. [解绑手机](#9-解绑手机)  
1. [找回密码](#10-找回密码)  
	10.1. [手机找回密码](#101-手机找回密码)  
	10.2. [邮箱找回密码](#102-邮箱找回密码)  
1. [修改邮箱](#11-修改邮箱)  
1. [第三方登录 API](#12-第三方登录-api)  
	12.1. [微信登录](#121-微信登录)  
1. [实名认证](#13-实名认证)
1. [客户端资料](#14-客户端资料)
1. [修改用户名](#15-修改用户名)

附录 Appendix：
1. [地址信息（省市）](#a1-地址信息省市)
1. [实现游客登录](#a2-实现游客登录)


## 1. WEB 应用流程
### 1.1. 获取 Authorization Code
客户端打开 OAuth 服务器的 **oauth/authorize** 页面，示例如下：

	GET https://passport.com/oauth/authorize?
	client_id=the_client_id&
	redirect_uri=http://client.local/callback&
	response_type=code&
	scope=userinfo&
	state=1234567890

参数解释：

	client_id (必要参数)		- 客户端在 OAuth 服务器注册的 id
	redirect_uri (必要参数)		- 客户端在 OAuth 服务器注册的回调地址，用来接收 Authorization Code 的回调地址
	response_type (必要参数)	- 固定值 'code'
	scope (必要参数)			- 客户端想要获取资源的权限代码，可同时指定多个，用逗号分隔：目前只有 userinfo (用户信息)
	state (可选参数)			- 随机字符串，当 Authorization Code 获取成功时，此参数会返回给客户端，可以用来防范 CSRF 攻击

在发送过程中，Oauth服务器会先后跳转到用户登录页面及用户授权确认页面；  
如果用户确认授权，客户端会被重定向到 **redirect_uri**，且会附带 Authorization Code，如下所示：

	http://client.local/callback?code=XYZ123&state=1234567890

如果用户不同意授权，客户端会被重定向到 **redirect_uri**，且会附带错误信息，如下所示：

	http://client.local/callback?error=access_denied

如果请求失败，如 client_id 错误，OAuth 服务器将返回类似如下格式的JSON数据：

	{"status":400,"error":"bad_request","error_message":"Client authentication failed"}

### 1.2. 获取 Access Token
客户端获取 Authorization Code 成功后，就可以用它向 OAuth 服务器发送请求 **oauth/access_token** 来获取 Access Token，示例如下：

	POST https://passport.com/oauth/access_token?
	grant_type=authorization_code&
	client_id=the_client_id&
	client_secret=the_client_secret&
	redirect_uri=http://client.local/callback&
	code=XYZ123&
	scope=userinfo

参数解释：

	grant_type (必要参数)		- 固定值 'authorization_code'
	client_id (必要参数)		- 客户端在 OAuth 服务器注册的 id
	client_secret (必要参数)	- 客户端在 OAuth 服务器注册时获取到的密码
	redirect_uri (必要参数)		- 客户端在 OAuth 服务器注册的回调地址
	code (必要参数)				- 在 1.1. 获取的 Authorization Code
	scope (必要参数)			- 客户端想要获取的资源，与 1.1. 的 scope 保持一致
	
**重要**：redirect_uri 与 scope 要跟 **1.1.** 发送的值保持一致;

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"access_token":"lfd7QK3uvZV8xOgoBYbmKNKD1JMmn9gnu70ePdBH",
		"token_type":"bearer",
		"expires":1423473111,
		"expires_in":3600,
		"refresh_token":"M02XNWFEQw8UncDfVkXWuNigZpi8sOJiOyjln7kx",
		"refresh_token_expires":1424074311,
		"refresh_token_expires_in":604800
	}

如果请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"error":"invalid_request",
		"error_description":"The user credentials were incorrect."
	}

### 1.3. 通过 Access Token 获取用户资源
客户端获取 Access Token 成功后，就可以用它向 OAuth 服务器请求用户资源，示例如下：

	GET https://passport.com/resource/userinfo?access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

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
		"description": "xxxxx",
		"social": false,                        //是否通过第三方登录
		"social_id": "Uc|120473210573083",       //使用 "|" 分隔, 前者是渠道标识, 后者是 渠道的用户唯一标识
                "identification": true             //是否实名认证过，true已经实名认证，false 没有实名认证
                "is_quick":1   //是否快速注册,1-是,0-否,只有为1才可以修改用户名
	}

如果请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status":401,
		"error":"unauthorized",
		"error_message":"Access token is not valid"
	}

### 1.4. 刷新 Access Token
获取到的 Access Token 都有过期时间，默认是一小时（具体请参考 **expires**（Unix时间戳） 和 **expires_in**（Access Token有效秒数））。Access Token 过期后，可通过像 OAuth 服务器发送请求 **oauth/access_token** 来获取新的 Access Token，示例如下：

	POST https://passport.com/oauth/access_token?
	grant_type=refresh_token&
	client_id=the_client_id&
	client_secret=the_client_secret&
	refresh_token=XYZ123

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据（与 **1.2.** 格式相同）：

	{
		"access_token":"5TAXy7Vzuc7dUzlHdiW4TjeSxQxUSDL0ilSNTI0k",
		"token_type":"bearer",
		"expires":1423479469,
		"expires_in":3600,
		"refresh_token":"28OEqKQMVXqkQI2OQ4SyCfBAQFiAqfuWLvoUmraK",
		"refresh_token_expires":1424080669,
		"refresh_token_expires_in":604800
	}

如果请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"error":"invalid_request","error_description":"The request is missing a required parameter......"}

如果 `refresh_token无效` ，将返回如下 JSON :

        {"error":"invalid_refresh","error_description":"The refresh token is invalid."}

**注意：**

> Refresh Token 一样存在过期时间，默认是7天（具体参考 **refresh_token_expires** 和 **refresh_token_expires_in**）；  
> 请求 **oauth/refresh_token** 同样会产生新的 Refresh Token，旧 Refresh Token 自动失效；  
> Refresh Token 过期后，需重新返回执行 **1.1.** 。

## 2. 通过用户名与密码直接登录流程
通过用户名与密码直接获取 AccessToken（因为存在安全问题，不推荐在第三方客户端使用）

### 2.1 获取 Access Token
客户端直接向 OAuth 服务器发起 **oauth/access_token** 请求，示例如下：

	POST https://passport.com/oauth/access_token?
	grant_type=password&
	client_id=the_client_id&
	client_secret=the_client_secret&
	scope=userinfo&
	username=the_username&
	password=the_password&
	extra_data={"cps_id":"the_cps_id","device_id":"the_device_id","sdk_version":"the_sdk_version","device":"device","os":"os","osver":"osver","game_server_id":"game_server_id"}

参数解释：

	grant_type (必要参数)		- 固定值 'password'
	client_id (必要参数)		- 客户端在 OAuth 服务器注册的 id
	client_secret (必要参数)	- 客户端在 OAuth 服务器注册时获取到的密码
	scope (必要参数)			- 客户端想要获取资源的权限代码，可同时指定多个，用逗号分隔：目前只有 userinfo (用户信息)
	username (必要参数)			- 用户名
	password (必要参数)			- 用户密码
	extra_data (可选参数 - SDK 联运统计所用)	- 额外参数，其中包含：
		game_server_id (可选参数)	- 服务器id
		cps_id (可选参数)	- 渠道id （任玩堂 - Appgame）
		device_id (可选参数)	- 设备id
		sdk_version (可选参数)	- SDK版本
		device (可选参数)	- 设备类型
		os (可选参数)	- 设备系统 
		osver (可选参数)	- 设备系统版本


如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据（与 **1.2.** 格式相同）：

	{
		"access_token":"5TAXy7Vzuc7dUzlHdiW4TjeSxQxUSDL0ilSNTI0k",
		"token_type":"bearer",
		"expires":1423479469,
		"expires_in":3600,
		"refresh_token":"28OEqKQMVXqkQI2OQ4SyCfBAQFiAqfuWLvoUmraK",
		"refresh_token_expires":1424080669,
		"refresh_token_expires_in":604800
	}

如果用户名或密码无效或者请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"error":"invalid_credentials","error_description":"The user credentials were incorrect."}

### 2.2. 通过 Access Token 获取用户资源

同 [1.3. 通过 Access Token 获取用户资源](#13-通过-access-token-获取用户资源)  

### 2.3. 刷新 Access Token
同 [1.4. 刷新 Access Token](#14-刷新-access-token)  

## 3. 手机短信验证码登录
### 3.1. 发送验证码

	POST https://passport.com/oauth/access_token?
	grant_type=mobile&
	action=send&
	client_id=the_client_id&
	client_secret=the_client_secret&
	scope=userinfo&
	mobile=the_username&

参数解释：

	grant_type (必要参数)		- 固定值 'mobile'
	action (必要参数)       	- 固定值 'send'
	client_id (必要参数)		- 客户端在 OAuth 服务器注册的 id
	client_secret (必要参数)	- 客户端在 OAuth 服务器注册时获取到的密码
	scope (必要参数)			- 客户端想要获取资源的权限代码，可同时指定多个，用逗号分隔：目前只有 userinfo (用户信息)
	mobile (必要参数)			- 手机号码

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

如果手机号码无效无效或者请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"error":"sms_sending_failure","error_description":"The SMS cannot be sent to specified mobile number."}

### 3.2. 验证验证码，获取 Access Token

```
    POST https://passport.com/oauth/access_token?
    grant_type=mobile&
    action=verify&
    client_id=the_client_id&
    client_secret=the_client_secret&
    scope=userinfo&
    mobile=the_mobile&
    captcha=the_captcha&
```

参数解释：

```
    grant_type (必要参数)		- 固定值 'mobile'
    register_type (必要参数)	- 固定值 'verify'
    client_id (必要参数)		- 客户端在 OAuth 服务器注册的 id
    client_secret (必要参数)	- 客户端在 OAuth 服务器注册时获取到的密码
    scope (必要参数)			- 客户端想要获取资源的权限代码，可同时指定多个，用逗号分隔：目前只有 userinfo (用户信息)
    mobile (必要参数)			- 手机号码
    captcha (可选参数)		- 手机验证码
```

返回值与错误信息与 [4.1. 普通注册（用户名密码注册）](#41-普通注册用户名密码注册) 格式相同。

在提交必要参数情况下，OAuth 服务器返回错误详解

       error（错误代码）                         error_description（错误描述）
       mobile_field_required                   The mobile field is required.(没有提交手机参数)
       mobile_format_error                     Mobile phone number format error.(手机格式错误)
       mobile_has_use                          Mobile phone number has been registered users.(手机号码已被注册)
       captcha_field_required                  The Mobile phone verification field is required.(没有提交验证码参数)
       verification_code_expired               Mobile phone verification code expired.(验证码过期)
       verify_exceeds_limit                    Verify the number exceeds limit.(验证次数超过限制(一天12次))                          
       verification_code_validation_error      Mobile phone verification code validation error.(验证失败) 
       initial_password_error                  The initial password error.（初始密码错误）
       initial_password_field_required         The initial password field is required.(没有提交初始密码参数)

## 4. 用户注册接口
### 4.1. 普通注册（用户名密码注册）
客户端向 OAuth 服务器发起 **oauth/register** 请求，示例如下：

	POST https://passport.com/oauth/register?
	grant_type=register&
	register_type=username&
	client_id=the_client_id&
	client_secret=the_client_secret&
	scope=userinfo&
	username=the_username&
	password=the_password&
	extra_data={"cps_id":"the_cps_id","device_id":"the_device_id","sdk_version":"the_sdk_version","device":"device","os":"os","osver":"osver","game_server_id":"game_server_id"}

参数解释：

	grant_type (必要参数)		- 固定值 'register'
	register_type (必要参数)	- 固定值 'username'
	client_id (必要参数)		- 客户端在 OAuth 服务器注册的 id
	client_secret (必要参数)	- 客户端在 OAuth 服务器注册时获取到的密码
	scope (必要参数)			- 客户端想要获取资源的权限代码，可同时指定多个，用逗号分隔：目前只有 userinfo (用户信息)
	username (必要参数)			- 用户名
	password (必要参数)			- 用户密码
	extra_data (可选参数 - SDK 联运统计所用)	- 额外参数，其中包含：
		game_server_id (可选参数)	- 服务器id
		cps_id (可选参数)	- 渠道id （任玩堂 - Appgame）
		device_id (可选参数)	- 设备id
		sdk_version (可选参数)	- SDK版本
		device (可选参数)	- 设备类型
		os (可选参数)	- 设备系统 
		osver (可选参数)	- 设备系统版本

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据（与 **Step2** 格式相同）：

	{
		"access_token":"5TAXy7Vzuc7dUzlHdiW4TjeSxQxUSDL0ilSNTI0k",
		"token_type":"bearer",
		"expires":1423479469,
		"expires_in":3600,
		"refresh_token":"28OEqKQMVXqkQI2OQ4SyCfBAQFiAqfuWLvoUmraK",
		"refresh_token_expires":1424080669,
		"refresh_token_expires_in":604800
	}

如果用户名或密码无效或者请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"error":"account_exists","error_description":"Another user account already exists in the system with the same credentials."}

在提交必要参数情况下，OAuth 服务器返回错误详解

	    error（错误代码）                    error_description（错误描述）                                                       
       username_field_required          The username field is required.(没有提交用户名参数)
       password_field_required          The password field is required.(没有提交密码参数)
       password_format_error            Password should be no less than 6 words.(密码不能少于6位)
       username_has_been_used           The user name is already in use, please check your username.(用户名已被注册)
       username_format_error            The combination of user name can only use letters, numbers,the underlined.(用户名格式错误(必须全部由字母、数字、中划线或下划线字符构成))
       username_length_error            User name length 3 to 15 words.(用户名长度为3到15个单词)                                                                             


### 4.2. 手机注册
手机注册需先验证手机，然后再注册：  
#### 4.2.1. 发送手机验证码
客户端向 OAuth 服务器发起 **oauth/register** 请求，示例如下：

	POST https://passport.com/oauth/register?
	grant_type=register&
	register_type=send_mobile_captcha&
	client_id=the_client_id&
	client_secret=the_client_secret&
	scope=userinfo&
	mobile=the_mobile

参数解释：

	grant_type (必要参数)		- 固定值 'register'
	register_type (必要参数)	- 固定值 'send_mobile_captcha'
	client_id (必要参数)		- 客户端在 OAuth 服务器注册的 id
	client_secret (必要参数)	- 客户端在 OAuth 服务器注册时获取到的密码
	scope (必要参数)			- 客户端想要获取资源的权限代码，可同时指定多个，用逗号分隔：目前只有 userinfo (用户信息)
	mobile (必要参数)			- 手机号码

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

如果手机号码无效无效或者请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"error":"sms_sending_failure","error_description":"The SMS cannot be sent to specified mobile number."}


在提交必要参数情况下，OAuth 服务器返回错误详解

	    error（错误代码）                 error_description（错误描述）                                             
       mobile_field_required            The mobile field is required.(没有提交手机参数)
       mobile_format_error              Mobile phone number format error.(手机格式错误)
       mobile_has_use                   Mobile phone number has been registered users.(手机号码已被注册)
       mobile_receive_over              The number of mobile phone to receive text messages over the limit.(手机号码接收短信超过限制(1天3次))    
       sms_cannot_be_sent               The SMS cannot be sent to specified mobile number.(短信发送失败)
                                 

#### 4.2.2. 完成注册
客户端向 OAuth 服务器发起 **oauth/register** 请求，示例如下：
```
POST https://passport.com/oauth/register?
grant_type=register&
register_type=mobile&
client_id=the_client_id&
client_secret=the_client_secret&
scope=userinfo&
mobile=the_mobile&
initial_password=the_initial_password&
new_password=the_new_password&
password=the_password&
captcha=the_captcha&
extra_data={"cps_id":"the_cps_id","device_id":"the_device_id","sdk_version":"the_sdk_version","device":"device","os":"os","osver":"osver","game_server_id":"game_server_id"}
```

参数解释：

```
grant_type (必要参数)		- 固定值 'register'
register_type (必要参数)	- 固定值 'mobile'
client_id (必要参数)		- 客户端在 OAuth 服务器注册的 id
client_secret (必要参数)	- 客户端在 OAuth 服务器注册时获取到的密码
scope (必要参数)			- 客户端想要获取资源的权限代码，可同时指定多个，用逗号分隔：目前只有 userinfo (用户信息)
mobile (必要参数)			- 手机号码
initial_password (必要参数)	- 设为空字符串
new_password (必要参数)		- 设为空字符串
password (可选参数)			- 密码。为必填
captcha (可选参数)			- 手机验证码。为必填
extra_data (可选参数)		- 额外参数，SDK 联运统计所用，其中包含：
	game_server_id (可选参数)	- 服务器id
	cps_id (可选参数)	- 渠道id （任玩堂 - Appgame）
	device_id (可选参数)	- 设备id
	sdk_version (可选参数)	- SDK版本
	device (可选参数)	- 设备类型
	os (可选参数)	- 设备系统 
	osver (可选参数)	- 设备系统版本

```

返回值与错误信息与 [4.1. 普通注册（用户名密码注册）](#41-普通注册用户名密码注册) 格式相同。

在提交必要参数情况下，OAuth 服务器返回错误详解

       error（错误代码）                         error_description（错误描述）
       mobile_field_required                   The mobile field is required.(没有提交手机参数)
       mobile_format_error                     Mobile phone number format error.(手机格式错误)
       mobile_has_use                          Mobile phone number has been registered users.(手机号码已被注册)
       captcha_field_required                  The Mobile phone verification field is required.(没有提交验证码参数)
       verification_code_expired               Mobile phone verification code expired.(验证码过期)
       verify_exceeds_limit                    Verify the number exceeds limit.(验证次数超过限制(一天12次))                          
       verification_code_validation_error      Mobile phone verification code validation error.(验证失败) 
       initial_password_error                  The initial password error.（初始密码错误）
       initial_password_field_required         The initial password field is required.(没有提交初始密码参数)

### 4.3. 一键注册
一键注册用户仅提供密码，由系统随机生成用户名  
客户端向 OAuth 服务器发起 **oauth/register** 请求，示例如下：

	POST https://passport.com/oauth/register?
	grant_type=register&
	register_type=quick&
	client_id=the_client_id&
	client_secret=the_client_secret&
	scope=userinfo&
	password=the_password&
	extra_data={"cps_id":"the_cps_id","device_id":"the_device_id","sdk_version":"the_sdk_version","device":"device","os":"os","osver":"osver","game_server_id":"game_server_id"}

参数解释：

	grant_type (必要参数)		- 固定值 'register'
	register_type (必要参数)	- 固定值 'quick'
	client_id (必要参数)		- 客户端在 OAuth 服务器注册的 id
	client_secret (必要参数)	- 客户端在 OAuth 服务器注册时获取到的密码
	scope (必要参数)			- 客户端想要获取资源的权限代码，可同时指定多个，用逗号分隔：目前只有 userinfo (用户信息)
	password (必要参数)			- 用户密码
	extra_data (可选参数 - SDK 联运统计所用)	- 额外参数，其中包含：
		cps_id (可选参数)	- 渠道id （任玩堂 - Appgame）
		game_server_id (可选参数)	- 服务器id 
		device_id (可选参数)	- 设备id
		sdk_version (可选参数)	- SDK版本
		device (可选参数)	- 设备类型
		os (可选参数)	- 设备系统 
		osver (可选参数)	- 设备系统版本

返回值与错误信息与 [3.1. 普通注册（用户名密码注册）](#31-普通注册用户名密码注册) 格式相同。

## 5. 修改密码接口
客户端获取 Access Token 成功后，可以用它向 OAuth 服务器请求修改密码，示例如下：

	POST https://passport.com/resource/user_change_password?
	access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v
	original_password=the_original_password
	password=the_password

参数解释：

	access_token (必要参数)		- 当前获取到的 Access Token
	original_password (必要参数)	- 用户密码
	password (必要参数)			- 新密码

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

如果手机号码无效无效或者请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"status"  "failed", "error":"bad_original_password","error_description":"Original password not match."}


在提交必要参数情况下，OAuth 服务器返回错误详解

	    error（错误代码）                 error_description（错误描述）  
       password_invalid_request         Original password or password missing.（原密码或新密码没有提交）
       password_format_error            Password should be no less than 6 words.（密码不能少于6位）
       bad_original_password            Original password not match.（原密码错误）
       passwords_cannot_be_the_same     The old and new passwords cannot be the same.（原密码和新密码不能相同）
       change_password_failed           Change the password failed.（修改密码错误）
       user_not_found                   Can't find user. （没有该用户）

## 6. 修改用户资料

客户端获取 Access Token 成功后，可以用它向 OAuth 服务器请求修改用户资料，示例如下：

	POST https://passport.com/resource/userinfo/edit?
	access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v&
	nickname=xxxxx&
	avatar=base64(xxxxxx)&
	sex=1&
	province=xxx&
	city=xxx&
	description=惺惺相惜

参数解释：

	access_token (必要参数)		- 当前获取到的 Access Token
	nickname (可选参数)	        - 用户昵称
	avatar (可选参数)			- 头像图片数据 (base64加密后数据）
	sex (可选参数)			    - 性别，可选值（ 0：未知； 1：男； 2：女）
	province  (可选参数)		- 省份ID  （具体值请参看附录：获取region)
	city (可选参数)	            - 城市ID  （具体值请参看附录：获取region)
	description(可选参数)       - 个性签名，字数必须少于150个字符（含中文）

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status": "success"
	}
	
否则，请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
	    "status": "failed", 
	    "error":"province_not_exists",
	    "error_description":"province is not exists."
	}

错误详解

    province_not_exists ： 省份ID不存在
    city_not_exists :      城市ID不存在


## 7. 退出登录
客户端可以显式向 OAuth 服务器请求退出，并删除缓存的 Access Token。示例如下：

	POST https://passport.com/oauth/logout?
	access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v&
	extra_data={"game_server_id":"game_server_id"}

参数解释：

	access_token (必要参数)		- 当前获取到的 Access Token
	extra_data (可选参数)		- 额外参数，SDK 联运统计所用，其中包含：
		game_server_id (可选参数)	- 服务器id

无论请求是否成功，OAuth 服务器都返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

## 8. 绑定手机
用户未绑定手机时，可以向 OAuth 服务器请求绑定手机。绑定手机后，用户将可以使用手机号码登录以及找回密码。

### 8.1. 发送手机验证码
客户端向 OAuth 服务器发起 **resource/bind_mobile** 请求，示例如下：

	POST https://passport.com/resource/bind_mobile?
	access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v&
	step=send_mobile_captcha&
	mobile=the_mobile

参数解释：

	access_token (必要参数)		- 当前获取到的 Access Token
	step (必要参数)				- 固定值 'send_mobile_captcha'
	mobile (必要参数)			- 手机号码

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

如果手机号码无效无效或者手机号已被绑定，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"status": "failed", "error":"sms_sending_failure","error_description":"The SMS cannot be sent to specified mobile number."}

在提交必要参数情况下，OAuth 服务器返回错误详解

	    error（错误代码）                    error_description（错误描述）                                                       
       step_field_required          The step field is required.(没有提交step参数)
       mobile_format_error          Mobile phone number format error.(手机号码格式错误)     
       mobile_has_been_bind         Mobile phone number has been bind to other users.(手机号码已绑定其他用户) 
       mobile_receive_over          The number of mobile phone to receive text messages over the limit.(手机号码接收短信超过限制(1天3次))  
       sms_cannot_be_sent           The SMS cannot be sent to specified mobile number.(短信发送失败)                                                                                     


### 8.2. 检验手机验证码
客户端向 OAuth 服务器发起 **resource/bind_mobile** 请求，示例如下：

	POST https://passport.com/resource/bind_mobile?
	access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v&
	step=verify_mobile_captcha&
	mobile=the_mobile&
	captcha=the_captcha

参数解释：

	access_token (必要参数)		- 当前获取到的 Access Token
	step (必要参数)				- 固定值 'verify_mobile_captcha'
	mobile (必要参数)			- 手机号码
	captcha (必要参数)			- 手机验证码

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

如果请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"status": "failed", "error":"bad_captcha","error_description":"Captcha not match."}

在提交必要参数情况下，OAuth 服务器返回错误详解

	    error（错误代码）                    error_description（错误描述）                                                       
       step_field_required          The step field is required.(没有提交step参数)
       mobile_format_error          Mobile phone number format error.(手机号码格式错误)     
       mobile_has_been_bind         Mobile phone number has been bind to other users.(手机号码已绑定其他用户)                                                                                  
       captcha_field_required       The captcha field is required.(没有提交captcha参数)
       verification_code_expired    Mobile phone verification code expired.(验证码过期)
       verify_exceeds_limit         Verify the number exceeds limit.(验证次数超过限制(一天12次))
       verification_code_validation_error    Mobile phone verification code validation error.(验证失败) 


## 9. 解绑手机
用户已经绑定手机时，可以向 OAuth 服务器请求解绑手机。解绑手机后，用户将无法使用手机号码登录以及找回密码。

### 9.1. 发送手机验证码
客户端向 OAuth 服务器发起 **resource/unbind_mobile** 请求，示例如下：

	POST https://passport.com/resource/unbind_mobile?
	access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v&
	step=send_mobile_captcha

参数解释：

	access_token (必要参数)		- 当前获取到的 Access Token
	step (必要参数)				- 固定值 'send_mobile_captcha'

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

如果手机号码无效无效或者请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"status": "failed", "error":"sms_sending_failure","error_description":"The SMS cannot be sent to specified mobile number."}


在提交必要参数情况下，OAuth 服务器返回错误详解

	    error（错误代码）                    error_description（错误描述）                                                       
       step_field_required          The step field is required.(没有提交step参数)
       mobile_format_error          Mobile phone number format error.(手机号码格式错误)     
       mobile_has_been_bind         Mobile phone number has been bind to other users.(手机号码已绑定其他用户) 
       mobile_receive_over          The number of mobile phone to receive text messages over the limit.(手机号码接收短信超过限制(1天3次))  
       sms_cannot_be_sent           The SMS cannot be sent to specified mobile number.(短信发送失败)                                                                                     


### 9.2. 检验手机验证码
客户端向 OAuth 服务器发起 **resource/unbind_mobile** 请求，示例如下：

	POST https://passport.com/resource/unbind_mobile?
	access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v&
	step=verify_mobile_captcha&
	captcha=the_captcha

参数解释：

	access_token (必要参数)		- 当前获取到的 Access Token
	step (必要参数)				- 固定值 'verify_mobile_captcha'
	captcha (必要参数)			- 手机验证码

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

如果请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"status": "failed", "error":"bad_captcha","error_description":"Captcha not match."}


在提交必要参数情况下，OAuth 服务器返回错误详解

	    error（错误代码）                    error_description（错误描述）                                                       
       step_field_required          The step field is required.(没有提交step参数)
       mobile_format_error          Mobile phone number format error.(手机号码格式错误)     
       mobile_has_been_bind         Mobile phone number has been bind to other users.(手机号码已绑定其他用户)                                                                                   
       captcha_field_required       The captcha field is required.(没有提交captcha参数)
       verification_code_expired    Mobile phone verification code expired.(验证码过期)
       verify_exceeds_limit         Verify the number exceeds limit.(验证次数超过限制(一天12次))
       verification_code_validation_error    Mobile phone verification code validation error.(验证失败) 


## 10. 找回密码
### 10.1. 手机找回密码
绑定手机/手机注册用户才能使用手机找回密码。
#### 10.1.1. 发送手机验证码
客户端向 OAuth 服务器发起 **oauth/oauth_forgot_mobile** 请求，示例如下：

	POST https://passport.com/oauth/oauth_forgot_mobile?
	step=send_mobile_captcha&
	mobile=137XXXXXXXX

参数解释：

	mobile (必要参数)          - 手机
	step (必要参数)	         - 固定值 'send_mobile_captcha'


如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

如果手机号码无效无效或者请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"status": "failed", "error":"sms_sending_failure","error_description":"The SMS cannot be sent to specified mobile number."}


在提交必要参数情况下，OAuth 服务器返回错误详解

	    error（错误代码）                    error_description（错误描述）                                                       
       step_field_required          The step field is required.(没有提交step参数)
       mobile_field_required        The mobile field is required.(没有提交手机参数)
       mobile_format_error          Mobile phone number format error.(手机号码格式错误)     
       mobile_receive_over          The number of mobile phone to receive text messages over the limit.(手机号码接收短信超过限制(1天3次))  
       sms_cannot_be_sent           The SMS cannot be sent to specified mobile number.(短信发送失败)                                                                                     
       user_does_not_exist          The user does not exist.(用户不存在)                                                                                     
                                                                                                      
  
#### 10.1.2. 检验手机验证码
客户端向 OAuth 服务器发起 **oauth/oauth_forgot_mobile** 请求，示例如下：

	POST https://passport.com/oauth/oauth_forgot_mobile?
	step=verify_mobile_captcha&
	mobile=the_mobile&
	captcha=the_captcha

参数解释：

	step (必要参数)				- 固定值 'verify_mobile_captcha'
	mobile (必要参数)				- 第一步提交的手机号码
	captcha (必要参数)			- 手机验证码

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

如果请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"status": "failed", "error":"mobile_field_required","error_description":"The mobile field is required."}

在提交必要参数情况下，OAuth 服务器返回错误详解

	    error（错误代码）                    error_description（错误描述）                                                       
       step_field_required          The step field is required.(没有提交step参数)
       mobile_field_required        The mobile field is required.(没有提交手机参数)
       mobile_format_error          Mobile phone number format error.(手机号码格式错误)                                                                                       
       captcha_field_required       The captcha field is required.(没有提交captcha参数)
       verification_code_expired    Mobile phone verification code expired.(验证码过期)
       verify_exceeds_limit         Verify the number exceeds limit.(验证次数超过限制(一天12次))
       verification_code_validation_error    Mobile phone verification code validation error.(验证失败) 
       user_does_not_exist          The user does not exist.(用户不存在)    


#### 10.1.3. 修改密码
客户端向 OAuth 服务器发起 **oauth/oauth_forgot_mobile** 请求，示例如下：

	POST https://passport.com/oauth/oauth_forgot_mobile?
	step=mobile_change_password&
	mobile=the_mobile&
	captcha=the_captcha&
	password=new_password&
	password_confirmation=password_confirmation&

参数解释：

	step (必要参数)				- 固定值 'mobile_change_password'
	mobile (必要参数)				- 第一步提交的手机号码
	captcha (必要参数)			- 手机验证码
	password (必要参数)			- 新密码
	password_confirmation (必要参数)		- 确认密码

如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success",
		"username":"username"
	}

如果请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"status": "failed", "error":"mobile_field_required","error_description":"The mobile field is required."}

在提交必要参数情况下，OAuth 服务器返回错误详解

	    error（错误代码）                    error_description（错误描述）                                                       
       step_field_required          The step field is required.(没有提交step参数)
       mobile_field_required        The mobile field is required.(没有提交手机参数)
       mobile_format_error          Mobile phone number format error.(手机号码格式错误)     
       password_field_required      The password field is required.(没有提交密码参数)  
       password_inconsistency       Two input password inconsistency.(两次密码输入不一致)   
       password_format_error        Password should be no less than 6 words.(密码不能少于6位)                                                                                    
       user_does_not_exist          The user does not exist.(用户不存在)    
       password_reset_failed        Password reset failed.(重置密码失败)    

### 10.2. 邮箱找回密码
邮箱验证用户才能使用邮箱找回密码。
#### 10.2.1. 发送密码重置请求
客户端向 OAuth 服务器发起 **oauth/oauth_forgot_email** 请求，示例如下：

	POST https://passport.com/oauth/oauth_forgot_email?
	email=the_email

参数解释：

	email (必要参数)          - 邮箱


如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

在提交必要参数情况下，OAuth 服务器返回错误详解

	    error（错误代码）                    error_description（错误描述）                                                       
       email_field_required        The email field is required.(没有提交邮箱参数)   
       mobile_format_error         Email address format error.(邮箱格式错误)                                                                              
       send_mail_failed            Send mail failed.(邮箱发送失败) 
       user_does_not_exist         The user does not exist.(用户不存在)             
                                                                               
                                                                                                                                                                                 
#### 10.2.2. 重置密码
OAuth 服务器发送密码重置链接到用户邮箱，用户进入邮箱，点击链接即可进入重置密码界面。

## 11. 修改邮箱
用户修改邮箱。
#### 11.1. 发送修改邮箱请求
客户端获取 Access Token 成功后，可以用它向 OAuth 服务器请求修改密码，示例如下：

	POST https://passport.com/resource/user_change_email?
	access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v&
	email=123456@com

参数解释：

	access_token (必要参数)         - 当前获取到的 Access Token
	email (必要参数)	               - 新邮箱


如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

如果手机号码无效无效或者请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"status": "failed", "error":"email_field_required","error_description":"The email field is required."}


在提交必要参数情况下，OAuth 服务器返回错误详解

       error（错误代码）             error_description（错误描述）
       email_field_required         The email field is required.(没有提交邮箱参数)
       email_can_not_the_same       The new email and email can not be the same old.(新邮箱和旧邮箱不能相同)
       email_format_error           Email address format error.(邮箱格式错误)
       email_has_been_used          The email has been used by other users.(邮箱已被其他用户使用)

#### 11.2. 修改邮箱
OAuth 服务器发送修改邮箱链接到新邮箱，用户进入新邮箱，点击链接，输入登录密码即可完成修改邮箱。

## 12. 第三方登录 API

### 12.1 微信登录 (本接口为兼容接口，可以使用 11.2 中的微信渠道）

客户端集成微信登录，可独立实现微信登录。

完成登录后，客户端把用户信息传回 Passport，完成 Passport 用户关联。
示例如下：

```
POST https://passport.com/social/sync-app-wx?
data=base64_encoded_user_info
client_id=the_client_id
t=1448527155
token=security_token
```
参数解释：
```
data (必要参数)				- Base64 编码过的微信用户信息 JSON 字符串，即：
							 base64('{"openid":"...", …, "unionid":"..."}"
client_id (必要参数)		- 客户端在 OAuth 服务器注册的 id
t (必要参数)				- Unix时间戳，精确到秒
token (必要参数)			- 安全令牌，生成方法为：md5(md5(data + client_id + t) + client_secret)    [注意：此处data为base64之后的data]
```

如果请求成功，服务器将返回类似如下格式的 JSON 数据：
```json
{
	"status":"ok",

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
	"nickname":"Fishdrowned"
}
```
如果请求失败，服务器将返回类似如下格式的 JSON 数据：
```json
{"status":"failed","message":"Failed to get or create user"}
```

## 13.实名认证

客户端获取 Access Token 成功后，可以用它向 OAuth 服务器实名认证，示例如下：

	POST https://passport.com/resource/identification?
	access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v&
	real_name=张国荣&
	identification_type=1&
	identification_number=440504199801010729

参数解释：

	access_token (必要参数)                 - 当前获取到的 Access Token
	real_name (必要参数)                    - 真实姓名：大于2个字
	identification_type (必要参数)          - 证件类型：1 身份证；暂时只有 1
	identification_number (必要参数)        - 证件号码：暂时只有身份证号码可填


如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

```json
{
    "status":"success"
}
```


如果手机号码无效无效或者请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

```json
{
    "status": "failed", 
    "error":  "invalid_params",
    "error_description":"姓名不能为空"
}
```

## 14.客户端资料

获取客户端对外公开资料

	GET https://passport.com/internal-resource/client-info?client=tmcs
	client=tmcs

参数解释：

	client (必要参数)                 - client_id 客户端ID


如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

```json
{
    "status": 1,
    "error_code": 0,
    "data": {
        "apple_is_identification": "1",         //苹果渠道是否打开实名认证
        "apple_use_third_party_payment": "1"    //苹果渠道是否使用第三方支付
    }
}
```

如果失败，返回：

```json
{
    "status": 0, 
    "error_code":  1004,
    "error_description": "can't find client"
}
```


## 15. 修改用户名
快速注册用户修改用户名,只允许修改一次。
#### 11.1. 发送修改用户名请求
客户端获取 Access Token 成功后，可以用它向 OAuth 服务器请求修改用户名，示例如下：

	POST https://passport.com/resource/user_change_username?
	access_token=aKmsEfsLLmLDpJneSTmyykYYNe4jKiwvn20YAb6v&
	username=123456

参数解释：

	access_token (必要参数)         - 当前获取到的 Access Token
	username (必要参数)	               - 新用户名


如果请求成功，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

如果用户名无效无效或者请求失败，OAuth 服务器将返回类似如下格式的 JSON 数据：

	{"status": "failed", "error":"username_field_required","error_description":"."}


在提交必要参数情况下，OAuth 服务器返回错误详解

       error（错误代码）             error_description（错误描述）
       username_field_required         The username field is required.(没有提交用户名参数)
       username_has_been_used       The new email and email can not be the same old.(用户名已被使用)


# 附录

## A1. 地址信息（省市）

地址信息分2个等级，一个是 省级(province), 另一个是 市级（city)。

> 获取省级列表

```
GET https://passport.com/resource/region/province?access_token=xxxxxxxx
```

返回列表

```
{
    1: {
        id: 1,
        type: 0,
        pid: 0,
        name: "北京市"
    },
    20: {
        id: 20,
        type: 0,
        pid: 0,
        name: "天津市"
    },
    39: {
        id: 39,
        type: 0,
        pid: 0,
        name: "河北省"
    },
    233: {
        id: 233,
        type: 0,
        pid: 0,
        name: "山西省"
    },
    375: {
        id: 375,
        type: 0,
        pid: 0,
        name: "内蒙古自治区"
    },
    ....
    ....
}
```

> 获取市级列表

```
GET https://passport.com/resource/region/city/{id}?access_token=xxxxxxxx
将{id} 替换成省级ID
```

例子，获取河北省下面的所有城市：

```
https://passport.com/resource/region/city/39?access_token=xxxxxxxx
```

返回列表
```
{
    status: 0,
    list: {
        40: {
            id: 40,
            type: 1,
            pid: 39,
            name: "石家庄市"
        },
        
        .....
        
        208: {
            id: 208,
            type: 1,
            pid: 39,
            name: "廊坊市"
        },
        220: {
            id: 220,
            type: 1,
            pid: 39,
            name: "衡水市"
        }
    }
}
```

## A2. 实现游客登录
苹果商店规定应用不能强制用户注册后才能使用（[1](http://thenextweb.com/apple/2010/08/22/apple-rejecting-apps-that-require-user-registration-first/)，[2](http://ourcoders.com/thread/show/3106/)），所以我们需要提供游客模式。

1. 客户端判断是否已保存游客登录凭证，如果是则进入 [通过用户名与密码直接登录流程](#2-通过用户名与密码直接登录流程)；
1. 客户端生成随机密码，调用 [3.3. 一键注册](#33-一键注册)，获取到 **Access Token**；
1. 调用 [1.3. 通过 Access Token 获取用户资源](#13-通过-access-token-获取用户资源)，获取到 **username**；
1. 客户端保存用户名和密码，作为游客登录凭证；
1. 如果在此之后用户绑定手机，则清除游客登录凭证。
