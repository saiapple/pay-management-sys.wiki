# ETL
IONE系统目前的抛转业务实现主要由顾问和开发人员一起协同完成。顾问负责业务逻辑的梳理并提供各部分数据的映射关系及计算方法，开发人员在此基础上实现功能并协同顾问完成测试。实际工作中，顾问和开发人员之间对业务理解的不对称性，极大的增加了抛转业务实现过程中的沟通和测试成本。 ETL用来协助顾问和开发人员管理整个抛转过程，包含抛转任务的创建、测试和执行，是一个由顾问使用可完整处理整个抛转业务、减少开发人员参与的抛转工具。  


## 系统架构
  ![etl-architecture](http://i.imgur.com/BdOav7h.png)
用户通过ETL Designer创建抛转规则，创建好的抛转规则被存储在ETL数据库中。抛转规则定义了抛转任务中涵盖的数据获取、数据转换、数据输出、运行参数，以及使用到的数据字段等过程的内容定义。抛转任务可通过API调用启动运行或按周期自动运行。

### 启动
- 有两种启动方式：触发式启动或自动启动  
- 触发式启动是指通过API调用进行触发的抛转  
- 自动启动的可设置开始时间、是否重复执行、重复执行周期等  
- 支持测试模式运行，测试模式不会修改业务数据库数据  

### 数据处理  
数据是同通过job来进行处理的；一个抛转规则中可包含多个Job；每个Job由一系列的step组成；Step的先后次序记录在flow中；每个step负责一个数据处理工作，处理完成后将数据流转到下一个step。

#### Job
一个Job主要由以下四部分组成：  
![etl-job](http://i.imgur.com/FPsjkz4.png)
####
- Steps: 处理具体工作的step  
- Flows: step间的次序关系  
- Datasources: step使用到的数据源  
- Datadefs: 数据定义，数据列的类型，格式，长度限制等元数据  

Step有多种类型，可分为读数据、转换数据、连接数据以及写出数据等。 Job加载时，先加载所有的steps,然后根据flows中定义的step间的次序关系，依次执行不同的step。datasources和datadefs分别提供各个step使用的数据源以及数据定义。一个step处理完数据后将数据流转到下一个step。一个典型的Job执行过程类似下图：
![etl-job-process](http://i.imgur.com/dqIWHxv.png)

## 抛转规则  
抛转规则是用来描述抛转过程的JSON格式数据，该数据包含了整个抛转过程的细节定义。  
### Rule
```json
{
  "type": "object",
  "title": "Rule",
  "properties": {
    "uuid": {
      "type": "string",
      "description": "UUID"
    },
    "name": {
      "type": "string",
      "description": "名称"
    },
    "version": {
      "type": "string",
      "description": "版本"
    },
    "description": {
      "type": "string",
      "description": "描述"
    },
    "parameters": {
      "type": "array",
      "description": "运行参数",
      "items": {
        "type": "object",
        "title": "Parameter"
      }
    },
    "jobs": {
      "type": "array",
      "description": "任务",
      "items": {
        "type": "object",
        "title": "Job"
      }
    },
    "datasources": {
      "type": "array",
      "description": "数据源",
      "items": {
        "type": "object",
        "title": "Datasource"
      }
    }
  }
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

### Job
```json
{
  "type": "object",
  "title": "Job",
  "properties": {
    "name": {
      "type": "string",
      "description": "Job名称"
    },
    "parametersRef": {
      "type": "array",
      "description": "参数引用",
      "items": {
        "type": "string"
      }
    },
    "steps": {
      "type": "array",
      "description": "步骤",
      "items": {
        "type": "object",
        "title": "Step"
      }
    },
    "flows": {
      "type": "array",
      "description": "步骤流程，即step间的次序关系",
      "items": {
        "type": "object",
        "title": "Flow"
      }
    },
    "datadefs": {
      "type": "array",
      "description": "数据定义，数据列的类型，格式，长度限制等元数据",
      "items": {
        "type": "object",
        "title": "DataDef"
      }
    }
  }
}
```
######
- steps: 抛砖任务的详细step  
- flows: step间的次序关系  
- datadefs: 数据定义，数据列的类型，格式，长度限制等元数据  

### STEP  
```json
{
  "type": "object",
  "title": "Step",
  "properties": {
    "uuid": {
      "type": "string",
      "description": "步骤UUID"
    },
    "type": {
      "type": "string",
      "description": "步骤类型",
      "enum": [
        "StartStep",
        "EndStep",
        "DatabaseInputStep",
        "DatabaseOutputStep",
        "TranslateStep",
        "ConditionStep"
      ]
    },
    "name": {
      "type": "string",
      "description": "步骤名称"
    },
    "title": {
      "type": "string",
      "description": "步骤描述"
    },
    "size": {
      "type": "array",
      "description": "设计器中步骤节点size",
      "items": {
        "type": "integer"
      }
    },
    "position": {
      "type": "array",
      "description": "设计器中步骤节点位置",
      "items": {
        "type": "integer"
      }
    },
    "datadef": {
      "type": "string",
      "description": "数据定义"
    },
    "tableName": {
      "type": "string",
      "description": "表名"
    },
    "datasource": {
      "type": "string",
      "description": "数据源"
    },
    "action": {
      "type": "string",
      "description": "操作类型",
      "enum": [
        "select",
        "insert",
        "update",
        "delete"
      ]
    },
    "sql": {
      "type": "string",
      "description": "操作语句"
    },
    "mappings": {
      "type": "array",
      "description": "映射关系",
      "items": {
        "type": "object",
        "title": "Mapping"
      }
    }
  }
}
```

### FLOW
```json
{
  "type": "object",
  "title": "Flow",
  "properties": {
    "uuid": {
      "type": "string",
      "description": "流转UUID"
    },
    "name": {
      "type": "string",
      "description": "流转名称"
    },
    "from": {
      "type": "string",
      "description": "开始Step"
    },
    "to": {
      "type": "string",
      "description": "下个Step"
    },
    "condition": {
      "type": "string",
      "description": "流转条件"
    }
  }
}
```
- from: 上一个step的UUID  
- to: 下一个step的UUID  
- condition： 流转条件，满足条件后数据会从上一个step流转到下一个step，否则数据流终止  

### Datadef
```json
{
  "type": "object",
  "title": "Datadef",
  "properties": {
    "uuid": {
      "type": "string",
      "description": "UUID"
    },
    "name": {
      "type": "string",
      "description": "名称"
    },
    "fields": {
      "type": "array",
      "description": "字段列表",
      "items": {
        "type": "object",
        "title": "Field",
        "properties": {
          "name": {
            "type": "string",
            "description": "字段名称"
          },
          "type": {
            "type": "string",
            "description": "数据类型"
          },
          "format": {
            "type": "string",
            "description": "字段格式"
          }
        }
      }
    }
  }
}
```


###Mapping
```json
{
  "type": "object",
  "title": "Mapping",
  "properties": {
    "field": {
      "type": "string",
      "description": "映射字段名"
    },
    "formulas": {
      "type": "array",
      "description": "映射公式",
      "items": {
        "type": "object",
        "title": "Formula",
        "properties": {
          "tag": {
            "type": "string",
            "description": "公式标签",
            "default": "DEFAULT"
          },
          "val": {
            "type": "string",
            "description": "公式值"
          }
        }
      }
    }
  }
}
```

### Datasource
```json
{
  "type": "object",
  "title": "Datasource",
  "properties": {
    "uuid": {
      "type": "string",
      "description": "UUID"
    },
    "name": {
      "type": "string",
      "description": "名称"
    },
    "databaseType": {
      "type": "string",
      "description": "名称",
      "enum": [
        "ORACLE",
        "MYSQL"
      ]
    },
    "address": {
      "type": "string",
      "description": "Address"
    },
    "port": {
      "type": "string",
      "description": "端口"
    },
    "database": {
      "type": "string",
      "description": "数据库名称"
    },
    "userName": {
      "type": "string",
      "description": "登录账号"
    },
    "password": {
      "type": "string",
      "description": "登录密码"
    },
    "serviceName": {
      "type": "string",
      "description": "Service Name"
    }
  }
}
```

### Parameter  
```json
{
  "type": "object",
  "title": "Parameter",
  "properties": {
    "uuid": {
      "type": "string",
      "description": "UUID"
    },
    "name": {
      "type": "string",
      "description": "参数名称"
    },
    "type": {
      "type": "string",
      "description": "参数类型"
    },
    "format": {
      "type": "string",
      "description": "参数格式"
    },
    "length": {
      "type": "string",
      "description": "长度限制"
    }
  }
}
```

## 下一步工作
### 规则调试
调试规则时能呈现每个节点数据处理的结果，利于创建规则

### 业务逻辑STEP
展BOM，尾差处理等常用业务的实现

### 文件读写STEP
提供文本文件、Excel等文件的处理

### 数据传输STEP
可获取第三方API提供的数据，自身数据也可通过API提供

