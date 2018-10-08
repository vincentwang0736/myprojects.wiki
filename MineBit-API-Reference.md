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
<tr><th>参数名</th><th>必选</th><th>类型</th><th>说明</th></tr>
<tr><th>参数名</th><th>必选</th><th>类型</th><th>说明</th></tr>
<tr><th>参数名</th><th>必选</th><th>类型</th><th>说明</th></tr>
<tr><th>参数名</th><th>必选</th><th>类型</th><th>说明</th></tr>
</table>

