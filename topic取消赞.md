
请求链接：/topic/topicLikeDecrement

请求头：get / post

参数名 | 类型 | 备注 |
---|---|---
userId | INTEGER | 当前用户id |
topicId | INTEGER | 主题id |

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