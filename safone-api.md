## 文档说明
    - 版本：1.2
    - 更新说明：
        - 20160514-版本1.0:
        - 20160517-版本1.1:增加订单创建接口
        - 20160520-版本1.2:增加订单支付查询接口
##  统一定义说明       

#### - 响应Code说明
<table>
<thead>
<th>响应码 </th><th> 描述</th>
<thead>
<tbody>
<tr>
<td>200 </td><td> 请求成功</td>
</tr>
<tr>
<td>500 </td><td> 服务器内部错误,错误原因见请获取message属性</td>
</tr>
</tbody>
</table>
        
##  1. 订单创建接口
    - URL：http://domain/services/payment/order/create
    
    - 请求类型：POST
    
    - 其他说明：调用三方平台支付前需调此接口创建订单
    

### - 请求参数

<table>
<thead>
<th>参数</th> <th>参数名称</th> <th>允许为空</th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>thirdPayType</td><td> 支付渠道</td><td> N </td><td> 第三方支付渠道，1:支付宝，2：微信，3：银联</td></tr>
<tr>
<td>user</td><td> 用户ID</td><td> N </td><td> 当前登陆用户ID</td>
</tr>
<tr>
<td>imei</td><td> 终端号</td><td> N </td><td> 当前需充值的终端号</td>
</tr>
<tr>
<td>quantity</td><td> 数量</td><td> N </td><td> 购买数量</td>
</tr>
<tr>
<td>clientId</td><td> 手机终端ID</td><td> Y </td><td> 手机UUID></td>
</tr>
</table>
### - 参数格式
    {
        user:'user20019'
        ,imei:'135265354875'
        ,quantity: 6
        ,thirdPayType:1
        ,clientId:'DEFS8854WDFS895DWDI895'
    }
    
### - 请求响应数据格式
### 支付宝 
    {
	    "code": "200",
	    "description": "续费充值（RMB）：5.00",
	    "notifyUrl": "",
	    "price": "5.00",
	    "quantity": 1,
	    "sysTradeNo": "2016052010062258388",
	    "totalAmount": "5.00"
	}

### 微信 
	{
	    "code":200,
		"appId": "wx8d3f622de14048a7",
	    "appKey": "1bdbf839e71d6b6a8688714e3f449562",
	    "code": "200",
	    "nonceStr": "828752f77ada1b8badf688bb8be59f9d",
	    "partnerId": "1345790901",
	    "prepayId": "wx2016052014582599f51b95b60793380901",
	    "sign": "DDB8DF5CFF700B57F3BD42BA7F3D511E",
	    "timestamp": "1463727478"
		"message":""
	}

### - 错误描述
	
	请参考【统一描述：响应Code说明】



##  2. 支付宝支付异步通知接口 ###
    - URL：http://domain/services/payment/order/notify/alipay

##  3. 微信支付异步通知接口 ###
    - URL：http://domain/services/payment/order/notify/tenpay


##  4. 订单列表接口 ###
    - URL：http://domain/services/payment/order/list
    
    - 请求类型：GET
    
    - 其他说明：获取用户的订单列表
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>page</td><td> 页码</td><td> N </td><td></td>
</tr>
<tr>
<td>pageSize</td><td> 每页显示数</td><td> Y </td><td> 允许空,默认10条</td>
</tr>
<tr><td>imei</td><td> 终端号</td><td> N </td><td> 当前查询的终端号</td>
</tr>
<tr><td>user</td><td> 用户ID</td><td> Y </td><td> 当前登陆用户ID,允许空</td>
</tr>
</tbody>
</table>

### - 参数格式
    page=1&pageSize=10&imei=135265354875&user=user20019
    
### - 请求响应参数及格式
<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>code</td><td> 响应码,见Code说明</td>
</tr>
<tr>
<td>orders</td><td> 订单列表集合，见Order对象说明</td>
</tr>
<tr><td>totalCount</td><td> 总订单数</td>
</tr>
</tbody>
</table>

    {
        code: 200
        totalCount:16
        orders:[
            {
                sysTradeNo:'2016051408125112345'
                ,user:'user20019'
                ,imei:'135265354875'
                ,quantity: 6
                ,price:'5.00'
                ,totalAmount:'30.00'
                ,description:'续费充值：6个月'
                ,crateTime:''
            }
        ]
    }


    
#### - Order对象说明

<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>sysTradeNo</td><td> 内部订单号
<tr>
<td>user</td><td> 用户ID</td>
<tr>
<td>imei</td><td> 终端号</td>
<tr>
<td>quantity</td><td> 数量</td>
<tr>
<td>price</td><td> 单价</td>
<tr>
<td>totalAmount</td><td> 总金额</td>
<tr>
<td>description</td><td> 订单描述</td>
<tr>
<td>createTime</td><td>订单创建时间</td>
<tr>
<td>tradeNo</td><td>支付平台订单号</td>
<tr>
<td>tradeState</td><td>交易结果</td>
</tr>

</tbody>
</table>

##  5. 订单支付结果查询接口 ###
    - URL：http://domain/services/payment/order/queryPayState
    
    - 请求类型：GET
    
    - 其他说明：查询订单的支付结果
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>tradeNo</td><td>支付平台订单号</td><td> N </td><td>第三方支付系统订单号</td>
</tr>
<tr>
<td>sysTradeNo</td><td>商户订单号</td><td> N </td><td>内部订单号 </td>
</tr>
</tbody>
</table>

### - 请求参数及格式

	http://ip/service/payment/order/queryPayState?tradeNo=123456789&sysTradeNo=2016052014575836595

### - 请求响应参数及格式
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th>说明</th>
</thead>
<tbody>
<tr>
<td>code</td><td> 响应码,见Code说明</td><td></td>
</tr>
<tr>
<td>state</td><td>支付结果</td><td>true：支付成功, false：未支付或失败</td>
</tr>

</tbody>
</table>
	{
	    "code": "200",
	    "state": false
	}


### - 错误描述
	
	请参考【统一描述：响应Code说明】