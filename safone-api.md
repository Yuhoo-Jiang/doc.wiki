## 文档说明
    - 版本：3.1
    - 更新说明：
        - 201600725-版本3.1:订单创建接口增加thirdPayType(第三方支付平台类型属性）（NO.1）
        - 201600725-版本3.0:增加订单删除接口（NO.21)、继续支付接口（NO.22)
        - 201600715-版本2.9:客户端注册接口增加clientType参数（NO.9)
        - 201600711-版本2.8:新增安卓版本检测接口（NO.20)
        - 201600703-版本2.7:消息推送接口（NO.6)sos类型消息增加address参数；查询消息列表接口（NO.10)增加status参数（用于按读状态过滤数据)
        - 20160630-版本2.6:增加查询服务时间接口（NO.19)
        - 20160627-版本2.5:增加（按终端编号) 清除所有消息（NO.18)
        - 20160627-版本2.4:订单创建接口（NO.1)中微信增加返回sysTradeNo参数；支付结果查询接口（NO.5）去掉tradeNo参数；
        - 20160627-版本2.3:获取支付基本信息接口去掉折扣、单价信息，返回产品信息（NO.13),订单创建接口（NO.1)去掉quantity参数，增加productId参数
        - 20160626-版本2.2:获取支付基本信息接口增加各产品折扣信息（NO.13)
        - 20160624-版本2.1:增加标记所有消息为已读接口-按终端（NO.16)，终端未读消息总数接口（NO.17)； 消息状态标记接口（NO.11)支持批量
        - 20160623-版本2.0:增加个人信息获取接口（NO.14)，考勤日志列表接口（NO.15)
        - 20160622-版本1.9:增加获取支付基本信息接口（适用于订单创建前)（NO.13)
        - 20160619-版本1.8:增加消息列表接口（NO.10)，消息状态标记接口（NO.11)，消息删除接口(NO.12)
        - 20160618-版本1.7:增加客户端信息注册接口（NO.9)
        - 20160616-版本1.6:增加头像上传(NO.7)、个人信息修改(NO.8)接口
        - 20160614-版本1.5:推送接口支持JSON参数
        - 20160608-版本1.4:增加推送接口增加关机消息类型
        - 20160530-版本1.3:增加推送接口，订单列表查询接口
        - 20160520-版本1.2:增加订单支付查询接口
        - 20160517-版本1.1:增加订单创建接口
        - 20160514-版本1.0:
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
## - 消息类型说明

	type属性定义：离开安全区（1）进入安全区（2）sos（3）低电量（4）到校通知（5）关机通知（6） 
 
##  1. 订单创建接口
    - URL：http://120.76.43.225:8081/bizServer/service/payment/order/create
    
    - 请求类型：POST

	- Content-Type:application/json;charset=utf-8
    
    - 其他说明：调用三方平台支付前需调此接口创建订单
    

### - 请求参数

<table>
<thead>
<th>参数</th> <th>参数名称</th> <th>允许为空</th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>thirdPayType</td><td> 支付渠道</td><td> N </td><td> 第三方支付渠道，1:支付宝，2：微信</td></tr>
<tr>
<td>imei</td><td> 终端号</td><td> N </td><td> 当前需充值的终端号</td>
</tr>
<tr>
<td>productId</td><td>产品ID</td><td> N </td><td></td>
</tr>
<tr>
<td>clientId</td><td>手机终端ID</td><td> Y </td><td> 手机UUID></td>
</tr>
</table>
### - 参数格式
    {
        imei:'135265354875'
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
	    "totalAmount": "5.00",
		"thirdPayType":1//第三方支付渠道，1:支付宝，2：微信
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
	    "timestamp": "1463727478",
		"sysTradeNo": "2016052010062258388",
		"message":"",
		"thirdPayType":2//第三方支付渠道，1:支付宝，2：微信
	}

### - 错误描述
	
	请参考【统一描述：响应Code说明】



##  2. 支付宝支付异步通知接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/payment/order/notify/alipay

##  3. 微信支付异步通知接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/payment/order/notify/tenpay


##  4. 订单列表接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/payment/order/list
    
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
</tbody>
</table>

### - 参数格式
    page=1&pageSize=10&imei=135265354875
    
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
<td>list</td><td> 订单列表集合，见Order对象说明</td>
</tr>
</tbody>
</table>

    {
	    "code": "200",
	    "list": [
	        {
	            "createTime": "2016-05-30 22:12:31",
	            "description": "续费充值（RMB）：5.00",
	            "imei": "1123123",
	            "price": "5.00",
	            "quantity": 1,
	            "sysTradeNo": "2016053022123133595",
	            "thirdPayType": "支付宝",
	            "totalAmount": "5.00",
	            "tradeStateResult": "待支付"
	        },
	        {
	            "createTime": "2016-05-30 22:12:30",
	            "description": "续费充值（RMB）：5.00",
	            "imei": "1123123",
	            "price": "5.00",
	            "quantity": 1,
	            "sysTradeNo": "2016053022123066297",
	            "thirdPayType": "支付宝",
	            "totalAmount": "5.00",
	            "tradeStateResult": "待支付"
	        }
	    ]
	}


    
#### - Order对象说明

<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>sysTradeNo</td><td> 内部订单号</td></tr>
<tr>
<td>imei</td><td> 终端号</td></tr>
<tr>
<td>quantity</td><td> 数量</td></tr>
<tr>
<td>price</td><td> 单价</td></tr>
<tr>
<td>totalAmount</td><td> 总金额</td></tr>
<tr>
<td>description</td><td> 订单描述</td></tr>
<tr>
<td>thirdPayType</td><td>支付平台</td>
</tr>
<tr>
<td>createTime</td><td>订单创建时间</td></tr>
<tr>
<td>tradeNo</td><td>支付平台订单号</td></tr>
<tr>
<td>tradeStateResult</td><td>交易结果</td>
</tr>

</tbody>
</table>

##  5. 订单支付结果查询接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/payment/order/queryPayState
    
    - 请求类型：GET
    
    - 其他说明：查询订单的支付结果
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>sysTradeNo</td><td>商户订单号</td><td> N </td><td>内部订单号 </td>
</tr>
</tbody>
</table>

### - 请求参数及格式

	http://ip/service/payment/order/queryPayState?sysTradeNo=2016052014575836595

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


##  6. 消息推送接口
    - URL：http://120.76.43.225:8081/bizServer/service/push/toList
    
    - 请求类型：POST
    
	- Content-Type:application/json;charset=utf-8
    
    - 其他说明：推消息到设备
    	

### - 请求参数

#### - 公用参数

<table>
<thead>
<th>参数</th> <th>参数名称</th> <th>允许为空</th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>notifyType</td><td>通知类型</td><td> N </td><td> leaveArea：离开安全区</br>
comeArea: 进入安全区域</br>
sos: sos通知</br>
lowPower: 低电量通知</br>
atSchool: 到校提醒</br>
powerOff: 设备关机提醒</br>
</td></tr>
<tr>
<td>clientList</td><td> 终端IMEI列表</td><td> N </td><td> 多个IMEI使用分号隔开,如："1234567;2345678"</td>
</tr>
<tr>
<td>name</td><td>对象名称</td><td> N </td><td>学生名称或设备名称，如：小强、设备A</td></tr>
</table>


#### - 私有参数
<table>
<thead>
<th>参数</th> <th>参数名称</th> <th>允许为空</th><th>参数说明</th>
</thead>
<tbody>

<tr>
<td>address</td><td> 安全区域名</td><td> N </td><td> 仅leaveArea、comeArea或SOS通知类型时需要，如：重庆</td></tr>
<tr>
<td>time</td><td>指定的时间</td><td> N </td><td>仅atSchool通知类型时需要，如：08:20</td>
</tr>
</table>
### - 参数格式
    {
	    "notifyType": "leaveArea", 
	    "clientList": "135265354875;135265354876", 
	    "name": "小强", 
	    "address": "沙坪坝"
	}
    
### - 请求响应数据格式
	{
	    "code":200,
		"message":""
	}

### - 错误描述
	
	请参考【统一描述：响应Code说明】

##  7. 用户头像上传接口
    - URL：http://120.76.43.225:8081/bizServer/service/user/profile/uploadPhoto
    
    - 请求类型：POST
    
    - 其他说明：
	    - Form表单需指定multipart/form-data
    

### - 请求参数

<table>
<thead>
<th>参数</th> <th>参数名称</th> <th>允许为空</th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>file</td><td>图片数据</td><td> N </td><td></td>
</tr>
<tr>
<td>imei</td><td>终端ID</td><td> N </td><td></td>
</tr>
</table>

### - 请求响应数据格式
	{
		"code":"200"
		,"message":""
		,"path":"http://120.76.43.225:8081//pohto/20160616164405322.jpg"
	}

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
<td>path</td><td>图片的访问路径</td>
</tr>
</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】


##  8. 修改用户个人信息接口
    - URL：http://120.76.43.225:8081/bizServer/service/user/profile/update
    
    - 请求类型：POST
    
	- Content-Type:application/json;charset=utf-8
    
    - 其他说明：
	    
    

### - 请求参数

<table>
<thead>
<th>参数</th> <th>参数名称</th> <th>允许为空</th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>imei</td><td>终端编号</td><td> N </td><td></td>
</tr>
<tr>
<td>name</td><td>姓名</td><td> N </td><td></td>
</tr>
<tr>
<td>nickname</td><td>昵称</td><td> N </td><td></td>
</tr>
<tr>
<td>height</td><td>身高</td><td> N </td><td></td>
</tr>
<tr>
<td>weight</td><td>体重</td><td> N </td><td></td>
</tr>
<tr>
<td>schoolName</td><td>学校名称</td><td> N </td><td></td>
</tr>
<tr>
<td>className</td><td>年级</td><td> N </td><td></td>
</tr>
<tr>
<td>birthday</td><td>生日</td><td> N </td><td>格式：yyyy-MM-dd</td>
</tr>
<tr>
<td>stuNo</td><td>学籍号</td><td> N </td><td></td>
</tr>
</table>
### - 参数格式
    {
		"imei":"863879020003979"
		,"name":"小强"
		,"nickname":"小强"
		,"height":120
		,"weight":60
		,"schoolName":"实验小学"
		,"stuNo":"8888888"
		,"birthday":"2013-06-06"
		,"className":"二年级"
	}

### - 请求响应数据格式
	{
		"code":"200"
		,"message":""
	}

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
<td>message</td><td>响应描述</td>
</tr>
</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】

##  9. 客户端信息注册
    - URL：http://120.76.43.225:8081/bizServer/service/client/register
    
    - 请求类型：POST

	- Content-Type:application/json;charset=utf-8
    
    - 其他说明：
	    
    

### - 请求参数

<table>
<thead>
<th>参数</th> <th>参数名称</th> <th>允许为空</th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>imei</td><td>终端编号</td><td> N </td><td></td>
</tr>
<tr>
<td>pushId</td><td>个推ID</td><td> N </td><td></td>
</tr>
<tr>
<td>clientType</td><td>客户端类型</td><td> N </td><td>0-android,1-ios; 默认0</td>
</tr>
</table>
### - 参数格式
    {
		"imei":"863879020003979"
		,"pushId":"f850dffeb4d2a4432b059f396163092e"
	}

### - 请求响应数据格式
	{
		"code":"200"
		,"message":""
	}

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
<td>message</td><td>响应描述</td>
</tr>
</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】


##  10. 查询消息列表接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/userMessage/list
    
    - 请求类型：GET
    
    - 其他说明：
    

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
<td>pageSize</td><td> 每页显示数</td><td> Y </td><td> 允许空,默认10条;如果想取所有数据可传入999999</td>
</tr>
<tr><td>imei</td><td> 终端号</td><td> N </td><td> 当前查询的终端号</td>
</tr>
<tr><td>status</td><td>已读状态</td><td> N </td><td>用于按读状态过滤列表；未读：空或0，已读：1</td>
</tr>
</tbody>
</table>

### - 参数格式
    page=1&pageSize=10&imei=869876543210010
    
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
<td>list</td><td> 消息列表集合，见**消息对象**说明</td>
</tr>
</tbody>
</table>

    {
	    "code": "200",
	    "list": [
	        {
	            "content": "小强发出SOS求救信号，请确认宝贝是否安全！",
	            "createTime": "2016-06-19 01:36:52",
	            "id": "1001",
	            "imei": "869876543210010",
	            "status": "0",
	            "type": "3"
	        }
	    ]
	}


    
#### - 消息对象说明

<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>id</td><td>消息ID</td></tr>
<tr>
<td>content</td><td> 消息内容</td></tr>
<tr>
<td>type</td><td>消息内容（见统一说明)</td></tr>
<tr>
<td>status</td><td>状态：未读（0）已读（1）</td></tr>
<tr>
<td>createTime</td><td>创建时间</td></tr>
</tbody>
</table>

##  11. 消息标记为已读接口(支持批量) ###
    - URL：http://120.76.43.225:8081/bizServer/service/userMessage/read
    
    - 请求类型：GET
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>id</td><td>消息ID</td><td> N </td><td>批量操作时，各ID间使用逗号分隔；如：1001;1002;1003</td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/userMessage/read?id=1001;1002;1003
    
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
<td>message</td><td>响应描述</td>
</tr>
</tbody>
</table>


##  12. 消息删除接口
    - URL：http://120.76.43.225:8081/bizServer/service/userMessage/delete
    
    - 请求类型：POST

	- Content-Type:application/json;charset=utf-8
    
    - 其他说明：
	    
    

### - 请求参数

<table>
<thead>
<th>参数</th> <th>参数名称</th> <th>允许为空</th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>imei</td><td>终端编号</td><td> N </td><td></td>
</tr>
<tr>
<td>ids</td><td>消息ID数组</td><td> N </td><td></td>
</tr>

</table>
### - 参数格式
    {
		"ids":["1001","1002"]
		,"imei":"869876543210010"
	}

### - 请求响应数据格式
	{
		"code":"200"
		,"message":""
	}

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
<td>message</td><td>响应描述</td>
</tr>
</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】


##  13. 获取支付基本信息（适用于订单创建前) ###
    - URL：http://120.76.43.225:8081/bizServer/service/payment/order/getPayInfo
    
    - 请求类型：GET
    
    - 其他说明：在订单创建前获取
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>-</td><td>-</td><td> - </td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/payment/order/getPayInfo
  
  
### - 请求响应数据格式
	{
	    "code": "200", 
	    "products": [
	        {
	            "productPrice": "0.01", 
	            "productName": "1年", 
	            "productId": "ONE-YEAR"
	        }, 
	        {
	            "productPrice": "0.01", 
	            "productName": "3年", 
	            "productId": "THREE-YEAR"
	        }, 
	        {
	            "productPrice": "0.01", 
	            "productName": "5年", 
	            "productId": "FIVE-YEAR"
	        }
	    ]
	}
### - 请求响应参数说明
<table>
<thead>
<th>参数 </th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>code</td><td>响应码</td>
</tr>
<tr>
<td>price</td><td>单价：元/年</td>
</tr>
<tr>
<td>discounts</td><td>各产品折扣信息</td>
</tr>
</tbody>
</table>

 - 折扣信息说明
<table>
<thead>
<th>参数 </th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>product</td><td>套餐分类：product1表示1年套餐，2、3、4分别表示2年、3年、4年套餐</td>
</tr>
<tr>
<td>discount</td><td>折扣，默认为1（表示不打折)</td>
</tr>
</tbody>
</table>

##  14. 获取个人信息接口
    - URL：http://120.76.43.225:8081/bizServer/service/user/profile/get
    
    - 请求类型：GET
    
    - 其他说明：
	    
    

### - 请求参数

<table>
<thead>
<th>参数</th> <th>参数名称</th> <th>允许为空</th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>imei</td><td>终端编号</td><td> N </td><td></td>
</tr>
</table>
### - URL样例

	http://120.76.43.225:8081/bizServer/service/user/profile/get?imei=863879020003979

### - 请求响应数据格式
	{
	    "code": "200", 
	    "data": {
	        "birthday": "2013-06-06", 
	        "className": "一年约一班", 
	        "height": "", 
	        "id": "602017", 
	        "imei": "863879020003979", 
	        "name": "", 
	        "nickname": "", 
	        "photoImage": "http://120.76.43.225:8081/photo/20160616180854712.png", 
	        "schoolName": "内江小学", 
	        "stuNo": "", 
	        "weight": ""
	    }, 
	    "message": ""
	}

### - 响应参数说明
<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>imei</td><td>终端编号</td>
</tr>
<tr>
<td>name</td><td>姓名</td>
</tr>
<tr>
<td>nickname</td><td>昵称</td>
</tr>
<tr>
<td>height</td><td>身高</td>
</tr>
<tr>
<td>weight</td><td>体重</td>
</tr>
<tr>
<td>schoolName</td><td>学校名称</td>
</tr>
<tr>
<td>className</td><td>年级</td>
</tr>
<tr>
<td>birthday</td><td>生日,格式：yyyy-MM-dd</td>
</tr>
<tr>
<td>stuNo</td><td>学籍号</td>
</tr>
<tr>
<td>photoImage</td><td>头像地址</td>
</tr>
</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】


##  15. 考勤记录查询接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/user/checkin/list
    
    - 请求类型：GET
    
    - 其他说明：
    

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
</tbody>
</table>

### - 参数格式
    page=1&pageSize=10&imei=869876543210010
    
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
<td>list</td><td> 消息列表集合，见**考勤对象**说明</td>
</tr>
</tbody>
</table>

    {
	    "code": "200", 
	    "list": [
	        {
	            "id": "1002", 
	            "imei": "869876543210010", 
	            "time": "2017-01-01 12:00:00", 
	            "type": "0"
	        }, 
	        {
	            "id": "1005", 
	            "imei": "869876543210010", 
	            "time": "2001-01-02 11:31:11", 
	            "type": "1"
	        }
	        
	    ]
	}


    
#### - 考勤对象说明

<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>id</td><td>记录ID</td></tr>
<tr>
<td>imei</td><td> 终端编号</td></tr>
<tr>
<td>type</td><td>考勤类型：0=进校,1= 出校,3= 危险区域</td></tr>
<tr>
<td>time</td><td>考勤时间</td></tr>
</tbody>
</table>



##  16. 标记所有消息为已读（按终端) ###
    - URL：http://120.76.43.225:8081/bizServer/service/userMessage/readAll
    
    - 请求类型：GET
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>imei</td><td>终端编号</td><td> N </td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/userMessage/readAll?imei=135265354876
    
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
<td>message</td><td>响应描述</td>
</tr>
</tbody>
</table>


##  17. 获取终端未阅读消息总数 ###
    - URL：http://120.76.43.225:8081/bizServer/service/userMessage/unReadCount
    
    - 请求类型：GET
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>imei</td><td>终端编号</td><td> - </td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/userMessage/unReadCount?imei=135265354876
  
  
### - 请求响应数据格式
	{"code":"200","count":8,"message":""}

##  18. 清除所有消息（按终端编号) ###
    - URL：http://120.76.43.225:8081/bizServer/service/userMessage/clearAll
    
    - 请求类型：GET
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>imei</td><td>终端编号</td><td> - </td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/userMessage/clearAll?imei=135265354876
  
  
### - 请求响应数据格式
	{"code":"200","message":""}



##  19. 获取服务时间接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service//user/profile/getServTime
    
    - 请求类型：GET
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>imei</td><td>终端编号</td><td> - </td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/user/profile/getServTime?imei=863879020003979
  
  
### - 请求响应数据格式
	{"code":"200","serviceTime":"2024-12-12","message":""} 


##  20. 安卓版本检测接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/common/checkVersion
    
    - 请求类型：GET
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>-</td><td>-</td><td> - </td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/common/checkVersion
  
  
### - 请求响应数据格式
	{"code":"200","downloadUrl":"http://www.safphone.com:8081/download/version_4.apk ","version":"4"}


##  21. 订单删除接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/payment/order/deleteOrder
    
    - 请求类型：GET
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>sysTradeNo</td><td>内部订单编号</td><td>N</td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/payment/order/deleteOrder?sysTradeNo=1234567899877664
  
  
### - 请求响应数据格式
	{"code":"200","message":"具体原因"}

### - 错误描述
	
	请参考【统一描述：响应Code说明】


##  22. 继续支付接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/payment/order/repay
    
    - 请求类型：GET
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>sysTradeNo</td><td>内部订单编号</td><td>N</td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/payment/order/repay?sysTradeNo=1234567899877664
  
  
### - 请求响应数据格式
	请参考接口【1】的响应格式

### - 错误描述
	
	请参考【统一描述：响应Code说明】