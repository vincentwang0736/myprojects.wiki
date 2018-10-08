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
* 挂单接口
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

### 示例代码：

    <?php
        /**
         * post请求
         * @param $url $postfield array:$header
         * @return json
         */
        function post_request($url, $postfield, $header=array())
        {
            $user_agent ="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_11_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/47.0.2526.80 Safari/537.36";
            $ch = curl_init();    // 初始化CURL句柄
            curl_setopt($ch, CURLOPT_URL, $url); //设置请求的URL
            curl_setopt($ch, CURLOPT_RETURNTRANSFER,1);// 设为TRUE把curl_exec()结果转化为字串，而不是直接输出
            curl_setopt($ch, CURLOPT_POST, 1);//启用POST提交
            curl_setopt($ch, CURLOPT_POSTFIELDS, $postfield); //设置POST提交的字符串
            curl_setopt($ch, CURLOPT_TIMEOUT, 50); // 超时时间
            curl_setopt($ch, CURLOPT_USERAGENT, $user_agent);//HTTP请求User-Agent:头
            if(!empty($header))
            {
                $header_data = array();
                foreach ($header as $k=>$v)
                {
                    $str = $k.": ".$v;
                    $header_data[] = $str;
                }
                curl_setopt($ch,CURLOPT_HTTPHEADER,$header_data);//设置HTTP头信息
            }
            // curl_setopt($ch, CURLOPT_HTTPHEADER, array(
            //     'Content-Type: application/json',
            //     'Content-Length: ' . strlen($postfield)
            // ));
            $document = curl_exec($ch); //执行预定义的CURL
            curl_close($ch);
            return $document;
        }
        /**
         * get请求
         * @param $url array:$header
         * @return json
         */
        function get_request($url, $header=array())
        {
            $user_agent ="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_11_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/47.0.2526.80 Safari/537.36";
            $ch = curl_init();    // 初始化CURL句柄
            curl_setopt($ch, CURLOPT_URL, $url); //设置请求的URL
            curl_setopt($ch, CURLOPT_RETURNTRANSFER,1);// 设为TRUE把curl_exec()结果转化为字串，而不是直接输出
            curl_setopt($ch, CURLOPT_TIMEOUT, 50); // 超时时间
            curl_setopt($ch, CURLOPT_USERAGENT, $user_agent);//HTTP请求User-Agent:头
            if(!empty($header))
            {
                $header_data = array();
                foreach ($header as $k=>$v)
                {
                    $str = $k.": ".$v;
                    $header_data[] = $str;
                }
                curl_setopt($ch,CURLOPT_HTTPHEADER,$header_data);//设置HTTP头信息
            }
            $document = curl_exec($ch); //执行预定义的CURL
            curl_close($ch);
            return $document;
        }
        /**
         * 拼接请求参数
         * @param array $params
         * @return str
         */
        function get_param_str($params)
        {
            ksort($params);
            $str = "";
            foreach ($params as $k=>$v)
            {
                $str .= $k."=".$v."&";
            }
            $str = rtrim($str, "&");
            return $str;
        }
        $tmp_host = "https://api.minebit.com/openapi";
        $tmp_resource_path = "/v1/trade/order";
        $params = array();
        $params['accesskey'] = "xxxxxxxxxxxxxxxxxxxxxxxx"; 
        $date = date("Y-m-d",time());
        list($msec, $sec) = explode(' ', microtime());
        $msectime =  (float)sprintf('%.0f', (floatval($msec) + floatval($sec)) * 1000);
        $params['timestamp'] = $msectime;
        $params['price'] = 5000;
        $params['amount'] = 1;
        $params['symbol'] = "eth_btc";
        $params['type'] = 1;
        $params['side'] = 1;
        $secretkey = "xxxxxxxxxxxxxxxxxxxxxxxxxx";
        // 生成签名
        ksort($params);
        $params_str = "";
        foreach ($params as $key => $value) {
            $params_str .= $key ."=". $value ."&";
        }
        // $params_str = rtrim($params_str, "=");
        $params['signature'] = strtoupper(md5($params_str . "secretkey=" . $secretkey));
        echo $params['timestamp'];echo "<br />";    // 查看时间戳时将此行注释放开
        var_dump($params['signature']);die;    // 查看生成签名时将此行注释放开
        $params_str .= "signature=".$params['signature'];
        $url = $tmp_host.$tmp_resource_path."?".$params_str;
        //return post_request($url, $params);
         $res = post_request($url, $params);
         print_r(json_decode($res,true));
         echo "\n";


***

## 撤销订单

### 简要描述：
* 撤销订单接口
### 请求URL：
* https://api.minebit.com/openapi/v1/trade/cancel_order
### 请求方式：
* POST
### 参数：
<table border="0">
<tr><th>参数名</th><th>必选</th><th>类型</th><th>说明</th></tr>
<tr><td>accesskey</td><td>是</td><td>string</td><td>访问秘钥</td></tr>
<tr><td>timestamp</td><td>是</td><td>int</td><td>时间戳</td></tr>
<tr><td>signature</td><td>是</td><td>string</td><td>签名</td></tr>
<tr><td>symbol</td><td>是</td><td>string</td><td>交易对</td></tr>
<tr><td>order_id</td><td>是</td><td>int</td><td>订单id</td></tr>
</table>

### 返回示例

      {
        "status": "success",
        "err_no": 0,
        "data": {
            "error": null,
            "result": {
                "order_id": 1878
            },
            "id": 1534313548
        },
        "msg": "cancellation success."
    }

或

    {
        "status": "fail",
        "err_no": 101,
        "msg": "order is not exist or has been cancelled.",
        "data": []
    }

### 返回参数说明
<table border="0">
<tr><th>参数名</th><th>类型</th><th>说明</th></tr>
<tr><td>status</td><td>string</td><td>状态，success：成功；fail：失败</td></tr>
<tr><td>err_no</td><td>int</td><td>错误码，0：success.；<br>
1：lack of arguments.；<br>
41：data is null.;<br>
101:order is not exist or has been finished.;<br>
201:invalid argument.</td></tr>
<tr><td>data</td><td>array</td><td>order_id：所撤销订单id</td></tr>
<tr><td>msg</td><td>string</td><td><br>提示信息</td></tr>
</table>

### 备注
* 更多返回错误代码请看首页的错误代码描述

***

## 查询交易深度

### 简要描述：
* 查询交易深度接口
### 请求URL：
* https://api.minebit.com/openapi/v1/market/depth
### 请求方式：
* POST
### 参数：
<table border="0">
<tr><th>参数名</th><th>必选</th><th>类型</th><th>说明</th></tr>
<tr><td>symbol</td><td>是</td><td>string</td><td>交易对</td></tr>
<tr><td>type</td><td>否</td><td>int</td><td>1：限价单；<br>2：市价单</td></tr>
<tr><td>side</td><td>是</td><td>int</td><td>0：买卖单；<br>1：卖单；<br>2：买单</td></tr>
</table>

### 返回示例

      {
        "status": "success",
        "err_no": 0,
        "msg": "get depth success",
        "data": {
            "depth": {
                "buy": [
                    {
                        "price": 0.05,
                        "amount": 9.807
                    },
                    {
                        "price": 0.02,
                        "amount": 0.002
                    },
                    {
                        "price": 0.01,
                        "amount": 10
                    },
                    {
                        "price": 0.001,
                        "amount": 1.01
                    }
                ],
                "sell": [
                    {
                        "price": 0.1,
                        "amount": 1.029
                    },
                    {
                        "price": 0.14,
                        "amount": 0.1
                    }
                ]
            }
        }
    }

### 返回参数说明
<table border="0">
<tr><th>参数名</th><th>类型</th><th>说明</th></tr>
<tr><td>status</td><td>string</td><td>状态，success：成功；fail：失败</td></tr>
<tr><td>err_no</td><td>int</td><td>错误码，0：success.；<br>
1：lack of arguments.；<br>
41：data is null.;<br>
201:invalid argument.</td></tr>
<tr><td>data</td><td>array</td><td>返回数据， depth：深度；<br>
buy:买入；<br>
sell：卖出；<br>
price：价格；<br>
amount：挂单数量</td></tr>
<tr><td>msg</td><td>string</td><td><br>提示信息</td></tr>
</table>

### 备注
* 更多返回错误代码请看首页的错误代码描述

***

## 行情

### 简要描述：
* 行情接口
### 请求URL：
* https://api.minebit.com/openapi/v1/market/quote
### 请求方式：
* POST
### 参数：
<table border="0">
<tr><th>参数名</th><th>必选</th><th>类型</th><th>说明</th></tr>
<tr><td>symbol</td><td>是</td><td>string</td><td>交易对</td></tr>
</table>

### 返回示例

      {
        "status": "success",
        "data": [
            {
                "close": 9,
                "vol": 81.355,
                "amount": 81.355,
                "count": 69,
                "high": 13,
                "low": 0.000001,
                "open": 0.01,
                "symbol": "eth_btc",
                "buy": 6,
                "sell": 9
            }
        ],
        "err_no": 0,
        "msg": "success"
    }

### 返回参数说明
<table border="0">
<tr><th>参数名</th><th>类型</th><th>说明</th></tr>
<tr><td>status</td><td>string</td><td>状态，success：成功；fail：失败</td></tr>
<tr><td>err_no</td><td>int</td><td>错误码，0：成功；<br>
1：失败；<br>
2：数据为空</td></tr>
<tr><td>data</td><td>array</td><td>返回数据，close:收盘价（日）；<br>
vol:成交的金额；<br>
amount：成交的数量；<br>
count：成交笔数；<br>
high：最高价；<br>
low：最低价；<br>
open：开盘价（日）；<br>
symbol：交易对；<br>
buy：买一价；<br>
sell：卖一价</td></tr>
<tr><td>msg</td><td>string</td><td><br>提示信息</td></tr>
</table>

### 备注
* 更多返回错误代码请看首页的错误代码描述

***

## 查询未成交订单

### 简要描述：
* 查询未成交订单接口
### 请求URL：
* https://api.minebit.com/openapi/v1/trade/pending_orders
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
<tr><td>type</td><td>否</td><td>int</td><td>1：限价单；<br>2：市价单（暂不支持）</td></tr>
<tr><td>side</td><td>否</td><td>int</td><td>0：买卖单；<br>1：卖单；（暂不支持）<br>2：买单（暂不支持）</td></tr>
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
            "side":2,
            "addtime": 1534265644610,
            "type": 1,
            "price": "0.1",
            "deal_amount": "0e-16",
            "order_id": 1867,
            "amount": "0.12",
            "symbol": "eth_btc"
        },
        {
            "side":1,
            "addtime": 1534263433920,
            "type": 1,
            "price": "0.1",
            "deal_amount": "0e-16",
            "order_id": 1866,
            "amount": "0.12",
            "symbol": "eth_btc"
        }
    ],
    "msg": "get pending orders success"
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
deal_amount：成交量；<br>
order_id：订单id；<br>
amount：挂单数量；<br>
symbol：交易对；<br>
<tr><td>msg</td><td>string</td><td><br>提示信息</td></tr>
</table>

### 备注
* 更多返回错误代码请看首页的错误代码描述

***

## 获取未成交订单详情

### 简要描述：
* 获取未成交订单详情接口
### 请求URL：
* https://api.minebit.com/openapi/v1/trade/order_info
### 请求方式：
* POST
### 参数：
<table border="0">
<tr><th>参数名</th><th>必选</th><th>类型</th><th>说明</th></tr>
<tr><td>accesskey</td><td>是</td><td>string</td><td>访问秘钥</td></tr>
<tr><td>timestamp</td><td>是</td><td>int</td><td>时间戳</td></tr>
<tr><td>signature</td><td>是</td><td>string</td><td>签名</td></tr>
<tr><td>symbol</td><td>是</td><td>string</td><td>交易对</td></tr>
<tr><td>ordier_id</td><td>是</td><td>int</td><td>交易订单id</td></tr>
</table>

### 返回示例

    {
        "status": "fail",
        "err_no": 42,
        "data": [],
        "msg": "data is null or this order has been finished."
    }

或

      {
        "status": "success",
        "err_no": 0,
        "data": {
            "error": null,
            "result": {
                "amount": "0.05",
                "addtime": 1534322265304,
                "deal_amount": "0",
                "order_id": 1888,
                "avg_price": "0.1",
                "status": 0,
                "type": 1,
                "side": 1,
                "symbol": "eth_btc"
            },
            "id": 1534336146847
        },
        "msg": "get order detail success."
    }

### 返回参数说明
<table border="0">
<tr><th>参数名</th><th>类型</th><th>说明</th></tr>
<tr><td>status</td><td>string</td><td>状态，success：成功；fail：失败</td></tr>
<tr><td>err_no</td><td>int</td><td>错误码，0：success.；<br>
1：lack of arguments.；<br>
41：data is null.;<br>
42：data is null or this order has been finished.；<br>
201:invalid argument.</td></tr>
<tr><td>data</td><td>array</td><td>返回数据，amount：数量；<br>
addtime：订单创建时间；<br>
order_id：订单id；<br>
status：0未成交，1已成交；<br>
symbol:交易对；<br>
avg_price:平均成交价；<br>
deal_amount：成交量；<br>
type :1限价单，2市价单；<br>
side：1卖单，2买单；</td></tr>
<tr><td>msg</td><td>string</td><td><br>提示信息</td></tr>
</table>

### 备注
* 更多返回错误代码请看首页的错误代码描述

***

## 所有交易对24小时行情

### 简要描述：
* 所有交易对24小时行情接口
### 请求URL：
* https://api.minebit.com/openapi/v1/market/all_quote
### 请求方式：
* POST
* GET
### 参数：
<table border="0">
<tr><th>参数名</th><th>必选</th><th>类型</th><th>说明</th></tr>
</table>

### 返回示例

      {
        "status": "success",
        "data": [
            {
                "id": 1534636800,
                "close": 0.06,
                "vol": 1074.4,
                "amount": 1074.4,
                "count": 559,
                "high": 22,
                "low": 0.04,
                "open": 9,
                "symbol": "eth_btc"
            },
            {
                "id": 1534636800,
                "close": 0.0763,
                "vol": 0,
                "amount": 0,
                "count": 0,
                "high": 0.0763,
                "low": 0.0763,
                "open": 0.0763,
                "symbol": "mbt_btc"
            }
        ],
        "err_no": 0,
        "msg": "success"
    }

### 返回参数说明
<table border="0">
<tr><th>参数名</th><th>类型</th><th>说明</th></tr>
<tr><td>status</td><td>string</td><td>状态，success：成功；fail：失败</td></tr>
<tr><td>err_no</td><td>int</td><td>错误码，0：成功.<br>
1：失败.<br></tr>
<tr><td>data</td><td>array</td><td>返回数据，id:数据的id；<br>
close:收盘价（日）；<br>
vol:成交的金额；<br>
amount：成交的数量；<br>
count：成交笔数；<br>
high：最高价；<br>
low：最低价；<br>
open：开盘价（日）；<br>
symbol：交易对</td></tr>
<tr><td>msg</td><td>string</td><td><br>提示信息</td></tr>
</table>

### 备注
* 更多返回错误代码请看首页的错误代码描述
