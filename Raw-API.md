## 基础协议


```javascript
{
    
  #以下五个为必填项
  "id"   : "string",      // iOS终端微信id
  "type"  : "string",      // 标识原始消息来源 如 web 或 ios
  "to_type"     : "string",      // 接收方 如 web 或 ios
  "s_type"   : "string",      // 发送方 如 web 或 ios
  "action" : "string",      // 业务类型
   
  #以下为可选项 具体以业务场景为准
  "u_id"    : "string",      // 接收人 wxid_zj2cahpwzgie12
  "content":"",	//
  "[other params]"   : "string[]",    // 其它
}
```



# 消息

## 发消息示例

### 发送单聊文本消息
```javascript
{
	"action": "chat",
	"id": "1",
	"type": "web",
	"u_id": "wxid_kh2v4tyzu94k12",//接收人
	"to_type": "ios",
	"content": "消息测试",//内容
	"cnt_type": 0//消息格式
}
```

### 发送单聊图片消息
```javascript
{
	"action": "chat",
	"id": "1",
	"type": "web",
	"u_id": "wxid_kh2v4tyzu94k12",
	"to_type": "ios",
	"content": "http://weixinheiniao.oss-cn-beijing.aliyuncs.com/images/E8ifP6ak853cGMBx36ry.png",
	"cnt_type": 1
}
```

### 发送群聊文本消息

```javascript
{
	"action": "chat",
	"id": "1",
	"type": "web",
	"u_id": "5881028971@chatroom",
	"to_type": "ios",
	"content": "群聊文本消息测试",
	"cnt_type": 0
}
```

### 发送群聊艾特某人消息
```javascript
{
	"action": "chat",
	"id": "1",
	"type": "web",
	"to_id": "wxid_nggbotqvqd0a12$5881028971@chatroom",//发送的群
	"to_type": "ios",
	"content": "{\"atwxid\":\"wxid_nggbotqvqd0a12$tiancdj\",\"content\":\"@天长地久-18201071270 3333\"}",//此时 content 是 json 字符串
	"cnt_type": 3100//艾特人消息类型
}
```

### 发送群公告
```javascript
{
	"id": "123",
	"content": "@所有人 测试测试",
	"u_id": "5881028971@chatroom",
	"type": "ios",
	"action": "announcement"
}
```

### 修改群名称消息

```javascript
{
    "action": "chat",
    "to_type": "web",
    "s_type": "ios",
    "id": "wxid_tdax1huk5hgs12",
    "content": "你修改群名为“直播三群1”",
    "m_type": "10000",
    "cnt_type": 10000,
    "u_id": "8744001955@chatroom",
    "mem_id": "wxid_tdax1huk5hgs12$",
    "type": "ios",
    "name": "系统消息"
}
```



## ios 端收到im消息后上报格式

### 接收单聊文本消息
```javascript
{
	"action": "chat",
	"to_type": "web",
	"s_type": "ios",
	"id": "wxid_atjcz7dvaxn422",
	"content": "你好",
	"mem_id": "",
	"u_id": "tiancdj",
	"type": "ios",
	"name": "天长地久"
}
```
### 接收单聊语音消息
```javascript
{
	"action": "chat",
	"to_type": "web",
	"s_type": "ios",
	"id": "wxid_atjcz7dvaxn422",
	"cnt_type": 2,
	"content": "http:\/\/useoss.51talk.com\/other\/b503aa2f8abcc030a6e2367463a6a86e.mp3",
	"mem_id": "",
	"u_id": "tiancdj",
	"type": "ios",
	"m_aud_time": "4520",
	"name": "天长地久"
}
```

### 接收群聊图片消息
```javascript
{
	"id": "wxid_atjcz7dvaxn422",
	"list": [{
		"c_type": "1",
		"img": "http:\/\/wx.qlogo.cn\/mmcrhead\/VNMic85jx3X7373ft8Zgy9T0lXvUZEvia1pUMd8FvFWmUAHjC56RFs2Z2RbeUP30nM6fVKA7IJMCTzYCHu1bLnfcHwvxNM7OTb\/0",
		"set_to_top": false,
		"id": "wxid_atjcz7dvaxn422$4749786460@chatroom",
		"c_remark": "",
		"nick": "天长地久、童心、黑鸟小萌萌",
		"m_uiLastUpdate": 1544103227,
		"allow_owner_approve_value": false,
		"type": "ios",
		"mute_session": false
	}],
	"type": "ios",
	"mod_type": 1,
	"action": "add_users_res"
}
```

### 接收群聊艾特人消息
```javascript
{
	"action": "chat",
	"to_type": "web",
	"s_type": "ios",
	"id": "wxid_atjcz7dvaxn422",
	"cnt_type": 3100,
	"content": "{\"atwxid\":\"wxid_atjcz7dvaxn422$wxid_a3tkojttmoxh22\",\"content\":\"@黑鸟小萌萌 吼吼\"}",
	"mem_id": "wxid_atjcz7dvaxn422$tiancdj",
	"u_id": "4749786460@chatroom",
	"type": "ios",
	"name": "天长地久"
}
```

### 拉人入群调用示例
```javascript
{
	"action": "add_group_mem",
	"u_id": "4988871509@chatroom",
	"wxids": "wxid_atjcz7dvaxn422$shoujimaike4201"
}
```
### 踢人
```javascript
{
	"action": "del_group_mem",
	"u_id": "4988871509@chatroom",
	"wxids": "wxid_atjcz7dvaxn422$shoujimaike4201"
}
```
### 进群消息通知示例
```javascript
{
	"action": "chat",
	"to_type": "web",
	"s_type": "ios",
	"id": "wxid_atjcz7dvaxn422",
	"content": "\"天长地久\"邀请\"童心\"加入了群聊",
	"m_type": "10000",
	"mem_id": "wxid_atjcz7dvaxn422$",
	"u_id": "4988871509@chatroom",
	"type": "ios",
	"name": "系统消息"
}
```



# 联系人

## 获取联系人
### 获取联系人列表（不包含头像信息）
```javascript
{
	"id": "1",
	"type": "web",
	"action": "gain_user_list"
}
```
### 获取头像信息
```javascript
{
	"id": "1",
	"type": "web",
	"action": "avatar_list"
}
```

## 返回联系人列表格式

```javascript
{
	"id": "wxid_atjcz7dvaxn422",
	"list": [{
		"c_type": "1",
		"set_to_top": false,
		"id": "wxid_atjcz7dvaxn422$4749786460@chatroom",
		"c_remark": "",
		"nick": "天长地久、童心、黑鸟小萌萌",
		"m_uiLastUpdate": 1544103278,
		"allow_owner_approve_value": false,
		"type": "ios",
		"mute_session": false
	}, {
		"c_type": "0",
		"set_to_top": false,
		"id": "wxid_atjcz7dvaxn422$tiancdj",
		"c_remark": "",
		"nick": "天长地久",
		"m_uiLastUpdate": 1544102744,
		"type": "ios",
		"mute_session": false,
		"name": "天长地久"
	},{
		"c_type": "0",
		"set_to_top": false,
		"id": "wxid_atjcz7dvaxn422$qq512436430",
		"c_remark": "",
		"nick": "李佳芮",
		"m_uiLastUpdate": 0,
		"type": "ios",
		"mute_session": false,
		"name": "李佳芮"
	}, {
		"c_type": "0",
		"set_to_top": false,
		"id": "wxid_atjcz7dvaxn422$Xin254952",
		"c_remark": "",
		"nick": "Xin",
		"m_uiLastUpdate": 0,
		"type": "ios",
		"mute_session": false,
		"name": "Xin"
	}],
	"type": "ios",
	"action": "user_list"
}

```