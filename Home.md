
**智能印章接口文档**


**简介**：<p>--注：登录后将token 添加到Headers 的 Authorization发起其他请求--用户未登录请求其他接口会返回401{    &quot;status&quot;: 401,    &quot;msg&quot;: &quot;用户未登录&quot;,    &quot;data&quot;: null}</p>


**HOST**:localhost:39002


**联系人**:


**Version**:1.0

**接口路径**：/v2/api-docs


# 印章管理

## 新增印章


**接口描述**:


**接口地址**:`/manager/seal`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"id": 0,
	"name": "",
	"type": 0,
	"sealStatus": 0,
	"sealInformation": "",
	"dscp": "",
	"logo": "",
	"createTime": "",
	"createBy": "",
	"updateTime": "",
	"updateBy": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|sealVO| sealVO  | body | true |印章信息  | 印章信息   |

**schema属性说明**



**印章信息**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | body | false |integer(int32)  |    |
|name| 印章名称  | body | true |string  |    |
|type| 印章类型 0-财务章 1-合同章  | body | true |integer(int32)  |    |
|sealStatus| 印章状态 0-空闲 1-已用  | body | false |integer(int32)  |    |
|sealInformation| 章面信息  | body | false |string  |    |
|dscp| 详细说明  | body | false |string  |    |
|logo| 章面图片  | body | false |string  |    |
|createTime| 创建时间  | body | false |string(date-time)  |    |
|createBy| 创建人  | body | false |string  |    |
|updateTime| 更新时间  | body | false |string(date-time)  |    |
|updateBy| 更新人  | body | false |string  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 修改印章


**接口描述**:


**接口地址**:`/manager/seal`


**请求方式**：`PUT`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"id": 0,
	"name": "",
	"type": 0,
	"sealStatus": 0,
	"sealInformation": "",
	"dscp": "",
	"logo": "",
	"createTime": "",
	"createBy": "",
	"updateTime": "",
	"updateBy": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|sealVO| sealVO  | body | true |印章信息  | 印章信息   |

**schema属性说明**



**印章信息**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | body | false |integer(int32)  |    |
|name| 印章名称  | body | true |string  |    |
|type| 印章类型 0-财务章 1-合同章  | body | true |integer(int32)  |    |
|sealStatus| 印章状态 0-空闲 1-已用  | body | false |integer(int32)  |    |
|sealInformation| 章面信息  | body | false |string  |    |
|dscp| 详细说明  | body | false |string  |    |
|logo| 章面图片  | body | false |string  |    |
|createTime| 创建时间  | body | false |string(date-time)  |    |
|createBy| 创建人  | body | false |string  |    |
|updateTime| 更新时间  | body | false |string(date-time)  |    |
|updateBy| 更新人  | body | false |string  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 印章列表


**接口描述**:


**接口地址**:`/manager/seal/list`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"pageNum": 1,
	"searchStr": "",
	"pageSize": 10,
	"sealStatus": 0
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|queryVO| queryVO  | body | true |印章列表请求参数  | 印章列表请求参数   |

**schema属性说明**



**印章列表请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|pageNum| 页码  | body | false |integer(int32)  |    |
|searchStr| 模糊查询关键字  | body | false |string  |    |
|pageSize| 单页数量  | body | false |integer(int32)  |    |
|sealStatus| 印章状态  | body | false |integer(int32)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"total": 0,
		"list": [
			{
				"id": 0,
				"name": "",
				"type": 0,
				"sealStatus": 0,
				"sealInformation": "",
				"dscp": "",
				"logo": "",
				"createTime": "",
				"createBy": "",
				"updateTime": "",
				"updateBy": ""
			}
		],
		"pageNum": 0,
		"pageSize": 0,
		"pages": 0,
		"size": 0
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |页面数据«List«印章信息»»  | 页面数据«List«印章信息»»   |



**schema属性说明**




**页面数据«List«印章信息»»**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|total | 总记录数   |integer(int64)  |    |
|list |    |array  | 印章信息   |
|pageNum | 第几页   |integer(int32)  |    |
|pageSize | 每页记录数   |integer(int32)  |    |
|pages | 总页数   |integer(int32)  |    |
|size | 当前页的数量   |integer(int32)  |    |

**印章信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|name | 印章名称   |string  |    |
|type | 印章类型 0-财务章 1-合同章   |integer(int32)  |    |
|sealStatus | 印章状态 0-空闲 1-已用   |integer(int32)  |    |
|sealInformation | 章面信息   |string  |    |
|dscp | 详细说明   |string  |    |
|logo | 章面图片   |string  |    |
|createTime | 创建时间   |string(date-time)  |    |
|createBy | 创建人   |string  |    |
|updateTime | 更新时间   |string(date-time)  |    |
|updateBy | 更新人   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«页面数据«List«印章信息»»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 删除印章


**接口描述**:


**接口地址**:`/manager/seal/{id}`


**请求方式**：`DELETE`


**consumes**:``


**produces**:`["*/*"]`



**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | path | true |integer  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 204 | No Content  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
# 审批管理
## 审批通过


**接口描述**:


**接口地址**:`/manager/approvalRecord/pass`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"userId": 0,
	"applyInfoId": 0
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|approvalVO| approvalVO  | body | true |审批操作VO  | 审批操作VO   |

**schema属性说明**



**审批操作VO**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|userId| 审批用户id  | body | true |integer(int32)  |    |
|applyInfoId| 申请id  | body | true |integer(int32)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 通过审批列表


**接口描述**:


**接口地址**:`/manager/approvalRecord/passList`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"pageNum": 1,
	"searchStr": "",
	"pageSize": 10,
	"userId": 0,
	"startTime": "",
	"endTime": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|queryVO| queryVO  | body | true |申请列表请求参数  | 申请列表请求参数   |

**schema属性说明**



**申请列表请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|pageNum| 页码  | body | false |integer(int32)  |    |
|searchStr| 模糊查询关键字  | body | false |string  |    |
|pageSize| 单页数量  | body | false |integer(int32)  |    |
|userId| 审批用户id  | body | false |integer(int32)  |    |
|startTime| 开始时间  | body | false |string(date-time)  |    |
|endTime| 结束时间  | body | false |string(date-time)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"total": 0,
		"list": [
			{
				"id": 0,
				"applyInfoId": 0,
				"userId": 0,
				"useDate": "yyyy-MM-dd HH:mm:ss",
				"address": "",
				"fileName": "",
				"applyCount": 0,
				"approvalType": 0,
				"approveUserList": [],
				"createTime": "",
				"createBy": "",
				"updateTime": "",
				"updateBy": ""
			}
		],
		"pageNum": 0,
		"pageSize": 0,
		"pages": 0,
		"size": 0
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |页面数据«List«申请信息»»  | 页面数据«List«申请信息»»   |



**schema属性说明**




**页面数据«List«申请信息»»**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|total | 总记录数   |integer(int64)  |    |
|list |    |array  | 申请信息   |
|pageNum | 第几页   |integer(int32)  |    |
|pageSize | 每页记录数   |integer(int32)  |    |
|pages | 总页数   |integer(int32)  |    |
|size | 当前页的数量   |integer(int32)  |    |

**申请信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|applyInfoId | 申请信息id   |integer(int32)  |    |
|userId | 申请用户id   |integer(int32)  |    |
|useDate | 用印时间   |string(date-time)  |    |
|address | 用印地址   |string  |    |
|fileName | 文件名称   |string  |    |
|applyCount | 申请次数   |integer(int32)  |    |
|approvalType | 审批模式 0-会签 1-或签 2-逐级审批   |integer(int32)  |    |
|approveUserList | 审批人员列表(当审批模式为会签/或签时必传)   |array  |    |
|createTime | 创建时间   |string(date-time)  |    |
|createBy | 创建人   |string  |    |
|updateTime | 更新时间   |string(date-time)  |    |
|updateBy | 更新人   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«页面数据«List«申请信息»»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 审批拒绝


**接口描述**:


**接口地址**:`/manager/approvalRecord/refuse`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"userId": 0,
	"applyInfoId": 0
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|approvalVO| approvalVO  | body | true |审批操作VO  | 审批操作VO   |

**schema属性说明**



**审批操作VO**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|userId| 审批用户id  | body | true |integer(int32)  |    |
|applyInfoId| 申请id  | body | true |integer(int32)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 未通过审批列表


**接口描述**:


**接口地址**:`/manager/approvalRecord/refuseList`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"pageNum": 1,
	"searchStr": "",
	"pageSize": 10,
	"userId": 0,
	"startTime": "",
	"endTime": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|queryVO| queryVO  | body | true |申请列表请求参数  | 申请列表请求参数   |

**schema属性说明**



**申请列表请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|pageNum| 页码  | body | false |integer(int32)  |    |
|searchStr| 模糊查询关键字  | body | false |string  |    |
|pageSize| 单页数量  | body | false |integer(int32)  |    |
|userId| 审批用户id  | body | false |integer(int32)  |    |
|startTime| 开始时间  | body | false |string(date-time)  |    |
|endTime| 结束时间  | body | false |string(date-time)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"total": 0,
		"list": [
			{
				"id": 0,
				"applyInfoId": 0,
				"userId": 0,
				"useDate": "yyyy-MM-dd HH:mm:ss",
				"address": "",
				"fileName": "",
				"applyCount": 0,
				"approvalType": 0,
				"approveUserList": [],
				"createTime": "",
				"createBy": "",
				"updateTime": "",
				"updateBy": ""
			}
		],
		"pageNum": 0,
		"pageSize": 0,
		"pages": 0,
		"size": 0
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |页面数据«List«申请信息»»  | 页面数据«List«申请信息»»   |



**schema属性说明**




**页面数据«List«申请信息»»**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|total | 总记录数   |integer(int64)  |    |
|list |    |array  | 申请信息   |
|pageNum | 第几页   |integer(int32)  |    |
|pageSize | 每页记录数   |integer(int32)  |    |
|pages | 总页数   |integer(int32)  |    |
|size | 当前页的数量   |integer(int32)  |    |

**申请信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|applyInfoId | 申请信息id   |integer(int32)  |    |
|userId | 申请用户id   |integer(int32)  |    |
|useDate | 用印时间   |string(date-time)  |    |
|address | 用印地址   |string  |    |
|fileName | 文件名称   |string  |    |
|applyCount | 申请次数   |integer(int32)  |    |
|approvalType | 审批模式 0-会签 1-或签 2-逐级审批   |integer(int32)  |    |
|approveUserList | 审批人员列表(当审批模式为会签/或签时必传)   |array  |    |
|createTime | 创建时间   |string(date-time)  |    |
|createBy | 创建人   |string  |    |
|updateTime | 更新时间   |string(date-time)  |    |
|updateBy | 更新人   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«页面数据«List«申请信息»»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 待审批列表


**接口描述**:


**接口地址**:`/manager/approvalRecord/unApprovedList`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"pageNum": 1,
	"searchStr": "",
	"pageSize": 10,
	"userId": 0,
	"startTime": "",
	"endTime": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|queryVO| queryVO  | body | true |申请列表请求参数  | 申请列表请求参数   |

**schema属性说明**



**申请列表请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|pageNum| 页码  | body | false |integer(int32)  |    |
|searchStr| 模糊查询关键字  | body | false |string  |    |
|pageSize| 单页数量  | body | false |integer(int32)  |    |
|userId| 审批用户id  | body | false |integer(int32)  |    |
|startTime| 开始时间  | body | false |string(date-time)  |    |
|endTime| 结束时间  | body | false |string(date-time)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"total": 0,
		"list": [
			{
				"id": 0,
				"applyInfoId": 0,
				"userId": 0,
				"useDate": "yyyy-MM-dd HH:mm:ss",
				"address": "",
				"fileName": "",
				"applyCount": 0,
				"approvalType": 0,
				"approveUserList": [],
				"createTime": "",
				"createBy": "",
				"updateTime": "",
				"updateBy": ""
			}
		],
		"pageNum": 0,
		"pageSize": 0,
		"pages": 0,
		"size": 0
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |页面数据«List«申请信息»»  | 页面数据«List«申请信息»»   |



**schema属性说明**




**页面数据«List«申请信息»»**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|total | 总记录数   |integer(int64)  |    |
|list |    |array  | 申请信息   |
|pageNum | 第几页   |integer(int32)  |    |
|pageSize | 每页记录数   |integer(int32)  |    |
|pages | 总页数   |integer(int32)  |    |
|size | 当前页的数量   |integer(int32)  |    |

**申请信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|applyInfoId | 申请信息id   |integer(int32)  |    |
|userId | 申请用户id   |integer(int32)  |    |
|useDate | 用印时间   |string(date-time)  |    |
|address | 用印地址   |string  |    |
|fileName | 文件名称   |string  |    |
|applyCount | 申请次数   |integer(int32)  |    |
|approvalType | 审批模式 0-会签 1-或签 2-逐级审批   |integer(int32)  |    |
|approveUserList | 审批人员列表(当审批模式为会签/或签时必传)   |array  |    |
|createTime | 创建时间   |string(date-time)  |    |
|createBy | 创建人   |string  |    |
|updateTime | 更新时间   |string(date-time)  |    |
|updateBy | 更新人   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«页面数据«List«申请信息»»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
# 思格特-http接口

## 4.1便携机访问服务器地址获取参数


**接口描述**:


**接口地址**:`/signet-api/signet/machineParamsv2/{deviceId}`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`



**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|deviceId| deviceId  | path | true |string  |    |

**响应示例**:

```json
{
	"code": 0,
	"errorMsg": "",
	"data": {}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|code|   |integer(int32)  | integer(int32)   |
|errorMsg|   |string  |    |
|data|   |4.1便携机访问服务器地址获取参数  | 4.1便携机访问服务器地址获取参数   |



**schema属性说明**




**4.1便携机访问服务器地址获取参数**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |SigResponse«4.1便携机访问服务器地址获取参数»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 4.15便携机ping服务器(此接口不加密)


**接口描述**:


**接口地址**:`/signet-api/signet/ping`


**请求方式**：`GET`


**consumes**:``


**produces**:`["*/*"]`



**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|iccid| iccid  | query | false |string  |    |
|mac| mac  | query | false |string  |    |
|networkType| networkType  | query | false |string  |    |

**响应示例**:

```json

```

**响应参数**:


暂无





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 4.16便携机获取安全配置文件下载地址(此接口不加密)


**接口描述**:


**接口地址**:`/signet-api/signet/security/config`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"mac": "",
	"version": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|query| query  | body | true |便携机获取安全配置文件下载地址请求参数  | 便携机获取安全配置文件下载地址请求参数   |

**schema属性说明**



**便携机获取安全配置文件下载地址请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|mac| 设备mac地址  | body | false |string  |    |
|version| 固件版本号  | body | false |string  |    |

**响应示例**:

```json
{
	"code": 0,
	"errorMsg": "",
	"data": [
		{
			"url": "",
			"isUpdate": 0,
			"isEnable": 0,
			"type": ""
		}
	]
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|code|   |integer(int32)  | integer(int32)   |
|errorMsg|   |string  |    |
|data|   |array  | 安全配置文件下载地址   |



**schema属性说明**




**安全配置文件下载地址**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|url | id   |string  |    |
|isUpdate | //1是开启，0是关闭   |integer(int32)  |    |
|isEnable | //1是开启，0是关闭   |integer(int32)  |    |
|type | 类型   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |SigResponse«List«安全配置文件下载地址»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 4.21设备访问服务器获取当前时间


**接口描述**:


**接口地址**:`/signet-api/signet/sysparam/currentdate`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`



**请求参数**：
暂无



**响应示例**:

```json
{
	"code": 0,
	"errorMsg": "",
	"data": {}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|code|   |integer(int32)  | integer(int32)   |
|errorMsg|   |string  |    |
|data|   |object  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |SigResponse«Map«string,string»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
# 思格特-mqtt接口

## 服务器发送<获取状态>指令给设备


**接口描述**:


**接口地址**:`/mqtt/getDeviceStatus`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`



**请求参数**：
暂无



**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 测试发布消息


**接口描述**:


**接口地址**:`/mqtt/pub`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`



**请求参数**：
暂无



**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
# 指纹管理

## 新增指纹


**接口描述**:


**接口地址**:`/manager/fingers`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"id": 0,
	"userId": 0,
	"userName": "",
	"deviceId": 0,
	"deviceName": "",
	"createTime": "",
	"createBy": "",
	"updateTime": "",
	"updateBy": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|fingersVO| fingersVO  | body | true |指纹信息  | 指纹信息   |

**schema属性说明**



**指纹信息**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | body | false |integer(int32)  |    |
|userId| 用户id  | body | true |integer(int32)  |    |
|userName| 用户名称  | body | false |string  |    |
|deviceId| 部门名称  | body | true |integer(int32)  |    |
|deviceName| 设备名称  | body | false |string  |    |
|createTime| 创建时间  | body | false |string(date-time)  |    |
|createBy| 创建人  | body | false |string  |    |
|updateTime| 更新时间  | body | false |string(date-time)  |    |
|updateBy| 更新人  | body | false |string  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 指纹列表


**接口描述**:


**接口地址**:`/manager/fingers/list`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"pageNum": 1,
	"searchStr": "",
	"pageSize": 10
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|queryVO| queryVO  | body | true |指纹列表请求参数  | 指纹列表请求参数   |

**schema属性说明**



**指纹列表请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|pageNum| 页码  | body | false |integer(int32)  |    |
|searchStr| 模糊查询关键字  | body | false |string  |    |
|pageSize| 单页数量  | body | false |integer(int32)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"total": 0,
		"list": [
			{
				"id": 0,
				"userId": 0,
				"userName": "",
				"deviceId": 0,
				"deviceName": "",
				"createTime": "",
				"createBy": "",
				"updateTime": "",
				"updateBy": ""
			}
		],
		"pageNum": 0,
		"pageSize": 0,
		"pages": 0,
		"size": 0
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |页面数据«List«指纹信息»»  | 页面数据«List«指纹信息»»   |



**schema属性说明**




**页面数据«List«指纹信息»»**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|total | 总记录数   |integer(int64)  |    |
|list |    |array  | 指纹信息   |
|pageNum | 第几页   |integer(int32)  |    |
|pageSize | 每页记录数   |integer(int32)  |    |
|pages | 总页数   |integer(int32)  |    |
|size | 当前页的数量   |integer(int32)  |    |

**指纹信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|userId | 用户id   |integer(int32)  |    |
|userName | 用户名称   |string  |    |
|deviceId | 部门名称   |integer(int32)  |    |
|deviceName | 设备名称   |string  |    |
|createTime | 创建时间   |string(date-time)  |    |
|createBy | 创建人   |string  |    |
|updateTime | 更新时间   |string(date-time)  |    |
|updateBy | 更新人   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«页面数据«List«指纹信息»»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 删除指纹


**接口描述**:


**接口地址**:`/manager/fingers/{id}`


**请求方式**：`DELETE`


**consumes**:``


**produces**:`["*/*"]`



**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | path | true |integer  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 204 | No Content  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
# 操作日志

## 操作日志列表


**接口描述**:


**接口地址**:`/manager/operationLog/list`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"pageNum": 1,
	"searchStr": "",
	"operationDate": "",
	"pageSize": 10
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|queryVO| queryVO  | body | true |操作日志列表请求参数  | 操作日志列表请求参数   |

**schema属性说明**



**操作日志列表请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|pageNum| 页码  | body | false |integer(int32)  |    |
|searchStr| 模糊查询关键字  | body | false |string  |    |
|operationDate| 操作日期  | body | false |string(date-time)  |    |
|pageSize| 单页数量  | body | false |integer(int32)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"total": 0,
		"list": [
			{
				"id": 0,
				"userId": 0,
				"userName": "",
				"menuId": 0,
				"menuName": "",
				"dataTable": "",
				"dataId": 0,
				"content": "",
				"operationTime": ""
			}
		],
		"pageNum": 0,
		"pageSize": 0,
		"pages": 0,
		"size": 0
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |页面数据«List«操作日志信息»»  | 页面数据«List«操作日志信息»»   |



**schema属性说明**




**页面数据«List«操作日志信息»»**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|total | 总记录数   |integer(int64)  |    |
|list |    |array  | 操作日志信息   |
|pageNum | 第几页   |integer(int32)  |    |
|pageSize | 每页记录数   |integer(int32)  |    |
|pages | 总页数   |integer(int32)  |    |
|size | 当前页的数量   |integer(int32)  |    |

**操作日志信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|userId | 用户id   |integer(int32)  |    |
|userName | 用户名称   |string  |    |
|menuId | 菜单id   |integer(int32)  |    |
|menuName | 菜单名称   |string  |    |
|dataTable | 操作数据表   |string  |    |
|dataId | 操作数据id   |integer(int32)  |    |
|content | 操作内容   |string  |    |
|operationTime | 操作时间   |string(date-time)  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«页面数据«List«操作日志信息»»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
# 权限管理

## 分配权限


**接口描述**:


**接口地址**:`/manager/authManager/distributeAuthority`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"userType": 0,
	"menuIds": [
		1,
		2
	]
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|queryVO| queryVO  | body | true |权限管理请求参数  | 权限管理请求参数   |

**schema属性说明**



**权限管理请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|userType| 用户类型 0-超管用户,1-级职级,2-二级职级  | body | true |integer(int32)  |    |
|menuIds| 菜单列表  | body | false |array  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 权限列表


**接口描述**:


**接口地址**:`/manager/authManager/list`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`



**请求参数**：
暂无



**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"total": 0,
		"list": [
			{
				"id": 0,
				"userType": 0,
				"userTypeName": "",
				"menuList": [
					{
						"id": 0,
						"path": "",
						"name": "",
						"platformType": 0,
						"parentId": 0,
						"isSelected": 0,
						"children": [
							{
								"id": 0,
								"path": "",
								"name": "",
								"platformType": 0,
								"parentId": 0,
								"isSelected": 0,
								"children": [
									{}
								]
							}
						]
					}
				],
				"createTime": "",
				"createBy": "",
				"updateTime": "",
				"updateBy": ""
			}
		],
		"pageNum": 0,
		"pageSize": 0,
		"pages": 0,
		"size": 0
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |页面数据«List«All»»  | 页面数据«List«All»»   |



**schema属性说明**




**页面数据«List«All»»**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|total | 总记录数   |integer(int64)  |    |
|list |    |array  | All   |
|pageNum | 第几页   |integer(int32)  |    |
|pageSize | 每页记录数   |integer(int32)  |    |
|pages | 总页数   |integer(int32)  |    |
|size | 当前页的数量   |integer(int32)  |    |

**All**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|userType | 用户类型 0-超管用户,1-级职级,2-二级职级   |integer(int32)  |    |
|userTypeName | 用户类型名称   |string  |    |
|menuList | 菜单   |array  | 菜单   |
|createTime | 创建时间   |string(date-time)  |    |
|createBy | 创建人   |string  |    |
|updateTime | 更新时间   |string(date-time)  |    |
|updateBy | 更新人   |string  |    |

**菜单**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|path | 路径   |string  |    |
|name | 菜单名称   |string  |    |
|platformType | 平台类型 0-管理系统 1-手机web端   |integer(int32)  |    |
|parentId | 父节点id   |integer(int32)  |    |
|isSelected | 是否有权限 0:是，1否   |integer(int32)  |    |
|children | 子节点   |array  | 菜单   |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«页面数据«List«All»»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
# 用印历史

## 用印历史列表


**接口描述**:


**接口地址**:`/manager/sealUseHistory/list`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"pageNum": 1,
	"searchStr": "",
	"pageSize": 10,
	"startTime": "",
	"endTime": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|queryVO| queryVO  | body | true |用印历史列表请求参数  | 用印历史列表请求参数   |

**schema属性说明**



**用印历史列表请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|pageNum| 页码  | body | false |integer(int32)  |    |
|searchStr| 模糊查询关键字  | body | false |string  |    |
|pageSize| 单页数量  | body | false |integer(int32)  |    |
|startTime| 开始时间  | body | false |string(date-time)  |    |
|endTime| 结束时间  | body | false |string(date-time)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"total": 0,
		"list": [
			{
				"id": 0,
				"applyInfoId": 0,
				"userId": 0,
				"useDate": "yyyy-MM-dd HH:mm:ss",
				"address": "",
				"fileName": "",
				"applyCount": 0,
				"approvalType": 0,
				"approveUserList": [],
				"createTime": "",
				"createBy": "",
				"updateTime": "",
				"updateBy": ""
			}
		],
		"pageNum": 0,
		"pageSize": 0,
		"pages": 0,
		"size": 0
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |页面数据«List«申请信息»»  | 页面数据«List«申请信息»»   |



**schema属性说明**




**页面数据«List«申请信息»»**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|total | 总记录数   |integer(int64)  |    |
|list |    |array  | 申请信息   |
|pageNum | 第几页   |integer(int32)  |    |
|pageSize | 每页记录数   |integer(int32)  |    |
|pages | 总页数   |integer(int32)  |    |
|size | 当前页的数量   |integer(int32)  |    |

**申请信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|applyInfoId | 申请信息id   |integer(int32)  |    |
|userId | 申请用户id   |integer(int32)  |    |
|useDate | 用印时间   |string(date-time)  |    |
|address | 用印地址   |string  |    |
|fileName | 文件名称   |string  |    |
|applyCount | 申请次数   |integer(int32)  |    |
|approvalType | 审批模式 0-会签 1-或签 2-逐级审批   |integer(int32)  |    |
|approveUserList | 审批人员列表(当审批模式为会签/或签时必传)   |array  |    |
|createTime | 创建时间   |string(date-time)  |    |
|createBy | 创建人   |string  |    |
|updateTime | 更新时间   |string(date-time)  |    |
|updateBy | 更新人   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«页面数据«List«申请信息»»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
# 用印申请

## 新增用印申请


**接口描述**:


**接口地址**:`/manager/applyInfo`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"id": 0,
	"applyInfoId": 0,
	"userId": 0,
	"useDate": "yyyy-MM-dd HH:mm:ss",
	"address": "",
	"fileName": "",
	"applyCount": 0,
	"approvalType": 0,
	"approveUserList": [],
	"createTime": "",
	"createBy": "",
	"updateTime": "",
	"updateBy": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|applyInfoVO| applyInfoVO  | body | true |申请信息  | 申请信息   |

**schema属性说明**



**申请信息**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | body | false |integer(int32)  |    |
|applyInfoId| 申请信息id  | body | false |integer(int32)  |    |
|userId| 申请用户id  | body | false |integer(int32)  |    |
|useDate| 用印时间  | body | false |string(date-time)  |    |
|address| 用印地址  | body | false |string  |    |
|fileName| 文件名称  | body | false |string  |    |
|applyCount| 申请次数  | body | false |integer(int32)  |    |
|approvalType| 审批模式 0-会签 1-或签 2-逐级审批  | body | true |integer(int32)  |    |
|approveUserList| 审批人员列表(当审批模式为会签/或签时必传)  | body | false |array  |    |
|createTime| 创建时间  | body | false |string(date-time)  |    |
|createBy| 创建人  | body | false |string  |    |
|updateTime| 更新时间  | body | false |string(date-time)  |    |
|updateBy| 更新人  | body | false |string  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 修改用印申请


**接口描述**:


**接口地址**:`/manager/applyInfo`


**请求方式**：`PUT`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"id": 0,
	"applyInfoId": 0,
	"userId": 0,
	"useDate": "yyyy-MM-dd HH:mm:ss",
	"address": "",
	"fileName": "",
	"applyCount": 0,
	"approvalType": 0,
	"approveUserList": [],
	"createTime": "",
	"createBy": "",
	"updateTime": "",
	"updateBy": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|applyInfoVO| applyInfoVO  | body | true |申请信息  | 申请信息   |

**schema属性说明**



**申请信息**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | body | false |integer(int32)  |    |
|applyInfoId| 申请信息id  | body | false |integer(int32)  |    |
|userId| 申请用户id  | body | false |integer(int32)  |    |
|useDate| 用印时间  | body | false |string(date-time)  |    |
|address| 用印地址  | body | false |string  |    |
|fileName| 文件名称  | body | false |string  |    |
|applyCount| 申请次数  | body | false |integer(int32)  |    |
|approvalType| 审批模式 0-会签 1-或签 2-逐级审批  | body | true |integer(int32)  |    |
|approveUserList| 审批人员列表(当审批模式为会签/或签时必传)  | body | false |array  |    |
|createTime| 创建时间  | body | false |string(date-time)  |    |
|createBy| 创建人  | body | false |string  |    |
|updateTime| 更新时间  | body | false |string(date-time)  |    |
|updateBy| 更新人  | body | false |string  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 用印申请列表


**接口描述**:


**接口地址**:`/manager/applyInfo/list`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"pageNum": 1,
	"searchStr": "",
	"pageSize": 10,
	"userId": 0,
	"startTime": "",
	"endTime": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|queryVO| queryVO  | body | true |申请列表请求参数  | 申请列表请求参数   |

**schema属性说明**



**申请列表请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|pageNum| 页码  | body | false |integer(int32)  |    |
|searchStr| 模糊查询关键字  | body | false |string  |    |
|pageSize| 单页数量  | body | false |integer(int32)  |    |
|userId| 审批用户id  | body | false |integer(int32)  |    |
|startTime| 开始时间  | body | false |string(date-time)  |    |
|endTime| 结束时间  | body | false |string(date-time)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"total": 0,
		"list": [
			{
				"id": 0,
				"applyInfoId": 0,
				"userId": 0,
				"useDate": "yyyy-MM-dd HH:mm:ss",
				"address": "",
				"fileName": "",
				"applyCount": 0,
				"approvalType": 0,
				"approveUserList": [],
				"createTime": "",
				"createBy": "",
				"updateTime": "",
				"updateBy": ""
			}
		],
		"pageNum": 0,
		"pageSize": 0,
		"pages": 0,
		"size": 0
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |页面数据«List«申请信息»»  | 页面数据«List«申请信息»»   |



**schema属性说明**




**页面数据«List«申请信息»»**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|total | 总记录数   |integer(int64)  |    |
|list |    |array  | 申请信息   |
|pageNum | 第几页   |integer(int32)  |    |
|pageSize | 每页记录数   |integer(int32)  |    |
|pages | 总页数   |integer(int32)  |    |
|size | 当前页的数量   |integer(int32)  |    |

**申请信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|applyInfoId | 申请信息id   |integer(int32)  |    |
|userId | 申请用户id   |integer(int32)  |    |
|useDate | 用印时间   |string(date-time)  |    |
|address | 用印地址   |string  |    |
|fileName | 文件名称   |string  |    |
|applyCount | 申请次数   |integer(int32)  |    |
|approvalType | 审批模式 0-会签 1-或签 2-逐级审批   |integer(int32)  |    |
|approveUserList | 审批人员列表(当审批模式为会签/或签时必传)   |array  |    |
|createTime | 创建时间   |string(date-time)  |    |
|createBy | 创建人   |string  |    |
|updateTime | 更新时间   |string(date-time)  |    |
|updateBy | 更新人   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«页面数据«List«申请信息»»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
# 用户管理

## 新增用户


**接口描述**:


**接口地址**:`/manager/user`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"id": 0,
	"phone": "",
	"userName": "",
	"deptId": 1,
	"deptName": "",
	"rankType": 1,
	"rankName": "",
	"postName": "",
	"profilePicture": "",
	"email": "",
	"menuList": [
		{
			"id": 0,
			"path": "",
			"name": "",
			"platformType": 0,
			"parentId": 0,
			"isSelected": 0,
			"children": [
				{
					"id": 0,
					"path": "",
					"name": "",
					"platformType": 0,
					"parentId": 0,
					"isSelected": 0,
					"children": [
						{}
					]
				}
			]
		}
	],
	"createTime": "",
	"createBy": "",
	"updateTime": "",
	"updateBy": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|userBaseVO| userBaseVO  | body | true |用户信息  | 用户信息   |

**schema属性说明**



**用户信息**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | body | false |integer(int32)  |    |
|phone| 手机号  | body | true |string  |    |
|userName| 用户名称  | body | true |string  |    |
|deptId| 部门id  | body | true |integer(int32)  |    |
|deptName| 部门名称  | body | false |string  |    |
|rankType| 职级 1-级职级,2-二级职级（除超管用户外必填）  | body | false |integer(int32)  |    |
|rankName| 职级名称  | body | false |string  |    |
|postName| 岗位名称  | body | false |string  |    |
|profilePicture| 头像  | body | false |string  |    |
|email| 电子邮箱  | body | false |string  |    |
|menuList| 菜单  | body | false |array  | 菜单   |
|createTime| 创建时间  | body | false |string(date-time)  |    |
|createBy| 创建人  | body | false |string  |    |
|updateTime| 更新时间  | body | false |string(date-time)  |    |
|updateBy| 更新人  | body | false |string  |    |

**菜单**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | body | false |integer(int32)  |    |
|path| 路径  | body | false |string  |    |
|name| 菜单名称  | body | false |string  |    |
|platformType| 平台类型 0-管理系统 1-手机web端  | body | false |integer(int32)  |    |
|parentId| 父节点id  | body | false |integer(int32)  |    |
|isSelected| 是否有权限 0:是，1否  | body | false |integer(int32)  |    |
|children| 子节点  | body | false |array  | 菜单   |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 更新用户


**接口描述**:


**接口地址**:`/manager/user`


**请求方式**：`PUT`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"id": 0,
	"phone": "",
	"userName": "",
	"deptId": 1,
	"deptName": "",
	"rankType": 1,
	"rankName": "",
	"postName": "",
	"profilePicture": "",
	"email": "",
	"menuList": [
		{
			"id": 0,
			"path": "",
			"name": "",
			"platformType": 0,
			"parentId": 0,
			"isSelected": 0,
			"children": [
				{
					"id": 0,
					"path": "",
					"name": "",
					"platformType": 0,
					"parentId": 0,
					"isSelected": 0,
					"children": [
						{}
					]
				}
			]
		}
	],
	"createTime": "",
	"createBy": "",
	"updateTime": "",
	"updateBy": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|userBaseVO| userBaseVO  | body | true |用户信息  | 用户信息   |

**schema属性说明**



**用户信息**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | body | false |integer(int32)  |    |
|phone| 手机号  | body | true |string  |    |
|userName| 用户名称  | body | true |string  |    |
|deptId| 部门id  | body | true |integer(int32)  |    |
|deptName| 部门名称  | body | false |string  |    |
|rankType| 职级 1-级职级,2-二级职级（除超管用户外必填）  | body | false |integer(int32)  |    |
|rankName| 职级名称  | body | false |string  |    |
|postName| 岗位名称  | body | false |string  |    |
|profilePicture| 头像  | body | false |string  |    |
|email| 电子邮箱  | body | false |string  |    |
|menuList| 菜单  | body | false |array  | 菜单   |
|createTime| 创建时间  | body | false |string(date-time)  |    |
|createBy| 创建人  | body | false |string  |    |
|updateTime| 更新时间  | body | false |string(date-time)  |    |
|updateBy| 更新人  | body | false |string  |    |

**菜单**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | body | false |integer(int32)  |    |
|path| 路径  | body | false |string  |    |
|name| 菜单名称  | body | false |string  |    |
|platformType| 平台类型 0-管理系统 1-手机web端  | body | false |integer(int32)  |    |
|parentId| 父节点id  | body | false |integer(int32)  |    |
|isSelected| 是否有权限 0:是，1否  | body | false |integer(int32)  |    |
|children| 子节点  | body | false |array  | 菜单   |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 用户列表


**接口描述**:


**接口地址**:`/manager/user/list`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"pageNum": 1,
	"searchStr": "",
	"deptId": 0,
	"pageSize": 10
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|queryVO| queryVO  | body | true |用户列表请求参数  | 用户列表请求参数   |

**schema属性说明**



**用户列表请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|pageNum| 页码  | body | false |integer(int32)  |    |
|searchStr| 模糊查询关键字:手机号和用户名  | body | false |string  |    |
|deptId| 部门id  | body | false |integer(int32)  |    |
|pageSize| 单页数量  | body | false |integer(int32)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"total": 0,
		"list": [
			{
				"id": 0,
				"phone": "",
				"userName": "",
				"deptId": 1,
				"deptName": "",
				"rankType": 1,
				"rankName": "",
				"postName": "",
				"profilePicture": "",
				"email": "",
				"menuList": [
					{
						"id": 0,
						"path": "",
						"name": "",
						"platformType": 0,
						"parentId": 0,
						"isSelected": 0,
						"children": [
							{
								"id": 0,
								"path": "",
								"name": "",
								"platformType": 0,
								"parentId": 0,
								"isSelected": 0,
								"children": [
									{}
								]
							}
						]
					}
				],
				"createTime": "",
				"createBy": "",
				"updateTime": "",
				"updateBy": ""
			}
		],
		"pageNum": 0,
		"pageSize": 0,
		"pages": 0,
		"size": 0
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |页面数据«List«用户信息»»  | 页面数据«List«用户信息»»   |



**schema属性说明**




**页面数据«List«用户信息»»**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|total | 总记录数   |integer(int64)  |    |
|list |    |array  | 用户信息   |
|pageNum | 第几页   |integer(int32)  |    |
|pageSize | 每页记录数   |integer(int32)  |    |
|pages | 总页数   |integer(int32)  |    |
|size | 当前页的数量   |integer(int32)  |    |

**用户信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|phone | 手机号   |string  |    |
|userName | 用户名称   |string  |    |
|deptId | 部门id   |integer(int32)  |    |
|deptName | 部门名称   |string  |    |
|rankType | 职级 1-级职级,2-二级职级（除超管用户外必填）   |integer(int32)  |    |
|rankName | 职级名称   |string  |    |
|postName | 岗位名称   |string  |    |
|profilePicture | 头像   |string  |    |
|email | 电子邮箱   |string  |    |
|menuList | 菜单   |array  | 菜单   |
|createTime | 创建时间   |string(date-time)  |    |
|createBy | 创建人   |string  |    |
|updateTime | 更新时间   |string(date-time)  |    |
|updateBy | 更新人   |string  |    |

**菜单**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|path | 路径   |string  |    |
|name | 菜单名称   |string  |    |
|platformType | 平台类型 0-管理系统 1-手机web端   |integer(int32)  |    |
|parentId | 父节点id   |integer(int32)  |    |
|isSelected | 是否有权限 0:是，1否   |integer(int32)  |    |
|children | 子节点   |array  | 菜单   |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«页面数据«List«用户信息»»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 用户登录


**接口描述**:


**接口地址**:`/manager/user/login`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"phone": "",
	"password": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|queryVO| queryVO  | body | true |用户登陆请求参数  | 用户登陆请求参数   |

**schema属性说明**



**用户登陆请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|phone| 手机号  | body | true |string  |    |
|password| 密码  | body | true |string  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"id": "",
		"token": ""
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |token信息  | token信息   |



**schema属性说明**




**token信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | 用户id   |string  |    |
|token | token令牌   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«token信息»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 用户菜单


**接口描述**:


**接口地址**:`/manager/user/menus`


**请求方式**：`GET`


**consumes**:``


**produces**:`["*/*"]`



**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|用户id| userId  | query | true |integer  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": [
		{
			"id": 0,
			"path": "",
			"name": "",
			"platformType": 0,
			"parentId": 0,
			"isSelected": 0,
			"children": [
				{
					"id": 0,
					"path": "",
					"name": "",
					"platformType": 0,
					"parentId": 0,
					"isSelected": 0,
					"children": [
						{}
					]
				}
			]
		}
	]
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |array  | 菜单   |



**schema属性说明**




**菜单**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|path | 路径   |string  |    |
|name | 菜单名称   |string  |    |
|platformType | 平台类型 0-管理系统 1-手机web端   |integer(int32)  |    |
|parentId | 父节点id   |integer(int32)  |    |
|isSelected | 是否有权限 0:是，1否   |integer(int32)  |    |
|children | 子节点   |array  | 菜单   |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«List«菜单»»|
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 修改密码


**接口描述**:


**接口地址**:`/manager/user/password/byPassword`


**请求方式**：`PUT`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"userId": 0,
	"oldPassword": "",
	"newPassword": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|queryVO| queryVO  | body | true |修改密码请求参数  | 修改密码请求参数   |

**schema属性说明**



**修改密码请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|userId| 用户id  | body | true |integer(int32)  |    |
|oldPassword| 旧密码  | body | true |string  |    |
|newPassword| 新密码  | body | true |string  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 重置密码


**接口描述**:


**接口地址**:`/manager/user/resetPassword`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"userId": 0
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|resetPasswordVO| resetPasswordVO  | body | true |重置密码请求参数  | 重置密码请求参数   |

**schema属性说明**



**重置密码请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|userId| 用户id  | body | true |integer(int32)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 退出登录


**接口描述**:


**接口地址**:`/manager/user/signOut`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`



**请求参数**：
暂无



**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 上传头像


**接口描述**:


**接口地址**:`/manager/user/uploadProfile`


**请求方式**：`POST`


**consumes**:`["multipart/form-data"]`


**produces**:`["*/*"]`



**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|profilePicture| 图片信息，限jpg、jpeg、png  | formData | true |file  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"url": ""
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |头像信息  | 头像信息   |



**schema属性说明**




**头像信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|url | 头像路径   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«头像信息»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 获取用户


**接口描述**:


**接口地址**:`/manager/user/user/byToken`


**请求方式**：`GET`


**consumes**:``


**produces**:`["*/*"]`



**请求参数**：
暂无



**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"id": 0,
		"phone": "",
		"userName": "",
		"deptId": 1,
		"deptName": "",
		"rankType": 1,
		"rankName": "",
		"postName": "",
		"profilePicture": "",
		"email": "",
		"menuList": [
			{
				"id": 0,
				"path": "",
				"name": "",
				"platformType": 0,
				"parentId": 0,
				"isSelected": 0,
				"children": [
					{
						"id": 0,
						"path": "",
						"name": "",
						"platformType": 0,
						"parentId": 0,
						"isSelected": 0,
						"children": [
							{}
						]
					}
				]
			}
		],
		"createTime": "",
		"createBy": "",
		"updateTime": "",
		"updateBy": ""
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |用户信息  | 用户信息   |



**schema属性说明**




**用户信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|phone | 手机号   |string  |    |
|userName | 用户名称   |string  |    |
|deptId | 部门id   |integer(int32)  |    |
|deptName | 部门名称   |string  |    |
|rankType | 职级 1-级职级,2-二级职级（除超管用户外必填）   |integer(int32)  |    |
|rankName | 职级名称   |string  |    |
|postName | 岗位名称   |string  |    |
|profilePicture | 头像   |string  |    |
|email | 电子邮箱   |string  |    |
|menuList | 菜单   |array  | 菜单   |
|createTime | 创建时间   |string(date-time)  |    |
|createBy | 创建人   |string  |    |
|updateTime | 更新时间   |string(date-time)  |    |
|updateBy | 更新人   |string  |    |

**菜单**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|path | 路径   |string  |    |
|name | 菜单名称   |string  |    |
|platformType | 平台类型 0-管理系统 1-手机web端   |integer(int32)  |    |
|parentId | 父节点id   |integer(int32)  |    |
|isSelected | 是否有权限 0:是，1否   |integer(int32)  |    |
|children | 子节点   |array  | 菜单   |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«用户信息»|
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 删除用户


**接口描述**:


**接口地址**:`/manager/user/{id}`


**请求方式**：`DELETE`


**consumes**:``


**produces**:`["*/*"]`



**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| 用户id  | path | true |integer  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 204 | No Content  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
# 统计面板

## 折线图：用印申请走势


**接口描述**:


**接口地址**:`/manager/statisticsPanel/applyInfo`


**请求方式**：`GET`


**consumes**:``


**produces**:`["*/*"]`



**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|dateType| 日期类型 0-近30天 1-半年 2一年  | query | true |integer  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": [
		{
			"date": "",
			"count": 0
		}
	]
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |array  | 折线图：用印申请走势   |



**schema属性说明**




**折线图：用印申请走势**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|date | 日期：某天   |string  |    |
|count | 数量   |integer(int32)  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«List«折线图：用印申请走势»»|
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 柱状图：每月审批通过数/未通过数


**接口描述**:


**接口地址**:`/manager/statisticsPanel/approvalInfo`


**请求方式**：`GET`


**consumes**:``


**produces**:`["*/*"]`



**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|dateType| 日期类型 0-近一年 1-截止上月  | query | false |integer  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": [
		{
			"month": "",
			"passCount": 0,
			"refuseCount": 0
		}
	]
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |array  | 柱状图：用印申请走势   |



**schema属性说明**




**柱状图：用印申请走势**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|month | 月份   |string  |    |
|passCount | 通过数   |integer(int32)  |    |
|refuseCount | 未通过数   |integer(int32)  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«List«柱状图：用印申请走势»»|
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 饼状图：不同印章的使用情况


**接口描述**:


**接口地址**:`/manager/statisticsPanel/sealUseInfo`


**请求方式**：`GET`


**consumes**:``


**produces**:`["*/*"]`



**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|日期类型 0-近一年 1-截止上月| dateType  | query | false |integer  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": [
		{
			"name": "",
			"count": ""
		}
	]
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |array  | 饼状图：不同印章的使用情况   |



**schema属性说明**




**饼状图：不同印章的使用情况**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|name | 印章类型   |string  |    |
|count | 使用次数   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«List«饼状图：不同印章的使用情况»»|
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 热力图：热力地图展示印章使用的位置信息热力图


**接口描述**:


**接口地址**:`/manager/statisticsPanel/useAddressInfo`


**请求方式**：`GET`


**consumes**:``


**produces**:`["*/*"]`



**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|日期类型 0-近一年 1-截止上月| dateType  | query | false |integer  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": [
		{
			"name": "",
			"count": ""
		}
	]
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |array  | 饼状图：不同印章的使用情况   |



**schema属性说明**




**饼状图：不同印章的使用情况**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|name | 印章类型   |string  |    |
|count | 使用次数   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«List«饼状图：不同印章的使用情况»»|
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
# 菜单管理

## 菜单树


**接口描述**:


**接口地址**:`/manager/menu/tree`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`



**请求参数**：
暂无



**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": [
		{
			"id": 0,
			"path": "",
			"name": "",
			"platformType": 0,
			"parentId": 0,
			"isSelected": 0,
			"children": [
				{
					"id": 0,
					"path": "",
					"name": "",
					"platformType": 0,
					"parentId": 0,
					"isSelected": 0,
					"children": [
						{}
					]
				}
			]
		}
	]
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |array  | 菜单   |



**schema属性说明**




**菜单**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|path | 路径   |string  |    |
|name | 菜单名称   |string  |    |
|platformType | 平台类型 0-管理系统 1-手机web端   |integer(int32)  |    |
|parentId | 父节点id   |integer(int32)  |    |
|isSelected | 是否有权限 0:是，1否   |integer(int32)  |    |
|children | 子节点   |array  | 菜单   |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«List«菜单»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
# 设备管理

## 新增设备


**接口描述**:


**接口地址**:`/manager/device`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"id": 0,
	"name": "",
	"code": "",
	"mac": "",
	"deviceStatus": 0,
	"sealId": 0,
	"remark": "",
	"fourGdevice": "",
	"type": 0,
	"createTime": "",
	"createBy": "",
	"updateTime": "",
	"updateBy": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|deviceVO| deviceVO  | body | true |设备信息  | 设备信息   |

**schema属性说明**



**设备信息**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | body | false |integer(int32)  |    |
|name| 设备名称  | body | true |string  |    |
|code| 设备标识  | body | true |string  |    |
|mac| 设备MAC  | body | true |string  |    |
|deviceStatus| 设备状态  | body | false |integer(int32)  |    |
|sealId| 关联印章id  | body | false |integer(int32)  |    |
|remark| 备注  | body | false |string  |    |
|fourGdevice| 4G设备  | body | false |string  |    |
|type| 设备类型  | body | true |integer(int32)  |    |
|createTime| 创建时间  | body | false |string(date-time)  |    |
|createBy| 创建人  | body | false |string  |    |
|updateTime| 更新时间  | body | false |string(date-time)  |    |
|updateBy| 更新人  | body | false |string  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 修改设备


**接口描述**:


**接口地址**:`/manager/device`


**请求方式**：`PUT`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"id": 0,
	"name": "",
	"code": "",
	"mac": "",
	"deviceStatus": 0,
	"sealId": 0,
	"remark": "",
	"fourGdevice": "",
	"type": 0,
	"createTime": "",
	"createBy": "",
	"updateTime": "",
	"updateBy": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|deviceVO| deviceVO  | body | true |设备信息  | 设备信息   |

**schema属性说明**



**设备信息**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | body | false |integer(int32)  |    |
|name| 设备名称  | body | true |string  |    |
|code| 设备标识  | body | true |string  |    |
|mac| 设备MAC  | body | true |string  |    |
|deviceStatus| 设备状态  | body | false |integer(int32)  |    |
|sealId| 关联印章id  | body | false |integer(int32)  |    |
|remark| 备注  | body | false |string  |    |
|fourGdevice| 4G设备  | body | false |string  |    |
|type| 设备类型  | body | true |integer(int32)  |    |
|createTime| 创建时间  | body | false |string(date-time)  |    |
|createBy| 创建人  | body | false |string  |    |
|updateTime| 更新时间  | body | false |string(date-time)  |    |
|updateBy| 更新人  | body | false |string  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 设备换印


**接口描述**:


**接口地址**:`/manager/device/changeSeal`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"deviceId": "",
	"sealId": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|changeSealVO| changeSealVO  | body | true |设备换印请求参数  | 设备换印请求参数   |

**schema属性说明**



**设备换印请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|deviceId| 设备id  | body | false |string  |    |
|sealId| 印章id  | body | false |string  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 设备列表


**接口描述**:


**接口地址**:`/manager/device/list`


**请求方式**：`GET`


**consumes**:``


**produces**:`["*/*"]`



**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|pageNum| pageNum  | query | false |integer  |    |
|pageSize| pageSize  | query | false |integer  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"total": 0,
		"list": [
			{
				"id": 0,
				"name": "",
				"code": "",
				"mac": "",
				"deviceStatus": 0,
				"sealId": 0,
				"remark": "",
				"fourGdevice": "",
				"type": 0,
				"createTime": "",
				"createBy": "",
				"updateTime": "",
				"updateBy": ""
			}
		],
		"pageNum": 0,
		"pageSize": 0,
		"pages": 0,
		"size": 0
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |页面数据«List«设备信息»»  | 页面数据«List«设备信息»»   |



**schema属性说明**




**页面数据«List«设备信息»»**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|total | 总记录数   |integer(int64)  |    |
|list |    |array  | 设备信息   |
|pageNum | 第几页   |integer(int32)  |    |
|pageSize | 每页记录数   |integer(int32)  |    |
|pages | 总页数   |integer(int32)  |    |
|size | 当前页的数量   |integer(int32)  |    |

**设备信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|name | 设备名称   |string  |    |
|code | 设备标识   |string  |    |
|mac | 设备MAC   |string  |    |
|deviceStatus | 设备状态   |integer(int32)  |    |
|sealId | 关联印章id   |integer(int32)  |    |
|remark | 备注   |string  |    |
|fourGdevice | 4G设备   |string  |    |
|type | 设备类型   |integer(int32)  |    |
|createTime | 创建时间   |string(date-time)  |    |
|createBy | 创建人   |string  |    |
|updateTime | 更新时间   |string(date-time)  |    |
|updateBy | 更新人   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«页面数据«List«设备信息»»»|
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 删除设备


**接口描述**:


**接口地址**:`/manager/device/{id}`


**请求方式**：`DELETE`


**consumes**:``


**produces**:`["*/*"]`



**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | path | true |integer  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 204 | No Content  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
# 部门管理

## 新增部门


**接口描述**:


**接口地址**:`/manager/dept`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"id": 0,
	"name": "",
	"address": "",
	"phone": "",
	"email": "",
	"rankOne": "",
	"rankTwo": "",
	"remark": "",
	"createTime": "",
	"createBy": "",
	"updateTime": "",
	"updateBy": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|deptVO| deptVO  | body | true |部门信息  | 部门信息   |

**schema属性说明**



**部门信息**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | body | false |integer(int32)  |    |
|name| 部门名称  | body | true |string  |    |
|address| 详细地址  | body | false |string  |    |
|phone| 联系电话  | body | false |string  |    |
|email| 电子邮箱  | body | false |string  |    |
|rankOne| 一级职级  | body | true |string  |    |
|rankTwo| 二级职级  | body | true |string  |    |
|remark| 备注  | body | false |string  |    |
|createTime| 创建时间  | body | false |string(date-time)  |    |
|createBy| 创建人  | body | false |string  |    |
|updateTime| 更新时间  | body | false |string(date-time)  |    |
|updateBy| 更新人  | body | false |string  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 修改部门


**接口描述**:


**接口地址**:`/manager/dept`


**请求方式**：`PUT`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"id": 0,
	"name": "",
	"address": "",
	"phone": "",
	"email": "",
	"rankOne": "",
	"rankTwo": "",
	"remark": "",
	"createTime": "",
	"createBy": "",
	"updateTime": "",
	"updateBy": ""
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|deptVO| deptVO  | body | true |部门信息  | 部门信息   |

**schema属性说明**



**部门信息**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | body | false |integer(int32)  |    |
|name| 部门名称  | body | true |string  |    |
|address| 详细地址  | body | false |string  |    |
|phone| 联系电话  | body | false |string  |    |
|email| 电子邮箱  | body | false |string  |    |
|rankOne| 一级职级  | body | true |string  |    |
|rankTwo| 二级职级  | body | true |string  |    |
|remark| 备注  | body | false |string  |    |
|createTime| 创建时间  | body | false |string(date-time)  |    |
|createBy| 创建人  | body | false |string  |    |
|updateTime| 更新时间  | body | false |string(date-time)  |    |
|updateBy| 更新人  | body | false |string  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 部门列表


**接口描述**:


**接口地址**:`/manager/dept/list`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"pageNum": 1,
	"searchStr": "",
	"pageSize": 10
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|queryVO| queryVO  | body | true |部门列表请求参数  | 部门列表请求参数   |

**schema属性说明**



**部门列表请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|pageNum| 页码  | body | false |integer(int32)  |    |
|searchStr| 模糊查询关键字  | body | false |string  |    |
|pageSize| 单页数量  | body | false |integer(int32)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"total": 0,
		"list": [
			{
				"id": 0,
				"name": "",
				"address": "",
				"phone": "",
				"email": "",
				"rankOne": "",
				"rankTwo": "",
				"remark": "",
				"createTime": "",
				"createBy": "",
				"updateTime": "",
				"updateBy": ""
			}
		],
		"pageNum": 0,
		"pageSize": 0,
		"pages": 0,
		"size": 0
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |页面数据«List«部门信息»»  | 页面数据«List«部门信息»»   |



**schema属性说明**




**页面数据«List«部门信息»»**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|total | 总记录数   |integer(int64)  |    |
|list |    |array  | 部门信息   |
|pageNum | 第几页   |integer(int32)  |    |
|pageSize | 每页记录数   |integer(int32)  |    |
|pages | 总页数   |integer(int32)  |    |
|size | 当前页的数量   |integer(int32)  |    |

**部门信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|name | 部门名称   |string  |    |
|address | 详细地址   |string  |    |
|phone | 联系电话   |string  |    |
|email | 电子邮箱   |string  |    |
|rankOne | 一级职级   |string  |    |
|rankTwo | 二级职级   |string  |    |
|remark | 备注   |string  |    |
|createTime | 创建时间   |string(date-time)  |    |
|createBy | 创建人   |string  |    |
|updateTime | 更新时间   |string(date-time)  |    |
|updateBy | 更新人   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«页面数据«List«部门信息»»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 删除部门


**接口描述**:


**接口地址**:`/manager/dept/{id}`


**请求方式**：`DELETE`


**consumes**:``


**produces**:`["*/*"]`



**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| id  | path | true |integer  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 204 | No Content  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
# 预警管理

## 清除预警


**接口描述**:


**接口地址**:`/manager/warn`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"id": 0
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|removeVO| removeVO  | body | true |清除预警请求参数  | 清除预警请求参数   |

**schema属性说明**



**清除预警请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|id| 预警id  | body | false |integer(int32)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": ""
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |





**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«Void»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
## 预警列表


**接口描述**:


**接口地址**:`/manager/warn/list`


**请求方式**：`POST`


**consumes**:`["application/json"]`


**produces**:`["*/*"]`


**请求示例**：
```json
{
	"pageNum": 1,
	"searchStr": "",
	"pageSize": 10,
	"status": 0
}
```


**请求参数**：

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|queryVO| queryVO  | body | true |预警列表请求参数  | 预警列表请求参数   |

**schema属性说明**



**预警列表请求参数**

| 参数名称         | 参数说明     |     in |  是否必须      |  数据类型  |  schema  |
| ------------ | -------------------------------- |-----------|--------|----|--- |
|pageNum| 页码  | body | false |integer(int32)  |    |
|searchStr| 模糊查询关键字  | body | false |string  |    |
|pageSize| 单页数量  | body | false |integer(int32)  |    |
|status| 预警信息状态 0-未确认 1-已确认  | body | false |integer(int32)  |    |

**响应示例**:

```json
{
	"status": 0,
	"msg": "",
	"data": {
		"total": 0,
		"list": [
			{
				"id": 0,
				"code": "",
				"sealType": 0,
				"address": "",
				"warnTime": "",
				"userId": 0,
				"userName": "",
				"phone": "",
				"sealStatus": 0,
				"status": 0,
				"createTime": "",
				"createBy": "",
				"updateTime": "",
				"updateBy": ""
			}
		],
		"pageNum": 0,
		"pageSize": 0,
		"pages": 0,
		"size": 0
	}
}
```

**响应参数**:


| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | -------------------|-------|----------- |
|status|   |integer(int32)  | integer(int32)   |
|msg|   |string  |    |
|data|   |页面数据«List«预警信息»»  | 页面数据«List«预警信息»»   |



**schema属性说明**




**页面数据«List«预警信息»»**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|total | 总记录数   |integer(int64)  |    |
|list |    |array  | 预警信息   |
|pageNum | 第几页   |integer(int32)  |    |
|pageSize | 每页记录数   |integer(int32)  |    |
|pages | 总页数   |integer(int32)  |    |
|size | 当前页的数量   |integer(int32)  |    |

**预警信息**

| 参数名称         | 参数说明                             |    类型 |  schema |
| ------------ | ------------------|--------|----------- |
|id | id   |integer(int32)  |    |
|code | 设备编号   |string  |    |
|sealType | 印章类型   |integer(int32)  |    |
|address | 设备位置   |string  |    |
|warnTime | 报警时间   |string(date-time)  |    |
|userId | 管理人员id   |integer(int32)  |    |
|userName | 管理人员姓名   |string  |    |
|phone | 管理人员电话   |string  |    |
|sealStatus | 印章状态   |integer(int32)  |    |
|status | 预警信息状态 0-未确认 1-已确认   |integer(int32)  |    |
|createTime | 创建时间   |string(date-time)  |    |
|createBy | 创建人   |string  |    |
|updateTime | 更新时间   |string(date-time)  |    |
|updateBy | 更新人   |string  |    |

**响应状态**:


| 状态码         | 说明                            |    schema                         |
| ------------ | -------------------------------- |---------------------- |
| 200 | OK  |RestResponse«页面数据«List«预警信息»»»|
| 201 | Created  ||
| 401 | Unauthorized  ||
| 403 | Forbidden  ||
| 404 | Not Found  ||
