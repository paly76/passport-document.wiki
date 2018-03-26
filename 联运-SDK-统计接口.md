# 联运 SDK 统计接口

>  正式服务器地址是 http://gameportal.com/

>  测试服务器地址是 http://passport.test.com/ ，开发时可以用此服务器，正式上线再切换到正式服务器

## 接口目录

1. [App 安装（激活）数据接口](#1-app-%E5%AE%89%E8%A3%85%E6%BF%80%E6%B4%BB%E6%95%B0%E6%8D%AE%E6%8E%A5%E5%8F%A3)
2. [错误统计接口](#2%E9%94%99%E8%AF%AF%E7%BB%9F%E8%AE%A1%E6%8E%A5%E5%8F%A3)

### 1. App 安装（激活）数据接口

安装数据接收：

	POST http://passport.com/statistics/activation
	client_id=the_client_id
	channel_id=the_chanel_id
	device_id=the_device_id
	game_server_id=game_server_id
	sdk_version=the_sdk_version
	device=device
	os=os
	osver=osver
	sign_time=unix_timestamp
	sign=the_signature

参数解释：

	client_id (必要参数)		- 客户端在 OAuth 服务器注册的 id
	channel_id (可选参数)		- 渠道id
	device_id (可选参数)		- 设备id
	game_server_id (可选参数)		- 服务器id
	sdk_version (可选参数)		- SDK版本
	device (可选参数)		- 设备类型
	os (可选参数)		- 设备系统
	osver (可选参数)		- 设备系统版本
	sign_time (必要参数)		- Unix 时间戳，精确到秒
	sign (必要参数)				- 请求签名

签名算法：
将所有参数（不包含 **sign** 本身）按照参数名顺序排序，再把所有键值对以“&”字符连接起来，计算出 MD5 hash，然后再加上 **secret** 再次计算 MD5 hash 得到签名值：

	sign=md5(md5("k1=v1&k2=v2&...&sign_time=134567890") + secret)

**注意：**
签名所用 **secret** 并非客户端进行 OAuth 验证时所用的 **secret**，而是 SDK 与激活服务器另外约定的 **secret**。  
sign_time 用于签名，而非真实激活时间，真实激活时间以服务器收到请求的时间为准。

如果请求成功，服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

如果请求失败，服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"failed",
		"error":"invalid_request",
		"error_description":"Invalid client_id."
	}


错误说明

<table>
<tr><th>error（错误代码）</th><th>error_description（错误描述）</th></tr>
<tr><td>sign_time_error</td><td>Installation time error.(安装提交时间错误，1个小时内)</td></tr>
<tr><td>signature_error</td><td>Signature error.(签名错误)</td></tr>
<tr><td>client_id_error</td><td>Client_id_error.(客户端ID错误)</td></tr>
</table>

### 2.错误统计接口

客户端发起请求：

	POST http://passport.com/statistics/error
	client_id=client_id
	channel_id=the_chanel_id
	device_id=the_device_id
	game_server_id=game_server_id
	sdk_version=the_sdk_version
	device=device
	os=os
	osver=osver
	sign_time=unix_timestamp
	error_data={"code":"xxx","msg":"xxxx"}     //错误信息格式请与统计后台协商
	sign=xxxxx //签名，参考APP安装统计接口

参数说明

	client_id (必要参数)		- 客户端在 OAuth 服务器注册的 id
	channel_id (可选参数)		- 渠道id
	device_id (可选参数)		- 设备id
	game_server_id (可选参数)		- 服务器id
	sdk_version (可选参数)		- SDK版本
	device (可选参数)		- 设备类型
	os (可选参数)		- 设备系统
	osver (可选参数)		- 设备系统版本
	sign_time (必要参数)		- Unix 时间戳，精确到秒
	error_data(必要参数)        - 错误信息 json 格式，签名必须包含  
	sign (必要参数)				- 请求签名

如果请求成功，服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"success"
	}

如果请求失败，服务器将返回类似如下格式的 JSON 数据：

	{
		"status":"failed",
		"error":"invalid_request",
		"error_description":"Invalid client_id."
	}


错误说明

<table>
<tr><th>error（错误代码）</th><th>error_description（错误描述）</th></tr>
<tr><td>sign_time_error</td><td>Installation time error.(安装提交时间错误，1个小时内)</td></tr>
<tr><td>signature_error</td><td>Signature error.(签名错误)</td></tr>
<tr><td>client_id_error</td><td>Client_id_error.(客户端ID错误)</td></tr>
<tr><td>error_data_empty</td><td>error data is empty.(必须包含 error_data 参数)</td></tr>
<tr><td>error_data_not_json</td><td>error_data 参数必须为 json 格式</td></tr>
</table>
