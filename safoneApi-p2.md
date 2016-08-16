## 文档说明
    - 版本：1.0
    - 更新说明：
        - 201600813-版本1.0: 初始版本


<sup name="top"></sup>

## 目录

### 家长
- [注册接口](#a8) 
- [登录接口](#a11)
- [绑定学生机接口](#a12) 
- [获取已绑定学生列表](#getChildList)
- [密码找回接口](#a10)

###学生
- [查询成绩接口](#a3)
- [加入班级接口](#a2)
- [查询作业接口](#a7)
- [标记作业为已读](#markHomeworkAsRead)

### 学校及班级
- [获取学校列表](#getSchool) 
- [获取班级列表](#a1) 
 
### 短信验证码
- [发送手机短信验证码](#a9)

### 考评(未实现)
- [查询考评接口](#a4)
- [查询考评详细接口](#a5)

### 通知（未实现)
- [查询通知接口](#a6)
- [标记通知为已读](#markNoticeStatus)

##
       
##  统一定义说明
       
### - 请求header参数

	- accessToken：除登陆接口（使用token登录除外)、注册接口、短信发送接口外，其他接口调用时需将accessToken置于请header中，后面不再特殊说明。 
 	
 	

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
<tr>
<td>501 </td><td> accessToken验证失败（含过期），此时需重新登陆以获取最新的token</td>
</tr>
</tbody>
</table>

##  接口定义  ##


<a name="getSchool"></a>

###  》》获取学校列表 [Top](#top) 
 
    - URL：http://www.safphone.com:8081/bizServer/service/v2/school/list
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    schoolId=6
<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>-</td><td>-</td>
</tr>
</tbody>
</table>

### - URL样例
    http://www.safphone.com:8081/bizServer/service/v2/school/list

### - 请求响应数据格式
	{
	    "code": "200",
	    "list": [
	        {
	            "id": "1",
	            "name": "西师附小"
	        }
	    ]
	}
#### - 班级对象说明

<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>id</td><td>学校ID</td></tr>
<tr>
<td>name</td><td>学校名称</td></tr>
</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】

<a name="a1"></a>

###  》》获取班级列表 [Top](#top) 
 
    - URL：http://www.safphone.com:8081/bizServer/service/v2/school/classes
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    schoolId=6
<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>schoolId</td><td>学校对应的ID</td>
</tr>
</tbody>
</table>

### - URL样例
    http://www.safphone.com:8081/bizServer/service/v2/school/classes?schoolId=6

### - 请求响应数据格式
	{
	    "code": "200",
	    "list": [
	        {
	            "id": "1",
	            "name": "班级名称"
	        }
	    ]
	}
#### - 班级对象说明

<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>classId</td><td>班级ID</td></tr>
<tr>
<td>className</td><td>班级名称</td></tr>
</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】

<sup name="a2"></sup>

##  》》加入班级接口 [Top](#top)
 
    - URL：http://www.safphone.com:8081/bizServer/service/v2/school/classes/join
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>classId</td><td>班级ID</td><td> N </td><td></td>
</tr>
<tr>
<td>studentId</td><td>学生ID</td><td> N </td><td>学生对应的终端的ID</td>
</tr>
</tbody>
</table>

### - URL样例
    http://www.safphone.com:8081/bizServer/service/v2/school/classes/join

### - 参数格式
	  {
	    ,"classId":"100",
	    ,"studentId":"1234"
	  }

### - 请求响应数据格式
	{
	    "code":"200"
	    ,"message":""
	}


### - 错误描述
	
	请参考【统一描述：响应Code说明】

<sup name="a3"></sup>

##  》》查询成绩接口 [Top](#top)

    - URL：http://www.safphone.com:8081/bizServer/service/v2/parent/student/queryScore
    
    - 请求类型：GET
    
    - 其他说明：


### - 请求参数
<table>
<thead>
<th>参数 </th><th>参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>studentId</td><td>学生ID</td><td> N </td><td></td>
</tr>
<tr>
<td>-</td><td>-</td><td> - </td><td>-</td>
</tr>
</tbody>
</table>

### - 参数格式
    studentId=2234

<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>code</td><td> 响应码,见Code说明</td>
</tr>
<tr>
<td>list</td><td> 成绩列表集合，见**成绩对象**说明</td>
</tr>
</tbody>
</table>

### - 请求响应数据格式
	{
	    "code": "200",
	    "list": [
	        {
	            "studentName": "李雷",
	            "examineName": "数学期中考试",
				"teacherName": "李老师",
	            "createTime": "2016-05-18 09:00:00",
	            "score": "96.5"
	        }
	    ]
	}

#### - 成绩对象说明

<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>studentName</td><td>学生名称</td></tr>
<tr>
<td>examineName</td><td>考试名称</td></tr>
<tr>
<td>createTime</td><td>考试时间</td></tr>
<tr>
<td>teacherName</td><td>教师名称</td></tr>
<tr>
<td>score</td><td>成绩</td></tr>
</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】

 <sup name="a4"></sup>

##  》》查询考评接口 [Top](#top)
    - URL：http://www.safphone.com:8081/bizServer/service/v2/student/queryExamComment
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许空</th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>studentId</td><td>学生ID</td><td> N </td><td></td>
</tr>
</tbody>
</table>
### - 参数格式
    studentId=48753

### - URL样例
    http://www.safphone.com:8081/bizServer/service/v2/student/queryExamComment?studentId=48753

### - 请求响应数据格式
	{
	    "code": "200",
	    "list": [
	        {
	            "studentIdName": "李雷",
				"examinName":"期中考试",
	            "teacherName": "袁腾飞",
				"score":"70",
	            "comment": "学历努力，上课不睡觉",
	            "commentTime": "2016-05-18 09:00:00" //考评时间
	        },
	        {
	            "studentIdName": "李雷",
				"examinName":"期中考试",
	            "teacherName": "易中天",
				"score":"90",
	            "comment": "学历努力，上课不睡觉，爱体育锻炼",
	            "commentTime": "2016-05-18 09:00:00" //考评时间
	        }
	    ]
	}

<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>code</td><td> 响应码,见Code说明</td>
</tr>
<tr>
<td>list</td><td> 成绩列表集合，见**考评对象**说明</td>
</tr>
</tbody>
</table>

#### - 考评对象说明

<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>studentIdName</td><td>学生名称</td></tr>
<tr>
<td>examinName</td><td>考试名称</td></tr>
<tr>
<td>teacherName</td><td>教师名称</td></tr>
<tr>
<td>score</td><td>评分</td></tr>
<tr>
<td>comment</td><td>教师评语</td></tr>
<tr>
<td>commentTime</td><td>评价时间</td></tr>
</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】

 <sup name="a5"></sup>

##  》》查询考评详细接口 [Top](#top)

    - URL：http://www.safphone.com:8081/bizServer/service/v2/student/queryExamCommentDetail
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许空</th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>imei</td><td>学生ID（终端编号)</td><td> N </td><td>学生对应的终端编号</td>
</tr>
<tr>
<td>examinId</td><td>考试ID</td><td> Y </td><td>某一类考试对应的ID</td>
</tr>
</tbody>
</table>
### - 参数格式
    studentName=李雷&&page=1&pageSize=10&imei=135265354875

### - URL样例
    http://www.safphone.com:8081/bizServer/service/v2/student/queryExamCommentDetail?imei=135265354875&examinId=1

### - 请求响应数据格式
	{
	    "code": "200",
	    "list": [
	        {
	            "studentIdName": "李雷",
				"examinName":"期中考试",
	            "teacherName": "袁腾飞",
	            "comment": "学历努力，上课不睡觉",
	            "commentTime": "2016-05-18 09:00:00" //考评时间
	        },
	        {
	            "studentIdName": "李雷",
				"examinName":"期中考试",
	            "teacherName": "易中天",
	            "comment": "学历努力，上课不睡觉，爱体育锻炼",
	            "commentTime": "2016-05-18 09:00:00" //考评时间
	        }
	    ]
	}

<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>code</td><td> 响应码,见Code说明</td>
</tr>
<tr>
<td>list</td><td> 成绩列表集合，见**考评对象**说明</td>
</tr>
</tbody>
</table>

#### - 考评对象说明

<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>studentIdName</td><td>学生名称</td></tr>
<tr>
<td>examinName</td><td>考试名称</td></tr>
<tr>
<td>teacherName</td><td>教师名称</td></tr>
<tr>
<td>comment</td><td>教师评语</td></tr>
<tr>
<td>commentTime</td><td>评价时间</td></tr>
</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】

<sup name="a6"></sup>

##  》》查询通知接口  [Top](#top)

    - URL：http://www.safphone.com:8081/bizServer/service/v2/notice/list
    
    - 请求类型：GET
    
    - 其他说明：
    - 
### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许空</th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>studentId</td><td>学生ID</td><td> N </td><td></td>
</tr>
</tbody>
</table> 
   
### - 参数格式
    page=1&pageSize=10&studentId=4875
<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>code</td><td> 响应码,见Code说明</td>
</tr>
<tr>
<td>list</td><td> 消息列表集合，见**通知对象**说明</td>
</tr>
</tbody>
</table>

### - URL样例
    http://www.safphone.com:8081/bizServer/service/search/notice?page=1&pageSize=10&imei=135265354875

### - 请求响应数据格式
	{
	    "code": "200",
	    "list": [
	        {
	            "noticeId": "100",
	            "title": "下周放假",
	            "content": "下周停电了，放假了",
				"teacherName": "周老师",
	            "link": "http://www.safphone.com:8081/download/test.zip",
	            "noticeTime": "2016-07-26 09:00:00",
	            "read": 0 
	        },
	        {
	            "noticeId": "101",
	            "title": "家长会",
	            "content": "下下周家长会",
	            "teacherName": "周老师",
				"link": "http://www.safphone.com:8081/download/test.docx",
	            "noticeTime": "2016-07-21 09:00:00",
	            "read": 1 
	        }
	    ]
	}

#### - 通知对象说明

<table>
<thead>
<th>属性 </th><th> 属性名称</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>noticeId</td><td>通知ID</td><td></td></tr>
<tr>
<td>title</td><td>通知标题</td></tr>
<tr>
<td>content</td><td>通知内容</td><td></td></tr>
<tr>
<td>link</td><td>连接地址</td><td></td></tr>
<tr>
<td>teacherName</td><td>教师名称</td><td></td></tr>
<tr>
<td>noticeTime</td><td>发布时间</td><td></td></tr>
<tr>
<td>read</td><td>是否已读</td><td>1：已读，0：未读</td></tr>
</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】

<sup name="a7"></sup>

##  》》查询作业接口 [Top](#top)

    - URL：http://www.safphone.com:8081/bizServer/service/v2/homework/list
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    studentId=8&page=1&pageSize=10

<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>studentId</td><td> 学生ID</td><td>N</td><td></td>
</tr>
<tr>
<td>page</td><td>页码</td><td>Y</td><td>默认1</td>
</tr>
<tr>
<td>pageSize</td><td>每页显示条数</td><td>Y</td><td>默认500</td>
</tr>
</tbody>
</table>



### - URL样例
    http://www.safphone.com:8081/bizServer/service/v2/homework/list?studentId=8&page=1&pageSize=10

### - 请求响应数据格式
	{
	    "code": "200",
	    "list": [
	        {
	            "id": "100",
				"studentName":"磊磊",
				"teacherName":"张老师",
	            "title": "周一数学作业",
				"content":"作业内容",
	            "detailUrl": "http://www.safphone.com:8081/homework/100", //一张html页面，用webView显示
	            "arrangeTime": "2016-07-26 09:00:00",  //发布作业时间
				"status":"1"
	        }
	    ]
	}

<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>code</td><td> 响应码,见Code说明</td>
</tr>
<tr>
<td>list</td><td> 作业列表集合</td>
</tr>
</tbody>
</table>
### 作业对象
<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>id</td><td>作业ID</td></tr>
<tr>
<td>studentName</td><td>学生名称,如果学生名称为空的情况下返回imei</td></tr>
<tr>
<td>teacherName</td><td>教师名称</td></tr>
<tr>
<td>title</td><td>作业标题</td></tr>
<tr>
<td>content</td><td>作业内容</td></tr>
<tr>
<td>detailUrl</td><td>作业详情URL</td></tr>
<tr>
<td>arrangeTime</td><td>作业发布时间</td></tr>
<tr>
<td>status</td><td>已读状态，0：未读，1：已读</td></tr>
</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】

<sup name="markHomeworkAsRead"></sup>

##  》》标记作业为已读 [Top](#top)

    - URL：http://www.safphone.com:8081/bizServer/service/v2/homework/mark
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>id</td><td> 作业ID</td><td>N</td><td></td>
</tr>

</tbody>
</table>



### - URL样例
    http://www.safphone.com:8081/bizServer/service/v2/homework/mark?id=1000

### - 请求响应数据格式
	{
	    "code": "200",
	    "message": ""
	}


### - 错误描述
	
	请参考【统一描述：响应Code说明】

<sup name="a8"></sup>

##  》》注册接口  [Top](#top)
    - URL：http://www.safphone.com:8081/bizServer/service/v2/parent/register
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>phone</td><td>手机号</td><td> N </td><td></td>
</tr>
<tr>
  <td>password</td><td>密码</td><td> N </td><td>-</td>
</tr>
<tr>
  <td>verifyCode</td><td>短信验证码</td><td> N </td><td>通过手机短信验证码接口获取</td>
</tr>
</tbody>
</table>

### - 参数格式
  {
      "phone": "18899881188",
      "password":"123456",
      "verifyCode": "8866"
  }


### - 请求响应数据格式
  {
    "code":"200"
	"accessToken":"ABCDERGDSWF213214",
    ,"message":"注册成功"
  }

<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>code</td><td>响应码</td><td> N </td><td></td>
</tr>
<tr>
  <td>accessToken</td><td>请求访问Token</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】

<sup name="a9"></sup>

##  》》发送手机短信验证码  [Top](#top)

    - URL：http://www.safphone.com:8081/bizServer/service/v2/sms/sendCode
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>phone</td><td>手机号</td><td> N </td><td></td>
</tr>
<tr>
<td>type</td><td>发送类型</td><td> N </td><td>家长注册：1,找回密码：2 </td>
</tr>
</tbody>
</table>

### - 参数格式
	  {
	      "phone": "18899881188",
	      "type", 1
	  }

### - 请求响应数据格式
	  {
	    "code":"200"
	    ,"message":""
	  }

### - 错误描述
	
	请参考【统一描述：响应Code说明】

<sup name="a10"></sup>

##  》》密码找回接口  [Top](#top)

    - URL：http://www.safphone.com:8081/bizServer/service/v2/parent/renewPassword
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>phone</td><td>手机号</td><td> N </td><td></td>
</tr>
<tr>
<td>verifyCode</td><td>短信验证码</td><td> N </td><td></td>
</tr>
<tr>
<td>newPassword</td><td>新密码</td><td> N </td><td></td>
</tr>

</tbody>
</table>

### - 参数格式
	  {
	      "phone": "18899881188",
	      "verifyCode", "8899",
	      "newPassword":"888888"
	  }

### - 请求响应数据格式
	  {
	    "code":"200"
	    ,"message":""
	  }

### - 错误描述
	
	请参考【统一描述：响应Code说明】

<sup name="a11"></sup>
##  》》登录 [Top](#top)

    - URL：http://www.safphone.com:8081/bizServer/service/v2/parent/login
    - 
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8
    - 其他说明：
    	1. 登陆成功后，客户端需缓存accessToken,
    	2. 当客户端存在accessToken时，优先使用accessToken进行登陆（此时需将accessToken放于header中)
    	3. 如果使用accessToken登录失败，再使用手机号和密码登陆

### - 请求参数

### - 使用accessToken登陆
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>loginType</td><td>登陆方式</td><td> N </td><td> 固定值：1</td>
</tr>
<tr>
<td>accessToken</td><td>客户端缓存的accessToken</td><td> N </td><td>置于请求header中</td>
</tr>
</tbody>
</table>

### - 使用手机号和密码登陆
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>loginType</td><td>登陆方式</td><td> N </td><td> 固定值：0</td>
</tr>
<tr>
<td>phone</td><td>手机号</td><td> N </td><td></td>
</tr>
<tr>
<td>password</td><td>密码</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - 参数格式
	//使用token登陆
	  {
	      "loginType":"1",
	  }

	//使用手机号+密码登陆
	  {
	      "loginType":"0",
		  "phone":"13888888888",
		  "password":"123456",
	  }

### - 请求响应数据格式

	  {
	    "code":"200"
	    ,"message":"重新获取token"
	    ,"accessToken":"12312321312sdfsdfdsfds",//客户端每次登陆成功需缓存一下，有可能更新;后续所有请求以该token为准
	  }

### - 错误描述
	
	请参考【统一描述：响应Code说明】

<sup name="a12"></sup>

##  》》绑定学生机  [Top](#top)
    - URL：http://www.safphone.com:8081/bizServer/service/v2/parent/bindChild
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>phone</td><td>学生机号码</td><td> N </td><td>注：非家长手机号</td>
</tr>
</tbody>
</table>


### - 参数格式
	  {
	      "phone", "18899881188"
	  }

### - 请求响应数据格式
	  {
	    "code":"200"
	    ,"message":""
	    ,"imei":"123123213213213"   //学生机的imei，可以保存起来
	  }

### - 错误描述
	
	请参考【统一描述：响应Code说明】


<sup name="getChildList"></sup>
##  》》获取已绑定学生列表接口 [Top](#top)

    - URL：http://www.safphone.com:8081/bizServer/service/v2/parent/childList
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>-</td><td>-</td><td> - </td><td>-</td>
</tr>
</tbody>
</table>


### - 请求响应数据格式
	{
	    "code": "200",
	    "list": [
	        {
	            "id": "432456",
	            "imei": "43567890765432",
	            "studentName": "小张"
	        }
	    ]
	}

<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>code</td><td> 响应码,见Code说明</td>
</tr>
<tr>
<td>list</td><td> 消息列表集合，见**学生对象**说明</td>
</tr>
</tbody>
</table>

###学生对象
<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>id</td><td>学生ID</td></tr>
<tr>
<td>studentName</td><td>学生名称,如果学生名称为空的情况下返回imei</td></tr>
<tr>
<td>imei</td><td>终端编号</td></tr>

</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】