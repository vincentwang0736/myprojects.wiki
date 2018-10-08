# 公共参数定义
## 说明
所有时间戳参数均为毫秒(int)

## 传入参数
<table border="0">
<tr><th>参数名</th><th>类型</th><th>说明</th></tr>
<tr><td>timestamp</td><td>int</td><td>毫秒</td></tr>
<tr><td>type</td><td>int</td><td>1：限价单；<br>2：市价单</td></tr>
<tr><td>side</td><td>int</td><td>0：全部；<br>1：卖单；<br>2：买单</td></tr>
</table>
## 返回参数
<table border="0">
<tr><th>参数名</th><th>类型</th><th>说明</th></tr>
<tr><td>addtime</td><td>int</td><td>毫秒</td></tr>
<tr><td>type</td><td>int</td><td>1：限价单；<br>2：市价单</td></tr>
<tr><td>side</td><td>int</td><td><br>1：卖单；<br>2：买单</td></tr>
</table>


# 全局错误码
<table border="0">
<tr><th>错误码</th><th>错误解释</th></tr>
<tr><td>99999</td><td>接口认证失败（签名错误）</td></tr>
<tr><td>99998</td><td>授权过期 （签名过期）</td></tr>
<tr><td>99997</td><td>缺失参数</td></tr>
<tr><td>99996</td><td>accesskey错误</td></tr>
<tr><td>99995</td><td>请求参数有误</td></tr>
<tr><td>99994</td><td>暂不支持该类型</td></tr>
<tr><td>99993</td><td>请求超时</td></tr>
</table>


# 开放api接口签名验证

MD5参数签名的方式<br>
1.给api分配对应的accesskey、secretkey

2.Sign签名，调用API 时需要对请求参数进行签名验证，签名方式如下：

    a. 按照请求参数名称将所有请求参数按照字母先后顺序排序得到：key=value&key=value&...key=value  字符串如：将arong=1,mrong=2,crong=3 排序为：arong=1, crong=3,mrong=2  然后将参数名和参数值进行拼接得到参数字符串：arong=1&crong=3&mrong=2。FILES参数不参与拼接<br>
    b. 将secretkey加在参数字符串后面用&secretkey=参数值拼接进行MD5加密 ,加密后的字符串需大写。即得到签名signature,将signature用&signature=签名拼到a所得参数字符串

api调用：https://api.minebit.com/openapi/v1/trade/order<br>
请求方式：post<br>
请求参数：<br>
accesskey=app_key<br>
signature=BCC7C71CF93F9CDBDB88671B701D8A35<br>
timestamp=1534591800543<br>
参数1=value1<br>
参数2=value2<br>
…….

注：secretkey 仅作加密使用, 为了保证数据安全请不要在请求参数中使用。<br>
如上，我们通过timestamp时间戳用来验证请求是否过期。这样就算被人拿走完整的请求链接也是无效的。


# 接口说明

## 查询已成交订单

### 简要描述：
* 查询已成交订单接口
### 请求URL：
* https://api.minebit.com/openapi/v1/trade/finished_orders
### 请求方式：
* POST
### 参数：
<table border="0">
<tr><th>参数名</th><th>必选</th><th>类型</th><th>说明</th></tr>
<tr><td>accesskey</td><td>是</td><td>string</td><td>访问秘钥</td></tr>
<tr><td>timestamp</td><td>是</td><td>int</td><td>时间戳</td></tr>
<tr><td>signature</td><td>是</td><td>string</td><td>签名</td></tr>
<tr><td>symbol</td><td>是</td><td>string</td><td>交易对</td></tr>
<tr><td>offset</td><td>是</td><td>int</td><td>偏移量，默认0</td></tr>
<tr><td>limit</td><td>是</td><td>int</td><td>显示量</td></tr>
<tr><td>type</td><td>否</td><td>int</td><td>1：限价单；<br>2：市价单</td></tr>
<tr><td>side</td><td>否</td><td>int</td><td>0：买卖单；<br>1：卖单；<br>2：买单</td></tr>
</table>

### 返回示例

      {
        "status": "fail",
        "err_no": 41,
        "data": [],
        "msg": "data is null"
    }

或

    {
        "status": "success",
        "err_no": 0,
        "data": [
            {
                "side": 2,
                "addtime": 1534677163694,
                "type": 1,
                "price": "0.5",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.068122",
                "order_id": 116875
            },
            {
                "side": 2,
                "addtime": 1534676344411,
                "type": 1,
                "price": "0.5",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.062618",
                "order_id": 116874
            },
            {
                "side": 2,
                "addtime": 1534666942225,
                "type": 1,
                "price": "0.5",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.057496",
                "order_id": 116873
            },
            {
                "side": 2,
                "addtime": 1534666846724,
                "type": 1,
                "price": "0.5",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.055374",
                "order_id": 116872
            },
            {
                "side": 2,
                "addtime": 1534643520609,
                "type": 1,
                "price": "0.5",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.5",
                "order_id": 116787
            },
            {
                "side": 2,
                "addtime": 1534642814300,
                "type": 1,
                "price": "0.5",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.5",
                "order_id": 116786
            },
            {
                "side": 2,
                "addtime": 1534590591453,
                "type": 1,
                "price": "0.1",
                "avg_price": 0.093,
                "amount": "1.2",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.12",
                "order_id": 116783
            },
            {
                "side": 2,
                "addtime": 1534583440125,
                "type": 1,
                "price": "0.5",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.5",
                "order_id": 2110
            },
            {
                "side": 2,
                "addtime": 1534583440125,
                "type": 1,
                "price": "0.5",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.5",
                "order_id": 2106
            },
            {
                "side": 2,
                "addtime": 1534579178490,
                "type": 1,
                "price": "0.5",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.006",
                "order_id": 2086
            },
            {
                "side": 2,
                "addtime": 1534570141217,
                "type": 1,
                "price": "0.5",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.009",
                "order_id": 2070
            },
            {
                "side": 2,
                "addtime": 1534570041480,
                "type": 1,
                "price": "0.5",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.009",
                "order_id": 2069
            },
            {
                "side": 2,
                "addtime": 1534493845666,
                "type": 1,
                "price": "0.07",
                "avg_price": 0.093,
                "amount": "0.007",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.00007",
                "order_id": 2016
            },
            {
                "side": 2,
                "addtime": 1533456400905,
                "type": 1,
                "price": "5",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.1",
                "order_id": 1969
            },
            {
                "side": 2,
                "addtime": 1533456366088,
                "type": 1,
                "price": "5",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.1",
                "order_id": 1968
            },
            {
                "side": 2,
                "addtime": 1533456313094,
                "type": 1,
                "price": "0.1",
                "avg_price": 0.093,
                "amount": "100",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "10",
                "order_id": 1967
            },
            {
                "side": 2,
                "addtime": 1533452297555,
                "type": 1,
                "price": "1",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.09901792",
                "order_id": 1961
            },
            {
                "side": 2,
                "addtime": 1533450502800,
                "type": 1,
                "price": "1",
                "avg_price": 0.093,
                "amount": "1",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.09146833",
                "order_id": 1960
            },
            {
                "side": 2,
                "addtime": 1533369022870,
                "type": 1,
                "price": "0.1",
                "avg_price": 0.093,
                "amount": "0.12",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.00846876",
                "order_id": 1956
            },
            {
                "side": 2,
                "addtime": 1533357499640,
                "type": 1,
                "price": "0.1",
                "avg_price": 0.093,
                "amount": "0.12",
                "symbol": "eth_btc",
                "finishtime": 1534924649050,
                "status": 1,
                "deal_amount": "0.0075432",
                "order_id": 1952
            }
        ],
        "msg": "get finished orders success."
    }

### 返回参数说明
<table border="0">
<tr><th>参数名</th><th>类型</th><th>说明</th></tr>
<tr><td>status</td><td>string</td><td>状态，success：成功；fail：失败</td></tr>
<tr><td>err_no</td><td>int</td><td>错误码，0：success.；<br>
1：lack of arguments.；<br>
41：data is null.;<br>
201:invalid argument.</td></tr>
<tr><td>data</td><td>array</td><td>返回数据，side: 1卖单，2买单；<br>
addtime：订单创建时间；<br>
type：1限价单，2：市价单；<br>
price：价格；<br>
avg_price:平均成交价格；<br>
deal_amount：成交量；<br>
order_id：订单id；<br>
amount：挂单数量；<br>
symbol：交易对；<br>
finishtime：订单成交时间；<br>
status：1：已成交，2：部分成交</td></tr>
<tr><td>msg</td><td>string</td><td><br>提示信息</td></tr>
</table>

### 备注
* 更多返回错误代码请看首页的错误代码描述

***

## 查询资产信息

### 简要描述：
* 查询资产信息接口
### 请求URL：
* https://api.minebit.com/openapi/v1/userasset/balances
### 请求方式：
* POST
### 参数：
<table border="0">
<tr><th>参数名</th><th>必选</th><th>类型</th><th>说明</th></tr>
<tr><td>accesskey</td><td>是</td><td>string</td><td>访问秘钥</td></tr>
<tr><td>timestamp</td><td>是</td><td>int</td><td>时间戳</td></tr>
<tr><td>signature</td><td>是</td><td>string</td><td>签名</td></tr>
<tr><td>coin</td><td>否</td><td>string</td><td>币种名</td></tr>
</table>

### 返回示例

            {
        "status": "success",
        "err_no": 0,
        "data": [
            {
                "coinname": "eos",
                "coin_amount": "0",
                "coin_trade_frozen": "0"
            },
            {
                "coinname": "btc",
                "coin_amount": "0",
                "coin_trade_frozen": "0"
            },
            {
                "coinname": "usdt",
                "coin_amount": "0",
                "coin_trade_frozen": "0"
            },
            {
                "coinname": "eth",
                "coin_amount": "0",
                "coin_trade_frozen": "0"
            },
            {
                "coinname": "mbt",
                "coin_amount": "0",
                "coin_trade_frozen": "0"
            }
        ],
        "msg": "get user total balance success."
    }

### 返回参数说明
<table border="0">
<tr><th>参数名</th><th>类型</th><th>说明</th></tr>
<tr><td>status</td><td>string</td><td>状态，success：成功；fail：失败</td></tr>
<tr><td>err_no</td><td>int</td><td>错误码，0：success.；<br>
1：lack of arguments.；<br>
41：data is null.;<br>
201:invalid argument.</td></tr>
<tr><td>data</td><td>array</td><td>返回数据，coinname：币种名称；<br>
coin_amount：可用金额；<br>
coin_trade_frozen：交易冻结金额</td></tr>
<tr><td>msg</td><td>string</td><td><br>提示信息</td></tr>
</table>

### 备注
* 更多返回错误代码请看首页的错误代码描述

***

## 挂单

### 简要描述：
* 查询已成交订单接口
### 请求URL：
* https://api.minebit.com/openapi/v1/trade/order
### 请求方式：
* POST
### 参数：
<table border="0">
<tr><th>参数名</th><th>必选</th><th>类型</th><th>说明</th></tr>
<tr><td>accesskey</td><td>是</td><td>string</td><td>访问秘钥</td></tr>
<tr><td>timestamp</td><td>是</td><td>int</td><td>时间戳</td></tr>
<tr><td>signature</td><td>是</td><td>string</td><td>签名</td></tr>
<tr><td>price</td><td>是</td><td>string</td><td>价格</td></tr>
<tr><td>amount</td><td>是</td><td>string</td><td>数量</td></tr>
<tr><td>symbol</td><td>是</td><td>string</td><td>交易对</td></tr>
<tr><td>type</td><td>否</td><td>int</td><td>1：限价单；<br>2：市价单</td></tr>
<tr><td>side</td><td>是</td><td>int</td><td>1：卖单；<br>2：买单</td></tr>
</table>

### 返回示例

            {
        "status": "success",
        "err_no": 0,
        "data": {
            "error": null,
            "result": {
                "order_id": 116783
            },
            "id": 1534590591
        },
        "msg": "put order success"
    }

或

        {
        "status": "fail",
        "err_no": 210,
        "msg": "balance not enough.",
        "data": []
    }

### 返回参数说明
<table border="0">
<tr><th>参数名</th><th>类型</th><th>说明</th></tr>
<tr><td>status</td><td>string</td><td>状态，success：成功；fail：失败</td></tr>
<tr><td>err_no</td><td>int</td><td>错误码，0：success.；<br>
1：lack of arguments.；<br>
2：The quantity of the list is less than the minimum quantity.；<br>
41：data is null.;<br>
100:place order error.;<br>
201:invalid argument.;<br>
210:balance not enough.</tr>
<tr><td>data</td><td>array</td><td>返回数据，order_id：新建订单id</td></tr>
<tr><td>msg</td><td>string</td><td><br>提示信息</td></tr>
</table>

### 备注
* 更多返回错误代码请看首页的错误代码描述