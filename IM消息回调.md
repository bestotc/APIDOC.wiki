所有的申诉都是通过IM 消息实现的， 所以如果您需要IM消息通知的话，需要实现IM回调接口。

## 注册IM 回调地址

![](https://github.com/bestotc/APIDOC/blob/master/Channel.png)

在IM地址一栏中填写 IM 的通知接口 例如 http://www.xxx.com/im/nofity



## 接收新消息推送通知

协议 POST  Content-Type:application/json; charset=UTF-8

### 推送内容示例：
```
{
    "orderNo": "201810291009150NOLpBHPBkwQqhfX16",
    "messageType": "0",
    "fromType": 2,
    "type": 2,
    "content": "已确认放行",
    "attach": "http://www.sample.com/image/2019",
    "timestamp": 1541067368
}
```
注意：此处的 timestamp 是 unix time，转换后单位是秒；

#### 订单类型 type
|类型|type|
|---|----|
|卖单|2|
|买单|3|

#### 消息发送者类型 fromType
|类型|fromType|
|---|----|
|客服|0|
|用户|1|
|承兑商|2|
|OTC客服|3|

#### 消息类型 messageType
|类型| messageType |
|---|----|
|普通消息|0|
|发起申诉消息|1|
|结束申诉消息|2|


## 消息流程图

![](https://github.com/bestotc/APIDOC/blob/master/IM.svg)