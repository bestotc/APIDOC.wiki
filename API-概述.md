通过API实现OTC的对接，通过API可以实现  

1. 买卖 
2. 申诉（通过IM对接）

订单接口列表和申诉接口列表，要进行签名调用。

API 概览

## 订单接口列表
| 接口名称 | 请求方法   |  类型  |描述|需要验签
| ---|---| ---- | ---- | ---  |
| 获取账户信息 | /v1/api/openotc/account |POST  Content-Type:application-json|获取账户信息|Y|
| 获取币种参考价 | /v1/api/openotc/price |POST Content-Type:application-json|获取币种参考价|Y|
| 买币下单 | /v2/api/openotc/order/buy |POST Content-Type:application-json|买币下单|Y|
| 卖币下单 | /v1/api/openotc/order/sell |POST Content-Type:application-json|卖币下单|Y|
| 确认付款 | /v1/api/openotc/order/buy/confirmPay |POST Content-Type:application-json|确认付款|Y|
| 撤销订单 | /v1/api/openotc/order/cancel |POST Content-Type:application-json|撤销订单|Y|
| 订单列表 | /v1/api/openotc/order/list |POST Content-Type:application-json|订单列表|Y|
| 批量查询订单列表 | /v1/api/openotc/order/list/batch |POST Content-Type:application-json|批量查询订单列表|Y|
| 订单详情 | /v1/api/openotc/order/detail |POST Content-Type:application-json|订单详情|Y|

## 订单状态变化异步通知

参考相关文档

## 申诉接口列表
| 接口名称 | 请求方法   |  类型  |描述|需要验签
| ---|---| ---- | ---- | ---  |
| 发起申诉 | /v1/api/openotc/order/appeal/submit |POST Content-Type:application-json| |Y|
| 发送消息 | /v1/api/openotc/order/appeal/message/send |POST Content-Type:application-json| |Y|
| 取申诉详情 | /v1/api/openotc/order/appeal/detail |POST Content-Type:application-json| |Y|
| 取申诉消息列表 | /v1/api/openotc/order/appeal/message/list |POST Content-Type:application-json| |Y|
| 处理申诉(关闭订单，继续交易) | /v1/api/openotc/order/appealDeal |POST Content-Type:application-json|与当前接口一样|Y|

## 申诉消息的异步通知

参考相关文档
