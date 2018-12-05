### 消息

```
  "content"   : "string",     // 消息内容
  // 群消息   :   "5410625297@chatroom"
  // 私聊消息 :   "qq512436430"
  "fromUser" : "string",      // 发送人

  "msgId"     : "string",     // 消息ID
  "msgType"   : "number",     // 消息类型()
  "timestamp" : "number",     // 发送时间
  "toUser"    : "string",     // 接收人 "wxid_zj2cahpwzgie12"
```

### 消息类别

```
{
  "Text"              = 1,
  "Image"             = 3,
  "Voice"             = 34,
  "VerifyMsg"         = 37,
  "PossibleFriendMsg" = 40,
  "ShareCard"         = 42,
  "Video"             = 43,
  "Emoticon"          = 47,
  "Location"          = 48,
  "App"               = 49,
  "VoipMsg"           = 50,
  "StatusNotify"      = 51,
  "VoipNotify"        = 52,
  "VoipInvite"        = 53,
  "MicroVideo"        = 62,
  "SysNotice"         = 9999,
  "Sys"               = 10000,
  "Recalled"          = 10002,
}
```

### 联系人

```
{
  "contactId" : "string",   // 微信Id，wxid_zj2cahpwzgie12
  "nickname"  : "string",   // 昵称
  "avatar"    : "string",   // 头像
  "gender"    : 0,          // 性别
  "country"   : "string",   // 国家
  "state"     : "string",   // 省份
  "city"      : "string",   // 城市
  "signature" : "string",   // 签名
  "remark"    : "string",   // 标签 "女儿",
  "type"      : "string",   // 类型(0.个人,1.公众号)
}
```


### 群

```
{
  // 群ID
  "chatroom_id"      : "number",                     // 5410625297@chatroom
  // 群主微信ID
  "chatroom_owner"   : "string",                     // "qq512436430",
  // 群成员微信ID
  "member"           : "string[]",                   // ["qq512436430", "wxid_qq512436430"]
  // 群人数
  "member_count"     : "number",                     // 4,
  // 群名称
  "nick_name"        : "string",                     // room-topic:"facenet",
  // 群头像
  "avatar"           : "string",
  // 群公告
  "signature"        : "string",
  // 群二维码
  "qrcode"           : "string",
}
```

### 群成员

```
// 群成员数据结构
RoomMemberInfo: {
  "avatar"           : "string",   // 头像,
  "chatroomNickName" : "string",   // 群里设置的备注,roomAlias
  "invitedBy"        : "string",   // 邀请人微信ID,"wxid_7708837087612",
  "nickName"         : "string",   // 微信昵称,"李佳芮",
  "contactId"        : "string",   // 微信ID,"qq512436430"
}

// 群成员列表
{
  chatroomId : number,            // 群Id,
  count      : number,            // 群成员人数,
  member      : RoomMemberInfo[]  // 群成员具体信息,
}
```
