## 接口规范 ##
修订号 	| 日期 |	描述|	修订者 |	批准人/日期 |
---|---|---|---|---|
1.0	|2015/11/28|		接口规范|	夏迎杰	| | 


## 帖子模块（Discovery）
名称	|链接|支持方式|备注
---|---| ---| ---|
[获取热门词](#获取热门词)|/discovery/hotword |post|
[新增帖子](#新增帖子)|/discovery/new|post|
[采纳答案](#采纳答案)|/discovery/adoptAnswer |post|`修改`
[首页](#首页)|/discovery/list|post|
[帖子详情](#帖子详情)|/discovery/detail |post|`修改`
[举报](#举报)|/discovery/accusation |post|
[用户的贴文](#用户的贴文)|/discovery/userList	|post|
[审核](#审核)|/discovery/review |post|
[修改帖文](#修改帖文)|/discovery/modify	|post|
 
## 收藏模块（Favorite）
名称	|链接|支持方式|备注
---|---| ---| ---|
[收藏取消](#收藏取消)|/favorite/action |post|
[获取个人收藏列表](#获取个人收藏列表)|/favorite/list|post|
[获取个人收藏ids](#获取个人ids)|/favorite/ids |post|
[最多收藏](#最多收藏)|/favorite/loves |post|热门内容，按照收藏最多进行排序

## 用户模块（user）
名称	|链接|支持方式|备注
---|---| ---| ---|
[登录](#登录)|/user/login |post|
[第三方登录](#第三方登录)|/user/thirdLogin |post|
[查看其他用户信息](#查看其他用户信息)|/user/info|post|
[注册 ](#注册)|/user/register |post|
[检查名称](#检查名称)|/user/checkName |post|
[修改用户信息](#修改用户信息)|/user/modifyUser |post|
[修改密码](#修改密码)|/user/modifyPw  |post|
[找回密码](#找回密码)|/user/retrievePw  |post|
[推送socketId](#推送socketid)|/user/pushSocketId  |post|
[获取消息](#获取消息)|/user/messages  |post|
[批量获取聊天用户信息](#批量获取聊天用户信息)|/user/listByClientId  |post|用于聊天功能

## 通用模块（common）
名称	|链接|支持方式|备注
---|---| ---| ---|
[上传图片](#上传图片)|/common/uploadImage  |post|
[发送手机验证码 ](#发送手机验证码 )|/common/sendCaptcha|post|
[验证手机验证码 ](#验证手机验证码 )|/common/verifyCaptcha  |post|

## 关系模块（relation）
名称	|链接|支持方式|备注
---|---| ---| ---|
[关注或取消](#关注或取消)|/relation/action  |post|
[获取粉丝或者关注集合 ](#获取粉丝或者关注集合  )|/relation/list |post|


## 评论模块（comment）
名称	|链接|支持方式|备注
---|---| ---| ---|
[评论](#评论)|/comment/reply  |post|
[评论列表 ](#评论列表  )|/comment/list  |post|
[我的跟贴 ](#我的跟贴  )|/comment/discoveryByUser  |post|

## 支付模块（pay）
名称	|链接|支持方式|备注
---|---| ---| ---|
[设置支付密码](#设置支付密码)|/pay/setPayPassword|post|`新增`
阿里支付回调 |/pay/notifyAliPay  |post|`新增`
[充值](#充值)|/pay/deposit  |post|`新增`
[提现](#提现)|/pay/withdraw  |post|`新增`
[查看支付订单](#查看支付订单)|/pay/payOrders|post|`新增`
[查询单条支付订单](#查询单条支付订单)|/pay/payOrder|post|`新增`

##  对象说明
***
###   Discovery对象 
名称	|说明		|数据类型	|是否必须		
---|---|---|---|
detail |信息描述|	String|Y	
 category| 物品类型|	String|Y
 type| 1表示寻找，2表示招领|int|Y
 reward| 酬金 非必须 |double|N
discoveryTime |丢失时间/捡到时间|long|N
 discoveryAddressName |丢失地点/捡到地点（显示地址，比如“亭汇花苑”） |string|N
 discoveryAddressDetail |丢失地点/捡到地点(详细地址包含省市区) |string|N
dlatitude| 物品丢失纬度|double|N
 dlongitude|物品丢失经度 |double|N
latitude |帖子发布纬度|double|Y
 longitude| 帖子发布经度|double|Y 
image| 图片|数组 |N
address |发布信息地点，根据百度api自动获取实际地址| string|Y 
status |状态 //1表示审核通过 2表示需要审核 3.结贴 4被拒绝  5,待支付，6，已支付 `修改`|int|N
createAt |时间 |long|N
replyCount|评论数量 |long|N
favoriteCount|红星数量|long|N
adoptAnswer |采纳答案 如果是审核状态，是没有这个字段，如果是0表示没有答案被采纳，否则是评论的id |long|N
user|user对象|对象|Y

###   User对象 
名称	|说明		|数据类型	|是否必须		
---|---|---|---|
id |用户id|	long|Y
nickName|用户名|string|Y
 img|用户头像|string数组|N
sex|性别 1表示男 ，2表示女，-1表示未设置|int|Y

###   UserDetail对象 
名称	|说明		|数据类型	|是否必须		
---|---|---|---|
id |用户id|	long|Y
nickName|用户名|string|Y
img|用户头像|string数组|N
sex|性别 1表示男 ，2表示女，-1表示未设置|int|Y
birthday|生日|long|Y
fansCount|粉丝数|int|Y
followCount|关注数|int|Y
messageCount|消息数|int|Y
loginName|登录名|String|Y
status|状态,1表示可用，0表示不可用|int|Y
createAt|创建时间|long|Y
tweet|个人简介|String|Y
thirdNo|第三方登陆标示|String|Y
balance|余额|long|Y
registerSource|注册来源0表示本地，1微信，2微博，3qq|int|Y

###   orderRecord对象 
名称	|说明		|数据类型	|是否必须		
---|---|---|---|
orderNo|订单号|String|Y
orderType|1、寻找，2、悬赏|Y
detail |信息描述|	String|Y
status|订单状态 0=待支付、1=订单成功、2=订单取消
userId|用户id|long|Y
createAt|创建时间|Y

###   paymentRecord对象 
名称	|说明		|数据类型	|是否必须		
---|---|---|---|
orderNo|订单号（交易产生订单）|String|Y
serialNo|流水号 （支付产生流水号，传给支付宝这个流水号）|String|Y
money|产生金额|long|Y
type|交易类型1=支付、2=退款,3=提现,4=充值|int|Y
status|支付状态(0=待处理、1=成功、2=失败）|String|Y
channelCode|支付渠道（支付通道代码 "alipay"：支付宝支付 "wechat"：微信支付,"wallet"：零钱支付）|String|Y
description |信息描述|	String|Y
userId|用户id|long|Y
createAt|创建时间|Y

###  接口协议说明   ###
***
请求使用HTTP POST模式。
应答返回json方式，　json格式为：
`code 说明：1为成功 非1为失败`
```
{
"code":1
"msg":""
"data":{}
}
```


##  接口调用请求说明 
***
### 获取热门词
>/discovery/hotword

####输入参数：
暂无参数

####输出参数
名称	|说明		|数据类型			
---|---|---|
data  |帖子类型数组|字符串数组




**返回示例：**
```
{
"code":1
"msg":""
"data":["手机","宠物"]
}
```



### 新增帖子
>/discovery/new

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
detail |信息描述|string| Y
category| 物品类型 |String|Y
type |1表示寻找，2表示招领 |int|Y
reward |酬金 |double|N 
discoveryTime |丢失时间/捡到时间 |long|N
discoveryAddressName| 丢失地点/捡到地点(显示名称) |string|N
discoveryAddressDetail| 丢失地点/捡到地点(详细地址) |string|N
dlatitude |丢失物品的纬度 |double|N
dlongitude |丢失物品的经度 |double|N
address |发布信息地点，根据百度api自动获取实际地址 可为空|string |N
latitude| 发布信息的纬度 |double|Y
longitude| 发布信息的经度 |double|Y
image| 图片|数组|N
####输出参数
[Discovery对象](#discovery对象)




**返回示例：**
```
{
"code":1
"msg":""
"data":{
    discovery对象
}
}
```

### 采纳答案
> /discovery/adoptAnswer

如果帖子带佣金，那么会产生相应的订单，返回相关的订单号
如果帖子类型是寻找，并且有佣金，那么就需要发帖人付款
如果帖子类型是悬赏，并且有佣金，那么需要被采纳答案的人付款
####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
id|帖子id|long| Y
replyId | 评论id |long|Y
####输出参数
名称	|说明		|数据类型	
---|---|---|
[PaymentRecord](#paymentrecord对象)|PaymentRecord对象|object


**返回示例：**
```
{
"code":1
"msg":"ok"
"data":｛orderRecord对象｝
}
```
###  首页
> /discovery/list

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
latitude |纬度|double|N
longitude |经度 |double|N
 status|过滤条件，如果为2表示未审核的帖子，1为审核通过的帖子，不传表示所有|int|N
 gps|1表示使用定位，根据经纬度算出和帖子的距离；0表示不使用定位，默认为0|int|N
 distance|多少米范围内的帖子，默认30000（表示30公里），gps＝1且经纬度存在时有效|long|N
 area|区域，比如上海市松江区|String|N
 page|页数，默认为1|int|N
 size|每页条数，默认为10|int|N
 type|1表示寻找，2表示招领,不传表示所有|int	|N
 category |分类名称 ,不传表示所有|string|N
 reward |表示悬赏 0表示无悬赏，1表示悬赏 |int|N
 keyword|搜索关键字|String|N
####输出参数
名称	|说明		|数据类型			
---|---|---|
[Discovery](#discovery对象)|discovery对象 `gps=1`时里面增加`sort`字段，表示当前距离和发帖的距离，单位以m为计量单位 sort是double类型|对象
page|页数 |long
size|每页条数|long 
totalPage|总条数 |long
totalSize|总条数|long 

，



**返回示例：**
```
"code":1, 
"msg":"",
 "data":[{ discovery 对象}]
 "extra":{
     "page":1,
     "totalPage":2,
     "size":1,
     "totalSize":1 
}
```

	
###  帖子详情
> /discovery/detail

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
id |discovery id|long|Y

####输出参数
名称	|说明		|数据类型			
---|---|
[Discovery对象](#discovery对象)|discovery对象|object
[orderRecord](#orderrecord对象)|orderRecord对象，当帖子被采纳的状态才会有此对象|object

**返回示例：**
```
"code":1, 
"msg":"",
 "data":{ 
 discovery 对象,
 orderRecord:{orderRecord对象}
 } 
}
```
###  举报
> /discovery/accusation

#### 输入参数：	
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
id|帖子id|long| Y
type | 1广告  2 色情 3骚扰 4反对政治 5 其他|long|Y

####输出参数
无

**返回示例：**
```
"code":1, 
"msg":"",
 "data":{ } 
}
```
	
###  用户的贴文
> /discovery/userList

#### 输入参数：	
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
userId |用户的id，如果不存在则查询accessToken用户的帖子 |long|N
type| 1 表示用户审核通过的帖子，2表示未通过的帖子 如果不传表示所有的帖子|int|N
 page|页数，默认为1|int|N
 size|每页条数，默认为10|int|N

####输出参数
名称	|说明		|数据类型			
---|---|---|
discoveryList{[Discovery](#discovery对象)}|discovery对象集合 里面增加`sort`字段，表示当前距离和发帖的距离，单位以m为计量单位 sort是double类型|集合
user|用户对象|user对象
isfans|是否是我的粉丝|boolean
isfllow|是否关注过她|boolean
page|页数 |long
size|每页条数|long 
totalPage|总条数 |long
totalSize|总条数|long 

**返回示例：**
```
"code":1, 
"msg":"",
 "data":{
 discoveryList:[ {discovery 对象}],
 user:{user对象}，
 isfans：false
 isfllow：false
 }
 
 "extra":{
     "page":1,
     "totalPage":2,
     "size":1,
     "totalSize":1 
}
```
###  审核
> /discovery/review

#### 输入参数：	
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
id|帖子id|long| Y
status | 1过 2不过  说明：3次里面2次通过，5次里面3次通过|int|Y

####输出参数
无

**返回示例：**
```
"code":1, 
"msg":"",
 "data":{ } 
}
```
	
###  修改帖文
> /discovery/modify

帖子的状态为1，2能修改，其他状态不能修改

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
id|帖子id|string|Y
detail |信息描述|string| N
category| 物品类型 |String|N
type |1表示寻找，2表示招领 |int|N
reward |酬金 |double|N 
discoveryTime |丢失时间/捡到时间 |long|N
discoveryAddress| 丢失地点/捡到地点 |string|N
dlatitude |丢失物品的纬度 |double|N
dlongitude |丢失物品的经度 |double|N
address |发布信息地点，根据百度api自动获取实际地址 可为空|string |N
latitude| 发布信息的纬度 |double|N
longitude| 发布信息的经度 |double|N
image| 图片|数组|N
####输出参数
[Discovery对象](#discovery对象)

**返回示例：**
```
{
"code":1
"msg":""
"data":{
    discovery对象
}
}
```

---

###  收藏取消
> /favorite/action

帖子的状态为1，2能修改，其他状态不能修改

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
id|帖子id|long|Y
type | 1表示收藏 2表示取消|int| N
####输出参数
通用成功或失败

**返回示例：**
```
{
"code":1
"msg":"ok"
}
```


###  获取个人收藏列表
> /favorite/list

帖子的状态为1，2能修改，其他状态不能修改

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
page|页数，默认为1|int|N
size|每页条数，默认为10|int|N
####输出参数
名称	|说明		|数据类型			
---|---|---|
[Discovery](#discovery对象)|discovery对象 |对象
page|页数 |long
size|每页条数|long 
totalPage|总条数 |long
totalSize|总条数|long 



**返回示例：**
```
{
"code":1
"msg":"ok"
"data":[{ discovery 对象}]
 "extra":{
     "page":1,
     "totalPage":2,
     "size":1,
     "totalSize":1 
}
}
```

###  获取个人ids
> /favorite/ids


####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y

####输出参数
discoveryid 数组


**返回示例：**
```
{ 
"code":1, 
"msg":”ok”, 
"data":[1,2,3] 
}
```

###  最多收藏
> /favorite/loves


####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
page|页数，默认为1|int|N
size|每页条数，默认为10|int|N
####输出参数
名称	|说明		|数据类型			
---|---|---|
[Discovery](#discovery对象)|discovery对象 |对象
page|页数 |long
size|每页条数|long 
totalPage|总条数 |long
totalSize|总条数|long 



**返回示例：**
```
{
"code":1
"msg":"ok"
"data":[{ discovery 对象}]
 "extra":{
     "page":1,
     "totalPage":2,
     "size":1,
     "totalSize":1 
}
}
```
---


###  登录
> /user/login


####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
loginName |登录名|String|Y
password|密码|String|Y
####输出参数
名称	|说明		|数据类型			
---|---|---|
[UserDetail对象](#userdetail对象)|discovery对象 |对象
accessToken |令牌|string|Y


**返回示例：**
```
{
"code":1
"msg":"ok"
"data":{ UserDetail对象,accessToken}

```

###  第三方登录
> /user/thirdLogin


####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
registerSource|注册来源 1微信，2微博，3qq|int|Y
thirdNo|第三方标示|String|Y
nickName|昵称|String|N
tweet|简介|String|N
sex|性别|int|N
birthday|生日|long|N 
img|用户头像|String|N
####输出参数
名称	|说明		|数据类型			
---|---|---|
[UserDetail对象](#userdetail对象)|discovery对象 |对象
accessToken |令牌|string|Y


**返回示例：**
```
{
"code":1
"msg":"ok"
"data":{ UserDetail对象,accessToken}

```
###  注册
> /user/register


####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
loginName |登录名|String|Y
password|密码|String|Y
nickName|昵称|String|N
tweet|简介|String|N
sex|性别|int|N
img|用户头像|String|N
birthday|生日|long|N 
####输出参数
名称	|说明		|数据类型			
---|---|---|
[UserDetail对象](#userdetail对象)|discovery对象 |对象
accessToken |令牌|string|Y

**返回示例：**
```
{
"code":1
"msg":"ok"
"data":{ UserDetail对象，accessToken}

```
###  查看其他用户信息
> /user/info

如果accessToken和uid对应的用户一致，那么显示用户详情
如果不一致，或者没有accessToken,那么只显示用户基础信息
####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
uid|用户id|long|Y 
accessToken |令牌|string|N
####输出参数
名称	|说明		|数据类型			
---|---|---|
[User对象](#user对象)|user对象 |对象
[UserDetail对象](#userdetail对象)|user详细对象 |对象

**返回示例：**
```
{
"code":1
"msg":"ok"
"data":{ UserDetail对象}

```
###  检查名称
> /user/checkName

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
type|1 表示检测nickName是否重复 0 表示loginName是否重复 |int|Y 
name|需要检测的内容  |String|Y 

####输出参数
名称	|说明		|数据类型			
---|---|---|
code|1表示不存在 ，102表示存在 |int

**返回示例：**
```
{ 
"code":102,
"msg":用户名不存在", 
"data":{} 

```
###  修改用户信息
>  /user/modifyUser

`此接口不能修改密码`
####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
nickName|昵称 返回“纯数字”格式,表示用户未设置，只能修改一次|String|N
tweet|简介|String|N
sex|性别，如果返回小于0，则表示未修改过 ，只能修改一次|String|N
img|图片|String|N
birthday|生日|long|N 

####输出参数
名称	|说明		|数据类型			
---|---|---|
[UserDetail对象](#userdetail对象)|discovery对象 |对象

**返回示例：**
```
{
"code":1
"msg":"ok"
"data":{ UserDetail对象}

```

 
 

###  修改密码
>  /user/modifyPw

####  输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
oldPassword|老密码|String|Y
password|新密码|String|Y

####  输出参数

暂无

**返回示例：**
```
{
"code":1
"msg":"ok"
"data":{}
}
```


###  找回密码
>  /user/retrievePw

找回密码步骤
1、先调用公共模块的发送验证码到手机
2、再调用这个接口重置密码

####  输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
phone |手机号码|long |Y
captcha|验证码|long |Y
type| 0 表示登陆，1.表示找密码 ,5分钟有效 发一样的 |String|Y
password|新密码|String|Y
 


####  输出参数

暂无

**返回示例：**
```
{
"code":1
"msg":"ok"
"data":{}
}
```
###  推送socketId
>  /user/pushSocketId

每种客户端只能存一个socketId，只保存最近一次提交的socketId
####  输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
socketId|验证码|String |Y
source| 来源id 1表示android 2表示ios |int|Y

 


####  输出参数

暂无

**返回示例：**
```
{
"code":1
"msg":"ok"
"data":{}
}
```

------

###  获取消息
> /user/messages


####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
page|页数，默认为1|int|N
size|每页条数，默认为10|int|N
####输出参数
名称	|说明		|数据类型			
---|---|---|
id|消息id|int
type	|0.表示系统消息,  1 帖子审核通过或者失败， 2.表示收藏帖子,  3.表示评论了你的帖子. 4表示关注了你.|int
prompt|第一行显示|String
content	|第二行显示	文本消息内容|string
sendUser|消息的发送者user对象|int
createAt|		消息创建时间|long
discoveryId|帖子id |int
commentId|评论id |int
page|页数 |long
size|每页条数|long 
totalPage|总条数 |long
totalSize|总条数|long 



**返回示例：**
```
{
"code":1
"msg":"ok"
"data":[{
commentId: 0,
content: "生活的空间上看到飞机大手大脚分",
createAt: 1451110554404,
discoveryId: 10,
id: 9,
prompt: "你2015-12-26 06:13:18发表的帖子审核失败",
type: 1,
sendUser: {
img: null,
nickName: "1451109373861",
id: 12
}
}
]
 "extra":{
     "page":1,
     "totalPage":2,
     "size":1,
     "totalSize":1 
}
}
```
---

### 批量获取聊天用户信息
>  /user/listByClientId

`此接口用于聊天功能`
####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
clientIds |用户的编号数组例如["xz1","xz2"]|string|Y

####输出参数
名称	|说明		|数据类型			
---|---|---|
[UserDetail对象](#userdetail对象)|discovery对象 |对象

**返回示例：**
```
{
"code":1
"msg":"ok"
"data":[{ UserDetail对象}]

```
------

###  上传图片
>  /common/uploadImage

`此接口用于聊天功能`
####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
picture |file 只要数据类型为file|图片|Y 

####输出参数

图片数组


**返回示例：**
```
{
"code":1
"msg":"ok"
"data":["http://image.img"] 

```


###  发送手机验证码
>  /common/sendCaptcha

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
phone |手机号码|long |Y
type |0 表示登陆，1.表示找密码 2.表示设置支付密码 5分钟有效 发一样的 |int|Y

####输出参数

通用


**返回示例：**
```
{
"code":1
"msg":"ok"
"data":{}
}

```

###  验证手机验证码
>  /common/verifyCaptcha

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
phone |手机号码|long |Y
type |0 表示登陆，1.表示找密码 5分钟有效 发一样的 |int|Y
captcha| 验证码|long|Y 

####输出参数

通用输出


**返回示例：**
```
{
"code":1
"msg":"ok"
"data":{}
}
```

-------

###  关注或取消
>  /relation/action

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
type |1表示关注 2表示关注我的 |int|Y
userId| 用户id |long|Y

####输出参数
通用参数

**返回示例：**
```
{
"code":1
"msg":"ok"
"data":{}

```


###  获取粉丝或者关注集合
>  /relation/list 

1.查看其它用户的粉丝或者关注列表，暂时没有提供是否是我粉丝isfans，全部设置成的flase 
2.如果查看其它用户粉丝或者关注，如果是本人那条记录，则忽略isfans,isfllow 
####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
type |1表示关注 2表示关注我的 |int|Y
userId| 用户id |long|Y
page|页数 |long|N
size|每页条数|long|N

####输出参数
名称	|说明		|数据类型			
---|---|---|
[User对象](#user对象)|User对象 |对象
page|页数 |long
size|每页条数|long 
totalPage|总条数 |long
totalSize|总条数|long
isfans|是否是我的粉丝|boolean
isfllow|是否是我关注的对象|boolean 



**返回示例：**
```
{
"code":1
"msg":"ok"
"data":[{ User对象,isfans:true,isfllow:false}]
 "extra":{
     "page":1,
     "totalPage":2,
     "size":1,
     "totalSize":1 
}
}
```
------

###  评论
>  /comment/reply

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken |令牌|string|Y
disoveryId |帖子id |int|Y
replyUserId| 回复用户id |int|N
tweet | 内容 |string | Y
####输出参数
通用参数

**返回示例：**
```
{
"code":1
"msg":"ok"
"data":{}

```


###  评论列表
>  /comment/list

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
discoveryId| 帖子id |long|Y
page|页数 |long|N
size|每页条数|long|N

####输出参数
名称	|说明		|数据类型			
---|---|---|
[User对象](#user对象)|User对象 |对象
[replyUser对象](#user对象)|User对象 有回复对象时存在 |对象
tweet|回复内容 |string
createAt|创建时间|long 
page|页数 |long
size|每页条数|long 
totalPage|总条数 |long
totalSize|总条数|long
isfans|是否是我的粉丝|boolean
isfllow|是否是我关注的对象|boolean 



**返回示例：**
```
{
"code":1
"msg":"ok"
"data":[{ user:"User对象",replyUser:"replyUser对象",tweet:"",createAt:12343}]
 "extra":{
     "page":1,
     "totalPage":2,
     "size":1,
     "totalSize":1 
}
}
```


###  我的跟贴
>  /comment/discoveryByUser

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken| 令牌 |String|Y
page|页数 |long|N
size|每页条数|long|N

####输出参数
名称	|说明		|数据类型			
---|---|---|
[Discovery](#discovery对象)|discovery对象 |对象
page|页数 |long
size|每页条数|long 
totalPage|总条数 |long
totalSize|总条数|long 



**返回示例：**
```
{
"code":1
"msg":"ok"
"data":[{ discovery 对象}]
 "extra":{
     "page":1,
     "totalPage":2,
     "size":1,
     "totalSize":1 
}
}
```

### 设置支付密码
> /pay/setPayPassword

先调用 /common/sendCaptcha 接口获取captcha验证码，type类型为2表示设置支付密码
然后在调用此接口设置密码

输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken	|令牌	|String|	Y
payPassword|	密码|	String|	Y
phone|	手机号码|	String|	Y
captcha	|验证码|	String|	Y

####输出参数

暂无

**返回示例：**

```
{
"code":0
"msg":"验证码不正确"
}
```




###  充值
> /pay/deposit

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken| 令牌 |String|Y
money|交易产生金额|long|Y
channelCode|支付通道代码 alipay wechat|String|Y


####输出参数
名称	|说明		|数据类型		
---|---|---|
[paymentRecord](#paymentrecord对象)|paymentRecord对象|object



**返回示例：**
```
{
"code":1,
"msg":"ok",
"data":{
  paymentRecord对象
}
}
``` 



###  提现
> /pay/withdraw

提现需要人工进行审核，后台管理人员进行提交

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken| 令牌 |String|Y
money|交易产生金额|long|Y
channelCode|提现渠道 alipay|String|Y
paymentAccount|提现账号暂时只支持支付宝
payPassword|支付密码


####输出参数
名称	|说明		|数据类型		
---|---|---|
[paymentRecord](#paymentrecord对象)|paymentrecord对象|object

**返回示例：**
```
{
"code":1，
"msg":"ok"
    paymentRecord对象
}
``` 



###  查看支付订单
>  /pay/payOrders

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken| 令牌 |String|Y
page|页数 |long|N
size|每页条数|long|N

####输出参数
名称	|说明		|数据类型			
---|---|---|
[paymentRecord](#paymentrecord对象)|paymentrecord对象|object
page|页数 |long
size|每页条数|long 
totalPage|总条数 |long
totalSize|总条数|long 



**返回示例：**
```
{
"code":1
"msg":"ok"
"data":[{ 
    paymentRecord对象,   
}]
 "extra":{
     "page":1,
     "totalPage":2,
     "size":1,
     "totalSize":1 
}
}
```

###  查询单条支付订单
>  /pay/payOrder

####输入参数：
名称	|说明		|数据类型	|是否必须		
---|---|---|
accessToken| 令牌 |String|Y
serialNo|支付流水号|String| Y

####输出参数
名称	|说明		|数据类型			
---|---|---|
[paymentRecord](#paymentrecord对象)|paymentrecord对象|object




**返回示例：**
```
{
"code":1
"msg":"ok"
"data":{ 
    paymentRecord对象,   
}

}
```
