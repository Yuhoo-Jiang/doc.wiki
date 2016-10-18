## 文档说明
    - 版本：2.8
    - 更新说明：
        - 20161018-版本2.8:
	        - 【获取学生列表】接口返回结果增加血缘信息，详见接口描述；
        - 20161014-版本2.7:
	        - 新增【设置血缘关系】接口
        - 20161006-版本2.6:
	        - [家长登陆接口] 返回结果**增加**返回已绑定学生信息（学生ID、学生机IMEI）
	        - [加入班级接口] 返回结果**增加**学生机IMEI和学生ID信息
        - 20160928-版本2.5:
	        - 新增[获取环信好友] 接口
        - 20160927-版本2.4:
	        - [查询作业接口] [查询通知接口]增加科目属性
	        - [查询考评接口] 增加“学生”号返回
        - 20160924-版本2.3:
	        - [查询考评接口] 增加studentId
        - 20160911-版本2.3:
	        - 旧版[考勤列表接口]
		        - 增加status查询参数
		        - 返回结果增加status属性
			- 新增[标记考勤记录为已读]接口
			- 新增【标记所有考勤记录为已读】接口
			- 旧版[获取未读消息总数]
				- 返回新增checkinCount属性（表示未读考勤记录总数)
        - 20160910-版本2.1:
	        - [登录接口]增加showpayment返回值
	        - [密码找回接口]取消token验证
        - 201600908-版本2.0:
	        - 增加客户端注销接口
	        - 【查询通知接口】增加type字段
	        - 统一说明【消息类型说明】增加类型：作业通知(9)
        - 201600831-版本1.9:
	        - 家长注册增加姓名字段
	        - 统一说明增加【消息类型说明】：教师通知（7）考勤通知（8）
        - 201600830-版本1.8:
	        - 新增【密码修改接口】
	        - 学生机绑定数据限制，最多4个
        - 201600829-版本1.7:
	        - 【获取学生机列表】增加serverdate、expiredstatus、phonenumber、alias返回值
        - 201600827-版本1.6:
	        - 学生加入班级时判断重名情况（详见接口描述）
        - 201600827-版本1.5:
        	-  新增【解除学生机绑定关系】接口
        - 201600825-版本1.4: 
	        - [绑定学生机接口]增加nickname参数
	        - 新增[设置学生机别名]接口
	        - 【家长注册】成功后调用环信注册接口
	        - 安卓版本检测接口增加更新内容描述（releaseNote）
        - 201600824-版本1.3: 调整[绑定学生机接口]、新增[获取已绑定学生机列表接口]、调整【加入班级接口】
        - 201600819-版本1.2: 增加考评相关接口
        - 201600818-版本1.1: 增加通知相关接口
        - 201600813-版本1.0: 初始版本


<sup name="top"></sup>

## 目录

### 家长
- [注册接口](#a8) 
- [登录接口](#a11)
- [绑定学生机接口](#a12)
- [设置学生机别名](#setClientNickname)
- [获取学生机列表接口](#getClientList)
- [解除学生机绑定关系](#unbindStudentClient)
- [获取学生列表](#getChildList)  
- [密码修改接口](#changePassword)
- [密码找回接口](#a10)
- [APP端报活接口(**未启用**)](#clientAlive)
- [获取环信好友](#getFriends)
- [设置血缘关系接口](#setSlibship)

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

### 考评
- [查询考评接口](#a4)
- [查询考评详细接口](#a5)

### 通知
- [推送通知接口 - 教师版调用](#pushNotice)
- [查询通知接口](#a6)
- [标记通知为已读](#markNoticeStatus)

### 旧版接口
- [安卓版本检测](#checkVersion)
- [客户端注销接口](#clientLogout)
- [考勤列表接口](#checkinLogList)
- [标记考勤记录为已读](#readCheckinLog)
- [标记**所有**考勤记录为已读](#readAllCheckinLog)
- [获取未读消息总数](#getUnreadCnt)


## 
       
##  统一定义说明
       
### - 请求header参数

	- accessToken：
		- 登陆接口（使用token登录除外)、注册接口、短信发送接口、密码找回接口不需要传入accessToken
		- 其他接口调用时需将accessToken置于请header中，后面不再特殊说明。。 
	- 
### - 推送消息类型说明

	type属性定义：离开安全区（1）进入安全区（2）sos（3）低电量（4）到校通知（5）关机通知（6）教师通知（7）考勤通知（8）作业通知(9)
 	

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
<tr>
<td>502 </td><td> 表示数据存在重复，需客户端选择</td>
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
	    - 按学生姓名和学号匹配，匹配成功直接加入班级并建立家长与学生的关系
	    - 在未输入学号的情况下，会出现重名的情况；此时返回code为502，同时返回重名学生列表供选择
    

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
<td>studentName</td><td>学生姓名</td><td> N </td><td></td>
</tr>
<tr>
<td>studentNo</td><td>学生学号</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - 参数格式
	  {
	    "classId":"100"
	    ,"studentName":"yuhoo"
		,"studentNo":"88888888"
	  }

### - 请求响应数据格式
	{
	    "code":"200"
		,"studentId":"123456"
		,"imei":"88833828323231"
	    ,"message":""
	}

### - 存在重名时响应数据格式
	{
	    "code":"502"
	    ,"list":[
			{
			    "id":"100"
			    ,"studentName":"yuhoo" //学生姓名
				,"studentNo":"88888888" //学号
			  }
		]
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
<td>studentId</td><td>学生ID</td><td> Y </td><td></td>
</tr>
</tbody>
</table>
### - 参数格式
    studentId=48753

### - URL样例
    http://www.safphone.com:8081/bizServer/service/v2/student/queryExamComment?studentId=48753

### - 请求响应数据格式
	{
	    "code":"200",
	    "list":[
	        {
	            "avgScore":"4.1",
	            "content":"考试不及格",
	            "createTime":"2016-07-15 13:02:08",
	            "id":"1000",
	            "imei":"131754000571730",
	            "photo":"",
	            "studentId":"424796",
				"studentNo":"0000000000",
	            "studentName":"131754000571730",
	            "teacherName":"Zhang"
	        },
	    "message":"",
	    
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
<td>id</td><td>考评ID</td></tr>
<tr>
<td>studentName</td><td>学生名称</td></tr>
<tr>
<td>teacherName</td><td>教师名称</td></tr>
<tr>
<td>avgScore</td><td>平均评分</td></tr>
<tr>
<td>content</td><td>教师评语</td></tr>
<tr>
<td>photo</td><td>学生头像地址</td></tr>
<tr>
<td>studentId</td><td>学生ID</td></tr>
<tr>
<td>studentNo</td><td>学生号</td></tr>

<tr>
<td>createTime</td><td>考评时间</td></tr>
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
<td>evaluationId</td><td>考评ID</td><td> N </td><td></td>
</tr>
</tbody>
</table>
### - 参数格式
    evaluationId=1000

### - URL样例
    http://www.safphone.com:8081/bizServer/service/v2/student/queryExamCommentDetail?evaluationId=1000

### - 请求响应数据格式
	{
	    "code":"200",
	    "content":"考试不及格",
	    "createTime":"2016-07-15 13:02:08",
	    "details":[
	        {
	            "itemName":"品德",
	            "score":"5"
	        },
	        {
	            "itemName":"体育",
	            "score":"4.8"
	        }
	    ],
	    "studentName":"131754000571730",
	    "teacherName":"Zhang"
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
<td>list</td><td> 成绩列表集合，见**考评详情对象**说明</td>
</tr>
</tbody>
</table>

#### - 考评详情对象说明

<table>
<thead>
<th>属性 </th><th> 属性名称</th><th>说明</th>
</thead>
<tbody>
<tr>
<td>studentName</td><td>学生名称</td><td></td></tr>
<tr>
<td>content</td><td>教师评语</td><td></td></tr>
<tr>
<td>teacherName</td><td>教师名称</td><td></td></tr>
<tr>
<td>createTime</td><td>考评时间</td><td></td></tr>
<tr>
<td>details</td><td>各项考评详细</td><td>数组：包含各项考评名称、评分</td></tr>
</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】


<sup name="pushNotice"></sup>

##  》》推送通知-教师版调用  [Top](#top)

    - URL：http://www.safphone.com:8081/bizServer/service/v2/notice/send
    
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
<td>id</td><td>通知ID</td><td> N </td><td>多个id前用逗号分隔，如：1000,1001,1002</td>
</tr>
</tbody>
</table> 

### - 请求响应数据格式
	{
	    "code": "200",
	    "message": ""
	}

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
<tr>
<td>stauts</td><td>是否已读</td><td> Y </td><td>不传或-1表示查询所有状态，0：查询未读，1：查询已读</td>
</tr>
</tbody>
</table> 
   
### - 参数格式
    ?studentId=4875&status=0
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
	    "code":"200",
	    "list":[
	        {
	            "content":"aaaaa",
	            "createTime":"2016-07-15 13:02:08",
	            "fileUrl":"http://www.safphone.com:8081/homework/fsdf",
	            "id":"1000",
	            "imei":"131754000571730",
	            "imgUrl":"http://www.safphone.com:8081/homework/fdsf",
	            "status":1,
	            "studentId":"424796",
	            "studentName":"1730",
	            "teacherId":"1000",
	            "teacherName":"Zhang",
				"teacherSpeciality":"数学",
	            "title":"aaaaa",
				"type":1
	        }
	    ],
	    "message":"",
	    "totalCount":1
	}

#### - 通知对象说明

<table>
<thead>
<th>属性 </th><th> 属性名称</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>id</td><td>通知ID</td><td></td></tr>
<tr>
<td>title</td><td>通知标题</td><td></td></tr>
<tr>
<td>content</td><td>通知内容</td><td></td></tr>
<tr>
<td>studentId</td><td>学生ID</td><td></td></tr>
<tr>
<td>studentName</td><td>学生名称</td><td></td></tr>
<tr>
<td>teacherId</td><td>教师ID</td><td></td></tr>
<tr>
<td>teacherName</td><td>教师名称</td><td></td></tr>
<tr>
<td>teacherSpeciality</td><td>科目</td><td></td></tr>
<tr>
<td>imei</td><td>学生机终端号</td><td></td></tr>
<tr>
<td>imgUrl</td><td>图片地址</td><td>空或http地址</td></tr>
<tr>
<td>fileUrl</td><td>文件地址</td><td>空或http地址</td></tr>
<tr>
<td>status</td><td>是否已读</td><td>1：已读，0：未读</td></tr>
<tr>
<td>type</td><td>通知类型</td><td>1消息通知,2表示作业</td></tr>
<tr>
<td>createTime</td><td>通知发布时间</td><td></td></tr>

</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】

<sup name="markNoticeStatus"></sup>

##  》》标记通知为已读  [Top](#top)

    - URL：http://www.safphone.com:8081/bizServer/service/v2/notice/updateStatus
    
    - 请求类型：POST
    - 
    - Content-Type:application/json;charset=utf-8
    
    - 其他说明：
    - 
### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许空</th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>ids</td><td>通知ID集合</td><td> N </td><td>数组</td>
</tr>
</tbody>
</table> 
   
### - 参数格式
	{
		ids:['1000','1001']
	｝

### - 请求响应数据格式
	{
	    "code": "200",
	    "message":""
	}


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
				"teacherSpeciality":"数学",
	            "title": "周一数学作业",
				"content":"作业内容",
	            "detailUrl": "http://www.safphone.com:8081/homework/100", //多个地址间用逗号‘,’分隔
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
<td>teacherSpeciality</td><td>科目</td></tr>
<tr>
<td>title</td><td>作业标题</td></tr>
<tr>
<td>content</td><td>作业内容</td></tr>
<tr>
<td>detailUrl</td><td>作业详情URL,多个地址间用逗号‘,’分隔</td></tr>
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
<td>name</td><td>家长姓名</td><td> Y </td><td></td>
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
		  "name":"周星星",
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
	      "type": 1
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

<sup name="changePassword"></sup>

##  》》密码修改接口  [Top](#top)

    - URL：http://www.safphone.com:8081/bizServer/service/v2/parent/changePassword
    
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
<td>password</td><td>原始密码</td><td> N </td><td></td>
</tr>
<tr>
<td>newPassword</td><td>新密码</td><td> N </td><td></td>
</tr>

</tbody>
</table>

### - 参数格式
	  {
	      "password", "8899",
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
		,"showpayment":1
		,"studentList":[//已绑定学生列表
			"id":443562//学生ID
			,"imei":"888374658293856" //学生机IMEI
		]
	  }

### - 错误描述
	
	请参考【统一描述：响应Code说明】

<sup name="a12"></sup>

##  》》绑定学生机  [Top](#top)
    - URL：http://www.safphone.com:8081/bizServer/service/v2/parent/bindChildClient
    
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
<td>imei</td><td>学生机终端编号</td><td> N </td><td>IMEI</td>
</tr>
<tr>
<td>nickname</td><td>学生机别名</td><td> Y </td><td>可选</td>
</tr>
</tbody>
</table>


### - 参数格式
	  {
	      "imei", "18899881188"
		  ,"nickname":"yuhoo"
	  }

### - 请求响应数据格式
	  {
	    "code":"200",
	    "list":[
	        {
	            "imei":"861234567899003",
	            "studentId":"424741",
	            "nickname":"9003"
	        }
	    ],
	    "message":"",
	    "totalCount":0
	}
###List集合对象说明
<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>studentId</td><td>学生ID</td></tr>
<tr>
<td>nickname</td><td>学生机别名</td></tr>
<tr>
<td>imei</td><td>终端编号</td></tr>

</tbody>
</table>


### - 错误描述
	
	请参考【统一描述：响应Code说明】


<sup name="unbindStudentClient"></sup>

##  》》解除学生机绑定关系  [Top](#top)
    - URL：http://www.safphone.com:8081/bizServer/service/v2/parent/unbindChildClient
    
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
<td>imei</td><td>学生机终端编号</td><td> N </td><td>IMEI</td>
</tr>
</tbody>
</table>


### - 参数格式
	  {
	      "imei", "18899881188"
	  }

### - 请求响应数据格式
	  {
	    "code":"200",
	    "list":[
	        {
	            "imei":"861234567899003",
	            "studentId":"424741",
	            "nickname":"9003"
	        }
	    ],
	    "message":"",
	    "totalCount":0
	}
###List集合对象说明
<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>studentId</td><td>学生ID</td></tr>
<tr>
<td>nickname</td><td>学生机别名</td></tr>
<tr>
<td>imei</td><td>终端编号</td></tr>

</tbody>
</table>


### - 错误描述
	
	请参考【统一描述：响应Code说明】

<sup name="setClientNickname"></sup>

##  》》设置学生机别名  [Top](#top)
    - URL：http://www.safphone.com:8081/bizServer/service/v2/parent/setClientNickname
    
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
<td>imei</td><td>学生机终端编号</td><td> N </td><td>IMEI</td>
</tr>
<tr>
<td>nickname</td><td>学生机别名</td><td> Y </td><td>可选</td>
</tr>
</tbody>
</table>


### - 参数格式
	  {
	      "imei", "18899881188"
		  ,"nickname":"yuhoo"
	  }

### - 请求响应数据格式
	  {
	    "code":"200",
	    "list":[
	        {
	            "imei":"861234567899003",
	            "studentId":"424741",
	            "nickname":"9003"
	        }
	    ],
	    "message":"",
	    "totalCount":0
	}
###List集合对象说明
<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>studentId</td><td>学生ID</td></tr>
<tr>
<td>nickname</td><td>学生机别名</td></tr>
<tr>
<td>imei</td><td>终端编号</td></tr>

</tbody>
</table>


### - 错误描述
	
	请参考【统一描述：响应Code说明】

<sup name="getClientList"></sup>
##  》》获取学生机列表接口 [Top](#top)

    - URL：http://www.safphone.com:8081/bizServer/service/v2/parent/getClientList
    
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
	    "code":"200",
	    "list":[
	        {
	            "alias":"",
	            "expiredstatus":-1,
	            "imei":"863879020005784",
	            "nickname":"",
	            "parentId":"1000",
	            "phonenumber":"13812345678",
	            "serverdate":"",
	            "studentId":"516188",
	            "username":"5784"
	        }
	    ],
	    "message":"",
	    "totalCount":0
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
<td>list</td><td> 消息列表集合，见**集合对象**说明</td>
</tr>
</tbody>
</table>

###List集合对象说明
<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>studentId</td><td>学生ID</td></tr>
<tr>
<td>nickname</td><td>学生机别名</td></tr>
<tr>
<td>alias</td><td>同nickname，用于兼容旧版程序</td></tr>
<tr>
<td>phonenumber</td><td>学生手机号</td></tr>
<tr>
<td>serverdate</td><td>服务到期时间，可能为空</td></tr>
<tr>
<td>expiredstatus</td><td>
	1：未到期</br>
	0：离服务到期时间小于等于7天，app端须提醒用户</br>
	-1：服务已过期，app端需提交用户缴费，并跳转至缴费界面
</td></tr>
<tr>
<td>username</td><td>旧版本的登录用户名</td></tr>

<tr>
<td>imei</td><td>终端编号</td></tr>

</tbody>
</table>

### - 错误描述
	
	请参考【统一描述：响应Code说明】


<sup name="getChildList"></sup>
##  》》获取学生列表 [Top](#top)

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
	            "studentName": "小张",
				"sibship": "1",//爸爸(1)妈妈(2)爷爷(3)奶奶(4)外公(5)外婆(6)其他(20)
				"sibshipText": "爸爸" //显示时可直接使用此属性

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


<sup name="checkVersion"></sup>

##  》》安卓版本检测 [Top](#top)
    
	- URL：http://www.safphone.com:8081/bizServer/service/common/checkVersion
    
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
    http://www.safphone.com:8081/bizServer/service/common/checkVersion
  
  
### - 请求响应数据格式
	{
	    "code":"200",
	    "downloadUrl":"http://127.0.0.1:8080/download/4.apk",
	    "releaseNote":"<B>更新内容</B>",
	    "version":"4"
	}

<sup name="clientLogout"></sup>

##  》》客户端注销接口 [Top](#top)

    - URL：http://120.76.43.225:8081/bizServer/service/client/logout
    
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


<sup name="checkinLogList"></sup>

##  》》考勤记录查询接口 [Top](#top)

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
<td>pageSize</td><td> 每页显示数</td><td> Y </td><td> 允许空,默认500条</td>
</tr>
<tr><td>imei</td><td> 终端号</td><td> N </td><td> 当前查询的终端号</td>
</tr>
<tr><td>status</td><td>读状态</td><td> Y </td><td> 0-未读，1-已读</td>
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
	            "type": "0",
				"status":1
	        }, 
	        {
	            "id": "1005", 
	            "imei": "869876543210010", 
	            "time": "2001-01-02 11:31:11", 
	            "type": "1",
				"status":0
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


<sup name="readCheckinLog"></sup>

##  》》标记考勤记录为已读 [Top](#top)

    - URL：http://120.76.43.225:8081/bizServer/service/user/checkin/read
    
    - 请求类型：GET
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>id</td><td>考勤记录ID</td><td>N</td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/user/checkin/read?id=10012
  
  
### - 请求响应数据格式
	{
		"code":"200"
		,"message":""
	}


<sup name="readAllCheckinLog"></sup>

##  》》标记所有考勤记录为已读 [Top](#top)

    - URL：http://120.76.43.225:8081/bizServer/service/user/checkin/readAll
    
    - 请求类型：GET
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>imei</td><td>终端IMEI</td><td>N</td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/checkin/readAll?imei=869884020021967
  
  
### - 请求响应数据格式
	{
		"code":"200"
		,"message":""
	}


<sup name="getUnreadCnt"></sup>

##  》》获取终端未阅读消息总数 [Top](#top)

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
	{
		"code":"200"
		,"count":8 //原系统消息未读数量
		,"checkinCount":1 //考勤数据未读数量
		,"message":""
	}

#### - 返回对象说明

<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>count</td><td>原系统消息未读数量</td></tr>
<tr>
<td>checkinCount</td><td> 考勤数据未读数量</td></tr>

</tbody>
</table>



<sup name="clientAlive"></sup>

##  》》APP端报活接口 [Top](#top)

    - URL：http://120.76.43.225:8081/bizServer/service/client/alive
    
    - 请求类型：GET
    
    - 其他说明： 
	    - 客户端需每【30秒】调用一次本接口；以告知服务端该用户处于活动状态。
	    - 超过【1分钟】未报活服务器将销毁凭证；
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>accessToken</td><td>访问凭证</td><td> Y</td><td>置于header中</td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/client/alive  
  
### - 请求响应数据格式
	{
		"code":"200"
		,"message":""
	}




<sup name="getFriends"></sup>

##  》》获取环信好友 [Top](#top)

    - URL：http://120.76.43.225:8081/bizServer/service/v2/parent/get/friends
    
    - 请求类型：GET
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>accessToken</td><td>认证标识</td><td> N</td><td>置于Header中</td>
</tr>

</tbody>
</table>

### - URL样例

    http://120.76.43.225:8081/bizServer/service/v2/parent/get/friends?phone=135265354876&page=1&pageSize=10
  
  
### - 请求响应数据格式
	{
		"code":"200"
		,"list":[
			{
				"teacherId":"1380"
				,"phone":"18166465622"
				,"name":"\u77f3\u5e06"
				,"sex":"1"
				,"avatar":null
				,"subject":"\u5386\u53f2"
			}
		]
		,"message":""
	}



#### - List对象说明

<table>
<thead>
<th>属性 </th><th> 属性名称</th>
</thead>
<tbody>
<tr>
<td>teacherId</td><td>教师ID</td></tr>
<tr><td>phone</td><td>教师联系电话</td></tr>
<tr><td>name</td><td>教师姓名</td></tr>
<tr><td>sex</td><td>性别：1-男，2-女</td></tr>
<tr><td>avatr</td><td></td></tr>
<tr><td>subject</td><td>教学科目</td></tr>
</tbody>
</table>



<sup name="setSlibship"></sup>

##  》》设置血缘关系接口 [Top](#top)

    - URL：http://120.76.43.225:8081/bizServer/service/v2/parent/setSlibship
    
    - 请求类型：POST

	- Content-Type:application/json;charset=utf-8
    
    - 其他说明：
	    
		-- accessToken需放置于Header中
    

### - 请求参数

<table>
<thead>
<th>参数</th> <th>参数名称</th> <th>允许为空</th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>studentId</td><td>学生ID</td><td> N </td><td></td>
</tr>
<tr>
<td>sibship</td><td>血缘关系</td><td> N </td><td>枚举定义：爸爸(1)妈妈(2)爷爷(3)奶奶(4)外公(5)外婆(6)其他(20)</td>
</tr>
<tr>
<td>sibshipName</td><td>血缘关系</td><td> N </td><td>sibship为【其他(20)】 时，客户端自定义关系</td>
</tr>
</table>
### - 参数格式
    {
		"studentId":"1150"
		,"sibship":"1"
		,"sibshipName":""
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
