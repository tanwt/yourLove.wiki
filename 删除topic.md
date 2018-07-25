
请求链接：/topic/deleteTopic

请求头：get



参数名 | 类型 | 备注 |
---|---|---
topicId | INTEGER | 发布的id |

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