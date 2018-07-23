
请求链接：/comment/getCommentByTopicId

请求头：get / post

参数名 | 类型 | 备注 |
---|---|---
userId | INTEGER | 当前用户id |
topicId | INTEGER | 主题类型id |
page | INTEGER | 页码 |


响应参数：

```
{
    "msg": "操作成功",
    "code": 1,
    "data": [
        {
            "likeVerdict": true,
            "toUId": 0,
            "isLikeNum": 1,
            "userAvatarUrl": "pavzx7mvy.bkt.clouddn.com/hhstu.jpg",
            "commentId": 14,
            "toUName": "null",
            "toContent": "null",
            "userName": "浩",
            "userId": 19,
            "content": "牛逼"
        },
        {
            "likeVerdict": false,
            "toUId": 19,
            "isLikeNum": 0,
            "userAvatarUrl": "http:///",
            "commentId": 15,
            "toUName": "浩",
            "toContent": "牛逼",
            "userName": "库",
            "userId": 18,
            "content": "你更牛逼"
        }
    ]
}
```

```
无数据：
{
    "msg": "操作成功",
    "code": 1,
    "data": []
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