# sdk服务端angularjs api文档

```code
正式服务器地址是 http://sdk.4gvv.com/api/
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
1. [礼包列表](#1-package)
2. [礼包详情](#2-package-info)
3. [领取礼包](#3-package-pick)
4. [游戏详情](#4-games)
5. [活动列表](#5-active)
6. [活动详情](#6-active-info)
7. [攻略列表](#7-raiders)
8. [攻略详情](#8-raiders-info)


<a name="1-package"></a>
## 1. 礼包列表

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
                  game_id: "EBY2ujvr7fhmxo0H",
                  name: "礼包名称",
                  info: "礼包介绍",
                  type: 1,     -  礼包类型,1-普通,2-签到
                  total: 2,    -   礼包数量
                  use: 0,      -   已领礼包数量
                  use_way: "",   -   礼包使用方法
                  start_time: 1510329600,   -   开始时间
                  end_time: 1511539200,     -  结束时间
                  is_pick: 1      -     是否可以领取
            }
            ]
      }
}
```

<a name="2-package-info"></a>
## 2. 礼包详情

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
                  game_id: "游戏id",
                  name: "游戏名称",
                  info: "礼包介绍",
                  type: 1, - 礼包类型,1-普通,2-签到
                  total: 3, - 礼包数量
                  use: 0, - 已领礼包数量
                  use_way: "使用方法",
                  start_time: "2017-11-07 00:00:00", - 开始时间
                  end_time: "2017-11-15 00:00:00", - 结束时间
                  use_status: "剩余100%"  -   剩余百分比
                  code: "",   -  礼包码,没领取过的返回空
            }
      }
}
```

<a name="3-package-pick"></a>
## 3. 领取礼包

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
            code: "kkkkk1"  -  礼包码,
      }
}
```

<a name="4-games"></a>
## 4. 游戏详情

名称：
```code
games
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
            name: '游戏名称', 
            icons: "游戏icon"  
      }
}
```

<a name="5-active"></a>
## 5. 活动列表

名称：
```code
active
```

参数：
```code
page - 分页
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
                        title: "标题",
                        pic: "缩略图url,为空标识没有缩略图"
                  }
            ]
      }
}
```

<a name="6-active-info"></a>
## 6. 活动详情

名称：
```code
active/info
```

参数：
```code
package_id - 活动id
```

返回：
```code
{
      error: 0,
      result: {
            info: {
                  id: 1,
                  game_id: "游戏id",
                  title: "标题",
                  pic: "缩略图url",
                  status: 1,
                  created_at: 1510130530, - 发布时间
                  content: "内容"
            }
      }
}
```

<a name="7-raiders"></a>
## 5. 攻略列表

名称：
```code
raiders
```

参数：
```code
page - 分页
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
                        title: "标题",
                        pic: "缩略图url,为空标识没有缩略图"
                  }
            ]
      }
}
```

<a name="8-active-info"></a>
## 8. 攻略详情

名称：
```code
raiders/info
```

参数：
```code
package_id - 攻略id
```

返回：
```code
{
      error: 0,
      result: {
            info: {
                  id: 1,
                  game_id: "游戏id",
                  title: "标题",
                  pic: "缩略图url",
                  status: 1,
                  created_at: 1510130530, - 发布时间
                  content: "内容"
            }
      }
}
```