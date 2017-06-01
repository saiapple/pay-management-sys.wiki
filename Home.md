# IONE ETL
IONE ETL用来协助顾问和开发人员管理整个抛转过程，包含抛转任务的创建、测试和执行。  

## 需求背景
IONE系统目前的抛转业务开发主要由顾问和开发人员一起协同完成。顾问负责业务逻辑的梳理并提供各部分数据的映射关系及计算方法，开发人员在此基础上进行实现并协同顾问完成测试。实际工作中，顾问和开发人员对业务理解的不对称性，极大的增加了抛转业务实现过程中的沟通和测试成本，所以希望可以提供一个由顾问使用的、可完整处理整个抛转业务的、尽量减少开发人员参与的抛转工具。  


## 系统架构
  ![etl-architecture](http://i.imgur.com/BdOav7h.png)

### 启动
- 有两种启动方式：触发式启动或自动启动  
- 触发式启动是指通过API调用进行触发的抛转  
- 自动启动的可设置开始时间、是否重复执行、重复执行周期等  
- 支持测试模式运行，测试模式不会修改业务数据库数据  

### 数据处理  
数据处理指数据读入，数据转换和数据写出。在ETL中，数据是同通过job来进行处理的。一个抛转规则中可包含多个Job。每个Job由一系列的step组成，step的先后次序记录在flow中。每个step负责一个独立的处理工作，处理完成后会将数据流转到下一个step。

#### Job构成
![etl-job](http://i.imgur.com/ZbfnftZ.png)  
####
- datasources: step使用到的数据源  
- steps: 处理数据工作的step  
- flows: step间的次序关系  
- datadefs: 数据定义，数据列的类型，格式，长度限制等元数据  

#### Job执行过程
![etl-job-process](http://i.imgur.com/6Odk0kV.png)

## 抛转规则  
抛转规则是用来描述抛转过程的、基于JSON格式的数据段，该数据段包含了整个抛转过程的细节定义，具体应包含：  
```json
{
  "uuid": "",
  "name": "未命名规则",
  "version": "1.0.0",
  "description": "规则描述",
  "parameters": [],
  "jobs": [
    {
      "name": "",
      "parametersRef": [],
      "steps": [],
      "flows": [],
      "datadefs": []
    }
  ],
  "datasources": []
}
```  
######
- uuid: UUID  
- name: 名称  
- version: 版本  
- description: 描述  
- parameters: 运行参数  
- jobs: 抛转任务  
- datasources: 当前抛转使用的所有数据源  
- steps: 抛砖任务的详细step  
- flows: step间的次序关系  
- datadefs: 数据定义，数据列的类型，格式，长度限制等元数据  

### STEP  
##### 开始  
```json
{
  "type": "st-start",
  "uuid": "EF3SZZ09-882L-5562-A980-D90KU7888547",
  "size": [
    0,
    0
  ],
  "position": [
    112,
    97
  ],
  "name": "开始"
}
```

##### 结束  
```json
{
  "type": "st-end",
  "uuid": "LK9KKS45-45OP-KJ87-15TT-U92293OO0UUY",
  "size": [
    0,
    0
  ],
  "position": [
    642,
    664
  ],
  "name": "结束",
  "datadef": "2b6d4034-b68f-4913-a842-fccf37760368"
}
```

##### 读取数据库  
```json
{
  "uuid": "5dc22764-7ca1-4fc1-ae94-bd1cf005e22a",
  "type": "DatabaseInputStep",
  "name": "读取TC_GEB_FILE",
  "title": "",
  "size": [
    50,
    50
  ],
  "position": [
    209,
    160
  ],
  "datadef": "73bca50e-67bf-4f12-b4d3-001e42718311",
  "tag": {},
  "variables": [],
  "filter": "",
  "datasource": "d7db45a0-4d1b-47ce-8d9b-d7ece1d1ba42",
  "sql": "SELECT '#TODO' AS UUID, TC_GEB001 AS OCM_BASE_CHAN_UUID, TC_GEB002 AS PLM_BASE_BRAND_FILE_UUID, 1 as PRICE_COEFFICIENT, CASE WHEN TC_GEBACTI='Y' THEN '1' ELSE '2' END AS STATUS, '' as TERMINAL_TYPE, '' as TERMINAL_MAC, '' as TERMINAL_IP, '' as CREATE_USER_UUID, SYSDATE AS CREATE_DATE, '' as MODI_USER_UUID, SYSDATE AS MODI_DATE FROM  tc_geb_file TC_GEB where  TC_GEB.TC_GEBDATE >= to_date(:TC_GEBDATE,'yyyy-mm-dd hh24:mi:ss')"
}
```

##### 写入数据库  
```json
{
  "uuid": "3d18f94d-e0c0-4ab2-9a23-04e087819cb9",
  "type": "DatabaseOutputStep",
  "name": "新增TIPTOP_TC_CHAN_BRAND_FILE",
  "title": "",
  "size": [
    50,
    50
  ],
  "position": [
    443,
    456
  ],
  "datadef": "5439393f-10b6-40c6-983c-9dfb16c0d84f",
  "tag": {},
  "variables": [],
  "filter": "",
  "tableName": "TIPTOP_TC_CHAN_BRAND_FILE ",
  "datasource": "11a3266d-5247-4fe5-a337-f1bc2144dd78",
  "action": "insert",
  "sql": ""
}
```

##### 数据映射  
```json
{
  "uuid": "1b35998f-4a00-481a-90e3-93b55370a6e9",
  "type": "TranslateStep",
  "name": "映射生成TC_GEB_FILE",
  "size": [
    50,
    50
  ],
  "position": [
    209,
    321
  ],
  "datadef": "42344b38-b567-4bb0-9368-c98dccdbf5bb",
  "tag": {},
  "variables": [],
  "filter": "",
  "mappings": [
    {
      "field": "UUID",
      "formulas": [
        {
          "tag": "DEFAULT",
          "val": "UUID()"
        }
      ]
    },
    {
      "field": "OCM_BASE_CHAN_UUID",
      "formulas": [
        {
          "tag": "DEFAULT",
          "val": "[OCM_BASE_CHAN_UUID]"
        }
      ]
    },
    ...
  ],
  "title": ""
}
```

##### 条件节点  
```json
{
  "uuid": "92622fb1-682e-4372-9f5f-5e777ded76c7",
  "type": "ConditionStep",
  "name": "数据是否存在",
  "title": "",
  "size": [
    50,
    50
  ],
  "position": [
    209,
    456
  ],
  "datadef": "7d2dcf58-d349-4f13-883d-eb253a34dbf4",
  "tag": {},
  "variables": [],
  "filter": "",
  "datasource": "11a3266d-5247-4fe5-a337-f1bc2144dd78",
  "sql": "SELECT  count(*) as count FROM TIPTOP_TC_CHAN_BRAND_FILE WHERE OCM_BASE_CHAN_UUID = :OCM_BASE_CHAN_UUID and PLM_BASE_BRAND_FILE_UUID=:PLM_BASE_BRAND_FILE_UUID"
}
```

##### 数据JOIN  
```json
```

### FLOW
```json
"flows": [
    {
      "uuid": "a92a05dd-1fd8-4d06-a877-85992c954840",
      "name": "未命名连接1492669232954",
      "from": "EF3SZZ09-882L-5562-A980-D90KU7888547",
      "to": "5dc22764-7ca1-4fc1-ae94-bd1cf005e22a",
      "condition": ""
    },
    {
      "uuid": "96f50bfa-b4fa-40a3-86e7-fd16c67ec899",
      "name": "未命名连接1492669658873",
      "from": "5dc22764-7ca1-4fc1-ae94-bd1cf005e22a",
      "to": "1b35998f-4a00-481a-90e3-93b55370a6e9",
      "condition": ""
    },
    ...
]
```
- from: 上一个step的UUID  
- to: 下一个step的UUID  
- condition： 流转条件，满足条件后数据会从上一个step流转到下一个step，否则数据流终止  

### Datadef
```json
"datadefs": [
    {
      "uuid": "73bca50e-67bf-4f12-b4d3-001e42718311",
      "name": "未命名",
      "fields": [
        {
          "name": "UUID",
          "type": "String"
        },
        {
          "name": "OCM_BASE_CHAN_UUID",
          "type": "String"
        },
        {
          "name": "PLM_BASE_BRAND_FILE_UUID",
          "type": "String"
        },
        {
          "name": "PRICE_COEFFICIENT",
          "type": "BigDecimal"
        },
        ...
      ]
    },
    ...
]
```

### Datasources
```json
"datasources": [
    {
      "uuid": "11a3266d-5247-4fe5-a337-f1bc2144dd78",
      "name": "i1_sit",
      "databaseType": "ORACLE",
      "address": "114.55.25.208",
      "port": "1521",
      "userName": "i1",
      "password": "JroKC9I2SLYYgZwStsEgvg==",
      "serviceName": "ORCL"
    },
    {
      "uuid": "d7db45a0-4d1b-47ce-8d9b-d7ece1d1ba42",
      "name": "EPR_D100",
      "databaseType": "ORACLE",
      "address": "114.55.25.208",
      "port": "1521",
      "userName": "d100",
      "password": "C+g3/ghRUEzY3byDyTTmvQ==",
      "serviceName": "orcl"
    }
  ]
```

<br>
## NEXT
### 规则调试
调试规则是能呈现每个节点数据处理的结果，利于规则的创建

### 业务逻辑STEP
展BOM，尾差处理等常用业务的实现

### 文件读写STEP
提供文本文件、Excel以及CSV等文件的处理节点

### 数据传输STEP
可获取第三方API提供的数据，自身数据也可通过API提供

