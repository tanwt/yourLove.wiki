
请求链接：/topic/addTopic

请求头：application/json

```
请求示例（json请求）
{
	"userId":"47",
	"content":"我叫杨雨涵",
	"imgs":"1.jpg,2.jpg",
	"title":"我叫杨雨涵",
	"status":"3"
}
```


参数名 | 类型 | 备注 |
---|---|---
userId | INTEGER | 发布用户id |
content | VARCHAR | 发布内容 |
imgs | VARCHAR | 发布图片（不是必要数据） |
title | VARCHAR | 发布标题 |
content | INTEGER | 发布状态 |

响应参数：

```
{
    "msg": "操作成功",
    "code": 1,
    "data": null
}
```



一般错误返回：


```
{
    "msg": "请求参数错误",
    "code": 0,
    "data": "null"
}
```

```
{
    "msg": "未知错误",
    "code": -4,
    "data": "null"
}
```

```
{
    "msg": "数据库错误",
    "code": -1,
    "data": "null"
}
```