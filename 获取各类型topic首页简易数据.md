
请求链接：/topic/getHomeTopicByTopic

请求头：get / post

参数名 | 类型 | 备注 |
---|---|---
userId | INTEGER | 当前用户id |
topicType | INTEGER | 主题类型id |
page | INTEGER | 页码 |

ps:发布状态码,1-帮一帮，2-心得，3-话题，4-招聘，5-交易

响应参数：

```
{
    "msg": "操作成功",
    "code": 1,
    "data": [
        {
            "topicdId": 1,
            "likeVerdict": true,
            "img": "1",
            "repliesNum": 5,
            "createTime": "2018-06-07",
            "isLikeNum": 9,
            "userAvatarUrl": "http:///",
            "title": "找卡",
            "userName": "库",
            "userId": 18,
            "content": "帮我找哈校卡",
            "pageView": 6
        }
    ]
}
```

```
ps:

likeVerdict:        当前操作用户是否点赞

isLikeNum：         topic点赞量

pageView:           浏览量

```


无数据：
```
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