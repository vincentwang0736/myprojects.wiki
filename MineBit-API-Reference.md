# Define Public Parameters
## Description：
All timestamp parameters are defined by millisecond.

## Input parameters：
<table border="0">
<tr><th>parameter name</th><th>type</th><th>description</th></tr>
<tr><td>timestamp</td><td>int</td><td>millisecond</td></tr>
<tr><td>type</td><td>int</td><td>1：limited order；<br>2：market order</td></tr>
<tr><td>side</td><td>int</td><td>0：all；<br>1：sell order；<br>2：buy order</td></tr>
</table>
## Return parameters：
<table border="0">
<tr><th>parameter name</th><th>type</th><th>description</th></tr>
<tr><td>addtime</td><td>int</td><td>millisecond</td></tr>
<tr><td>type</td><td>int</td><td>1：limited order；<br>2：market order</td></tr>
<tr><td>side</td><td>int</td><td><br>1：sell order；<br>2：buy order</td></tr>
</table>


# Global Error Code
<table border="0">
<tr><th>error code</th><th>error description</th></tr>
<tr><td>99999</td><td>Failure of interface authentication(Signature error)</td></tr>
<tr><td>99998</td><td>authorization expires(signature expired)</td></tr>
<tr><td>99997</td><td>parameter missing</td></tr>
<tr><td>99996</td><td>accesskey error</td></tr>
<tr><td>99995</td><td>request parameter error</td></tr>
<tr><td>99994</td><td>no support for this type temporarily</td></tr>
<tr><td>99993</td><td>request timeout</td></tr>
</table>


# Open Api Interface Signature Verification

MD5 parameter signature methods<br>
1.Assign the corresponding accesskey and secretkey to api.

2.When the API is called, the request parameters need to be verified in signature. The signature method is as follows:

    a. Arrange all request parameters in alphabetical order by request parameter names:Key=value&key=value&...key=value. For example, sort the strings atong=1, mrong=2, crong=3 as: arong=1, crong=3, mrong=2. Then merge the parameters into follows: arrhong=1&crong=3&mrong=2. FILES parameters do not participate in merging.<br>
    b. Add secretkey to the head of the parameter string ,then encrypt the string with MD5. The encrypted string needs to be uppercase.just get the signature now.Merge &signature=signature with the parameters string derived from a.

call api：https://api.minebit.com/openapi/v1/trade/order<br>
request method：post<br>
request parameter：<br>
accesskey=app_key<br>
signature=BCC7C71CF93F9CDBDB88671B701D8A35<br>
timestamp=1534591800543<br>
parameter1=value1<br>
parameter2=value2<br>
…….

Note：The secretkey is only used for encryption. Please do not use it in the request parameters in case of data leakage.<br>
As above,the timestamp will be used to verify whether or not the request is expired.So even if the request link is been taken entirely,the data will be secure.


# Api Reference：

## Query Excuted Orders

### Brief description：
* query excuted orders
### Request URL：
* https://api.minebit.com/openapi/v1/trade/finished_orders
### Request method：
* POST
### Parameters：
<table border="0">
<tr><th>parameter name</th><th>is required</th><th>type</th><th>description</th></tr>
<tr><td>accesskey</td><td>yes</td><td>string</td><td>access key</td></tr>
<tr><td>timestamp</td><td>yes</td><td>int</td><td>timestamp</td></tr>
<tr><td>signature</td><td>yes</td><td>string</td><td>signature</td></tr>
<tr><td>symbol</td><td>yes</td><td>string</td><td>trading pair</td></tr>
<tr><td>offset</td><td>yes</td><td>int</td><td>offset, default 0</td></tr>
<tr><td>limit</td><td>yes</td><td>int</td><td>displayed quantity</td></tr>
<tr><td>type</td><td>no</td><td>int</td><td>1：limited order；<br>2：market order</td></tr>
<tr><td>side</td><td>no</td><td>int</td><td>0：all order；<br>1：sell order；<br>2：buy order</td></tr>
</table>

### Return instance

      {
        "status": "fail",
        "err_no": 41,
        "data": [],
        "msg": "data is null"
    }

or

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

### Returned parameters description
<table border="0">
<tr><th>parameter name</th><th>type</th><th>description</th></tr>
<tr><td>status</td><td>string</td><td>status，success：success；
fail：fail</td></tr>
<tr><td>err_no</td><td>int</td><td>error code，0：success.；<br>
1：lack of arguments.；<br>
41：data is null.;<br>
201:invalid argument.</td></tr>
<tr><td>data</td><td>array</td><td>returned data，side: 1 sell order，2 buy order；<br>
addtime：order created time；<br>
type：1limited order，2：market order；<br>
price：price<br>
avg_price:average excuted price<br>
deal_amount：deal amount；<br>
order_id：order id；<br>
amount：order amount；<br>
symbol：trading pair；<br>
finishtime：order excuted time；<br>
status：1:excuted 2:executed partially</td></tr>
<tr><td>msg</td><td>string</td><td><br>notice message</td></tr>
</table>

### Note
* Please view home page’s description about error code if you want to acquire more returned error code.

***

## Query Assets Information

### Brief description：
* query assets information interface
### Request URL：
* https://api.minebit.com/openapi/v1/userasset/balances
### Request method：
* POST
### Parameters：
<table border="0">
<tr><th>parameter name</th><th>is required</th><th>type</th><th>description</th></tr>
<tr><td>accesskey</td><td>yes</td><td>string</td><td>access key</td></tr>
<tr><td>timestamp</td><td>yes</td><td>int</td><td>timestamp</td></tr>
<tr><td>signature</td><td>yes</td><td>string</td><td>signature</td></tr>
<tr><td>coin</td><td>no</td><td>string</td><td>coin name</td></tr>
</table>

### Return instance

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

### Returned parameters description
<table border="0">
<tr><th>parameter name</th><th>type</th><th>description</th></tr>
<tr><td>status</td><td>string</td><td>status，success：success；
fail：fail</td></tr>
<tr><td>err_no</td><td>int</td><td>error code，0：success.；<br>
1：lack of arguments.；<br>
41：data is null.;<br>
201:invalid argument.</td></tr>
<tr><td>data</td><td>array</td><td>returned data，coinname：coin name；<br>
coin_amount：amount available；<br>
coin_trade_frozen：trading frozen amount</td></tr>
<tr><td>msg</td><td>string</td><td><br>notice message</td></tr>
</table>

### Note
* Please view home page’s description about error code if you want to acquire more returned error code.

***

## Order

### Brief description：
* order interface
### Request URL：
* https://api.minebit.com/openapi/v1/trade/order
### Request method：
* POST
### Parameters：
<table border="0">
<tr><th>parameter name</th><th>is required</th><th>type</th><th>description</th></tr>
<tr><td>accesskey</td><td>yes</td><td>string</td><td>access key</td></tr>
<tr><td>timestamp</td><td>yes</td><td>int</td><td>timestamp</td></tr>
<tr><td>signature</td><td>yes</td><td>string</td><td>signature</td></tr>
<tr><td>price</td><td>yes</td><td>string</td><td>price</td></tr>
<tr><td>amount</td><td>yes</td><td>string</td><td>amount</td></tr>
<tr><td>symbol</td><td>yes</td><td>string</td><td>trading pair</td></tr>
<tr><td>type</td><td>no</td><td>int</td><td>1：limited order；<br>2：market order</td></tr>
<tr><td>side</td><td>yes</td><td>int</td><td>1：sell order；<br>2：buy order</td></tr>
</table>

### Return instance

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

### Returned parameters description
<table border="0">
<tr><th>parameter name</th><th>type</th><th>description</th></tr>
<tr><td>status</td><td>string</td><td>status，success：success；
fail：fail</td></tr>
<tr><td>err_no</td><td>int</td><td>error code，0：success.；<br>
1：lack of arguments.；<br>
2：The quantity of the list is less than the minimum quantity.；<br>
41：data is null.;<br>
100:place order error.;<br>
201:invalid argument.;<br>
210:balance not enough.</tr>
<tr><td>data</td><td>array</td><td>returned data，order_id：new order id</td></tr>
<tr><td>msg</td><td>string</td><td><br>notice message</td></tr>
</table>

### Note
* Please view home page’s description about error code if you want to acquire more returned error code.

### Code sample：

    <?php
        /**
         * post request
         * @param $url $postfield array:$header
         * @return json
         */
        function post_request($url, $postfield, $header=array())
        {
            $user_agent ="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_11_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/47.0.2526.80 Safari/537.36";
            $ch = curl_init();    // initialization CURL handle
            curl_setopt($ch, CURLOPT_URL, $url); //set the requested URL
            curl_setopt($ch, CURLOPT_RETURNTRANSFER,1);// set as true and convert the result of curl_exec() to string,rather than output directly.
            curl_setopt($ch, CURLOPT_POST, 1);//enablesubmission post
            curl_setopt($ch, CURLOPT_POSTFIELDS, $postfield); //set string submitted by POST
            curl_setopt($ch, CURLOPT_TIMEOUT, 50); // timeout time
            curl_setopt($ch, CURLOPT_USERAGENT, $user_agent);//HTTP request User-Agent:header
            if(!empty($header))
            {
                $header_data = array();
                foreach ($header as $k=>$v)
                {
                    $str = $k.": ".$v;
                    $header_data[] = $str;
                }
                curl_setopt($ch,CURLOPT_HTTPHEADER,$header_data);//set HTTP header message
            }
            
            $document = curl_exec($ch); //excute the predefined CURL
            curl_close($ch);
            return $document;
        }
        /**
         * get request
         * @param $url array:$header
         * @return json
         */
        function get_request($url, $header=array())
        {
            $user_agent ="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_11_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/47.0.2526.80 Safari/537.36";
            $ch = curl_init();    // initialization CURL handle
            curl_setopt($ch, CURLOPT_URL, $url); //set requested URL
            curl_setopt($ch, CURLOPT_RETURNTRANSFER,1);// set as true and convert the result of curl_exec() to string,rather than output directly.
            curl_setopt($ch, CURLOPT_TIMEOUT, 50); // timeout time
            curl_setopt($ch, CURLOPT_USERAGENT, $user_agent);//HTTP request User-Agent:header
            if(!empty($header))
            {
                $header_data = array();
                foreach ($header as $k=>$v)
                {
                    $str = $k.": ".$v;
                    $header_data[] = $str;
                }
                curl_setopt($ch,CURLOPT_HTTPHEADER,$header_data);//set HTTP header message
            }
            $document = curl_exec($ch); //excute the predefined CURL
            curl_close($ch);
            return $document;
        }
        /**
         * splice request parameters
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
        $params['accesskey'] = "xxxxxxxxxxxxxxxxxxxxxxx"; 
        $date = date("Y-m-d",time());
        list($msec, $sec) = explode(' ', microtime());
        $msectime =  (float)sprintf('%.0f', (floatval($msec) + floatval($sec)) * 1000);
        $params['timestamp'] = $msectime;
        $params['price'] = 5000;
        $params['amount'] = 1;
        $params['symbol'] = "eth_btc";
        $params['type'] = 1;
        $params['side'] = 1;
        $secretkey = "xxxxxxxxxxxxxxxxxxxxx";
        // generating signature
        ksort($params);
        $params_str = "";
        foreach ($params as $key => $value) {
            $params_str .= $key ."=". $value ."&";
        }
        $params['signature'] = strtoupper(md5($params_str . "secretkey=" . $secretkey));
        echo $params['timestamp'];echo "<br />";    // please release the note when you view the timestamp.
        var_dump($params['signature']);die;    // please release the note as generating signature.
        $params_str .= "signature=".$params['signature'];
        $url = $tmp_host.$tmp_resource_path."?".$params_str;
        $res = post_request($url, $params);
         print_r(json_decode($res,true));
         echo "\n";

***

## Cancel Order

### Brief description：
* cancel order interface
### Request URL：
* https://api.minebit.com/openapi/v1/trade/cancel_order
### Request method：
* POST
### Parameters：
<table border="0">
<tr><th>parameter name</th><th>is required</th><th>type</th><th>description</th></tr>
<tr><td>accesskey</td><td>yes</td><td>string</td><td>access key</td></tr>
<tr><td>timestamp</td><td>yes</td><td>int</td><td>timestamp</td></tr>
<tr><td>signature</td><td>yes</td><td>string</td><td>signature</td></tr>
<tr><td>symbol</td><td>yes</td><td>string</td><td>trading pair</td></tr>
<tr><td>order_id</td><td>yes</td><td>int</td><td>order id</td></tr>
</table>

### Return instance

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

or

    {
        "status": "fail",
        "err_no": 101,
        "msg": "order is not exist or has been cancelled.",
        "data": []
    }

### Returned parameters description
<table border="0">
<tr><th>parameter name</th><th>type</th><th>description</th></tr>
<tr><td>status</td><td>string</td><td>status，success：success；
fail：fail</td></tr>
<tr><td>err_no</td><td>int</td><td>error code，0：success.；<br>
1：lack of arguments.；<br>
41：data is null.;<br>
101:order is not exist or has been finished.;<br>
201:invalid argument.</td></tr>
<tr><td>data</td><td>array</td><td>returned data，order_id：cancelled order id</td></tr>
<tr><td>msg</td><td>string</td><td><br>notice message</td></tr>
</table>

### Note
* Please view home page’s description about error code if you want to acquire more returned error code.

***

## Query Trading Depth

### Brief description：
* query trading depth interface
### Request URL：
* https://api.minebit.com/openapi/v1/market/depth
### Request method：
* POST
### Parameters：
<table border="0">
<tr><th>parameter name</th><th>is required</th><th>type</th><th>description</th></tr>
<tr><td>symbol</td><td>yes</td><td>string</td><td>trading pair</td></tr>
<tr><td>type</td><td>no</td><td>int</td><td>1：limited order；<br>2：market order</td></tr>
<tr><td>side</td><td>yes</td><td>int</td><td>0：all；<br>1：sell order；<br>2：buy order</td></tr>
</table>

### Return instance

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

### Returned parameters description
<table border="0">
<tr><th>parameter name</th><th>type</th><th>description</th></tr>
<tr><td>status</td><td>string</td><td>status，success：success；
fail：fail</td></tr>
<tr><td>err_no</td><td>int</td><td>error code，0：success.；<br>
1：lack of arguments.；<br>
41：data is null.;<br>
201:invalid argument.</td></tr>
<tr><td>data</td><td>array</td><td>returned data， depth：depth；<br>
buy:buy；<br>
sell：sell；<br>
price：price<br>
amount：order amount</td></tr>
<tr><td>msg</td><td>string</td><td><br>notice message</td></tr>
</table>

### Note
* Please view home page’s description about error code if you want to acquire more returned error code.

***

## Market Quotation

### Brief description：
* market quotation interface
### Request URL：
* https://api.minebit.com/openapi/v1/market/quote
### Request method：
* POST
### Parameters：
<table border="0">
<tr><th>parameter name</th><th>is required</th><th>type</th><th>description</th></tr>
<tr><td>symbol</td><td>yes</td><td>string</td><td>trading pair</td></tr>
</table>

### Return instance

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

### Returned parameters description
<table border="0">
<tr><th>parameter name</th><th>type</th><th>description</th></tr>
<tr><td>status</td><td>string</td><td>status，success：success；
fail：fail</td></tr>
<tr><td>err_no</td><td>int</td><td>error code，0：success；<br>
1：fail；<br>
2：data is empty</td></tr>
<tr><td>data</td><td>array</td><td>returned data，close:closed price(day)；<br>
vol:transaction volume；<br>
amount：transaction amount；<br>
count：transaction quantity；<br>
high：the hignest price；<br>
low：the lowest price；<br>
open：open price(day)；<br>
symbol：trading pair；<br>
buy：buy 1；<br>
sell：sell 1</td></tr>
<tr><td>msg</td><td>string</td><td><br>notice message</td></tr>
</table>

### Note
* Please view home page’s description about error code if you want to acquire more returned error code.

***

## Query Unexcuted Orders

### Brief description：
* query unexcuted orders
### Request URL：
* https://api.minebit.com/openapi/v1/trade/pending_orders
### Request method：
* POST
### Parameters：
<table border="0">
<tr><th>parameter name</th><th>is required</th><th>type</th><th>description</th></tr>
<tr><td>accesskey</td><td>yes</td><td>string</td><td>access key</td></tr>
<tr><td>timestamp</td><td>yes</td><td>int</td><td>timestamp</td></tr>
<tr><td>signature</td><td>yes</td><td>string</td><td>signature</td></tr>
<tr><td>symbol</td><td>yes</td><td>string</td><td>trading pair</td></tr>
<tr><td>offset</td><td>yes</td><td>int</td><td>offset, default 0</td></tr>
<tr><td>limit</td><td>yes</td><td>int</td><td>displayed quantity</td></tr>
<tr><td>type</td><td>no</td><td>int</td><td>1：limited order；<br>2：market order（not support tempoparily）</td></tr>
<tr><td>side</td><td>no</td><td>int</td><td>0：all orders；<br>1：sell order；（not support tempoparily）<br>2：buy order（not support tempoparily）</td></tr>
</table>

### Return instance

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

### Returned parameters description
<table border="0">
<tr><th>parameter name</th><th>type</th><th>description</th></tr>
<tr><td>status</td><td>string</td><td>status，success：success；
fail：fail</td></tr>
<tr><td>err_no</td><td>int</td><td>error code，0：success.；<br>
1：lack of arguments.；<br>
41：data is null.;<br>
201:invalid argument.</td></tr>
<tr><td>data</td><td>array</td><td>returned data，side: 1 sell order，2 buy order；<br>
addtime：order created time；<br>
type：1limited order，2：market order；<br>
price：price<br>
deal_amount：deal amount；<br>
order_id：order id；<br>
amount：order amount；<br>
symbol：trading pair；<br>
<tr><td>msg</td><td>string</td><td><br>notice message</td></tr>
</table>

### Note
* Please view home page’s description about error code if you want to acquire more returned error code.

***

## Aquire Unexcuted Orders Detail 

### Brief description：
* aquire unexcuted orders detail interface
### Request URL：
* https://api.minebit.com/openapi/v1/trade/order_info
### Request method：
* POST
### Parameters：
<table border="0">
<tr><th>parameter name</th><th>is required</th><th>type</th><th>description</th></tr>
<tr><td>accesskey</td><td>yes</td><td>string</td><td>access key</td></tr>
<tr><td>timestamp</td><td>yes</td><td>int</td><td>timestamp</td></tr>
<tr><td>signature</td><td>yes</td><td>string</td><td>signature</td></tr>
<tr><td>symbol</td><td>yes</td><td>string</td><td>trading pair</td></tr>
<tr><td>ordier_id</td><td>yes</td><td>int</td><td>order id</td></tr>
</table>

### Return instance

    {
        "status": "fail",
        "err_no": 42,
        "data": [],
        "msg": "data is null or this order has been finished."
    }

or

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

### Returned parameters description
<table border="0">
<tr><th>parameter name</th><th>type</th><th>description</th></tr>
<tr><td>status</td><td>string</td><td>status，success：success；
fail：fail</td></tr>
<tr><td>err_no</td><td>int</td><td>error code，0：success.；<br>
1：lack of arguments.；<br>
41：data is null.;<br>
42：data is null or this order has been finished.；<br>
201:invalid argument.</td></tr>
<tr><td>data</td><td>array</td><td>returned data，amount：amount；<br>
addtime：order created time；<br>
order_id：order id；<br>
status：0 unexcuted，1 excuted；<br>
symbol:trading pair；<br>
avg_price:average transaction price；<br>
deal_amount：deal amount；<br>
type :1limited order，2market order；<br>
side：1 sell order，2 buy order；</td></tr>
<tr><td>msg</td><td>string</td><td><br>notice message</td></tr>
</table>

### Note
* Please view home page’s description about error code if you want to acquire more returned error code.

***

## 24h Market Quotation Of All Trading Pairs

### Brief description：
* 24h market quotation of all trading pairs interface
### Request URL：
* https://api.minebit.com/openapi/v1/market/all_quote
### Request method：
* POST
* GET
### Parameters：
<table border="0">
<tr><th>parameter name</th><th>is required</th><th>type</th><th>description</th></tr>
</table>

### Return instance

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

### Returned parameters description
<table border="0">
<tr><th>parameter name</th><th>type</th><th>description</th></tr>
<tr><td>status</td><td>string</td><td>status，success：success；
fail：fail</td></tr>
<tr><td>err_no</td><td>int</td><td>error code，0：success.<br>
1：fail.<br></tr>
<tr><td>data</td><td>array</td><td>returned data，id:data id；<br>
close:closed price(day)；<br>
vol:transaction volume；<br>
amount：transaction amount；<br>
count：transaction quantity；<br>
high：the hignest price；<br>
low：the lowest price；<br>
open：open price(day)；<br>
symbol：trading pair</td></tr>
<tr><td>msg</td><td>string</td><td><br>notice message</td></tr>
</table>

### Note
* Please view home page’s description about error code if you want to acquire more returned error code.
