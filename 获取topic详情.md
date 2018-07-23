
请求链接：/topic/getTopicDetails

请求头：get / post

参数名 | 类型 | 备注 |
---|---|---
userId | INTEGER | 当前用户id |
topicId | INTEGER | 主题类型id |

响应参数：

```
{
    "msg": "操作成功",
    "code": 1,
    "data": {
        "likeVerdict": true,
        "topicId": 2,
        "img": "4.jpg",
        "comments": [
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
        ],
        "userAvatarUrl": "http:///",
        "topicUserId": 18,
        "title": "世界杯",
        "userName": "库",
        "userId": 18,
        "content": "法国VS乌拉圭一役，缺少卡瓦尼的乌拉圭，没能给法国制造太大威胁，法国则凭借瓦拉内、格里兹曼的进球2-0击败乌拉圭。法国队在比赛1个小时之后就2球领先，乌拉圭想抓住每一分每一秒，法国则盼着保持优势，这样的背景下，两队很容易引发冲突。第67分钟，双方出现一次大规模冲突，多达16人围在主裁判身边!\r\n\r\n　　第67分钟，2-0领先的法国队，在乌拉圭半场传球。禁区前沿，姆巴佩回传博格巴之后，准备冲入禁区内。不过，姆巴佩“撞”在乌拉圭球员克里斯蒂安-罗德里格斯身上，随即倒地不起，捂着脸表情非常痛苦。"
    }
}
```
```
ps : 注意详情里面的评论
     回复型评论：
     "toUId": 19
     "toUName": "浩"
     "toContent": "牛逼"
     是被评论人信息（参考网易云音乐评论回复）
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