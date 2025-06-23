# 前后端接口设计报告

## 1. 接口概述

### 1.1 接口管理平台
本项目选用Apifox平台进行全面的接口管理，详细地址：[Apifox接口文档](https://apifox.com/apidoc/shared-4d9bbf09-7f74-4266-9663-eef4bc1aceb6)

### 1.2 接口统一规范
- 所有接口以`/api`作为前缀
- 除"存储相关接口"下的视频、图片外，其余数据均使用JSON格式传输
- 响应数据格式统一为：
  ```json
  {
    "code": "",
    "msg": "",
    "data": {}
  }
  ```
- HTTP状态码均为200，业务状态通过`code`字段表示：
  | code | 状态说明 |
  |------|----------|
  | 200  | 操作成功 |
  | 401  | token认证失败 |
  | 402  | 其他失败(需前端弹窗提示) |
  | 403  | 其他失败(无需前端弹窗提示) |

## 2. 接口分类设计

### 2.1 认证相关接口

#### 2.1.1 登录接口
- **接口说明**：用户登录认证
- **请求方式**：POST `/api/auth/login`
- **请求参数**：
  ```json
  {
    "username": "string",
    "password": "string"
  }
  ```
- **响应示例**：
  ```json
  {
    "code": "200",
    "msg": "success",
    "data": {
      "token": "string"
    }
  }
  ```

#### 2.1.2 获取用户信息
- **接口说明**：通过token获取用户详细信息
- **请求方式**：GET `/api/auth/info`
- **请求头**：`X-HAHACAR-TOKEN: string`
- **响应示例**：
  ```json
  {
    "code": "200",
    "msg": "success",
    "data": {
      "style": 1,
      "firstLogin": true,
      "realName": "string",
      "username": "string",
      "userId": "string",
      "privilege": 1
    }
  }
  ```

### 2.2 存储相关接口

#### 2.2.1 视频上传
- **接口说明**：上传视频并获取处理进度
- **请求方式**：POST `/api/storage/videoUpload`
- **请求头**：
  - `X-HAHACAR-TOKEN: string`
  - `X-HAHACAR-SOCKET: string` (socket ID)
- **请求体**：multipart/form-data (file字段)
- **响应示例**：
  ```json
  {
    "code": "200",
    "msg": "success",
    "data": {
      "taskId": "string"
    }
  }
  ```

### 2.3 用户管理接口

#### 2.3.1 获取用户列表
- **接口说明**：管理员获取用户列表(分页)
- **请求方式**：GET `/api/user/getUsers`
- **请求头**：`X-HAHACAR-TOKEN: string`
- **查询参数**：
  - pageNum: integer
  - pageSize: integer
- **响应示例**：
  ```json
  {
    "code": "200",
    "msg": "success",
    "data": {
      "users": [
        {
          "realName": "string",
          "privilege": 2,
          "username": "string",
          "userRemark": "string",
          "userId": "string"
        }
      ],
      "userNum": 4
    }
  }
  ```

### 2.4 摄像头管理接口

#### 2.4.1 添加摄像头
- **接口说明**：管理员添加摄像头
- **请求方式**：POST `/api/camera/addCamera`
- **请求头**：`X-HAHACAR-TOKEN: string`
- **请求体**：
  ```json
  {
    "cameraURL": "string",
    "cameraLocation": ["string", "string"],
    "cameraName": "string"
  }
  ```
- **响应示例**：
  ```json
  {
    "code": "200",
    "msg": "success",
    "data": {}
  }
  ```

### 2.5 预警管理接口

#### 2.5.1 获取预警信息
- **接口说明**：获取预警信息(支持多条件筛选)
- **请求方式**：GET `/api/alert/getAlerts`
- **查询参数**：
  - pageNum: string
  - pageSize: string
  - alertType: array
  - cameraId: string
  - alertStartTimeFrom: string
  - alertStartTimeTo: string
- **响应示例**：
  ```json
  {
    "code": "200",
    "msg": "success",
    "data": {
      "alerts": [
        {
          "alertId": "string",
          "cameraId": "string",
          "cameraName": "string",
          "alertType": "string",
          "alertStartTime": "string",
          "alertEndTime": "string",
          "alertProcessedTime": "string",
          "alertImage": "string",
          "ruleType": "string",
          "ruleRemark": "string"
        }
      ],
      "alertNum": "string"
    }
  }
  ```

### 2.6 统计接口

#### 2.6.1 车流量统计
- **接口说明**：获取车流量统计数据
- **请求方式**：GET `/api/stat/flow/searchFlowNum`
- **查询参数**：
  - cameraId: string
  - timeFrom: string
  - timeTo: string
  - cameraLineIdStart: string
  - cameraLineIdEnd: string
- **响应示例**：
  ```json
  {
    "code": "200",
    "msg": "success",
    "data": {
      "flows": [
        {
          "flowTime": "string",
          "flowNum": "string"
        }
      ]
    }
  }
  ```

## 3. WebSocket接口设计

### 3.1 连接认证
- **事件名**：connect
- **认证信息**：
  ```json
  {
    "X-HAHACAR-TOKEN": "xxx"
  }
  ```

### 3.2 视频处理进度更新
- **事件名**：updateProgress
- **数据格式**：
  ```json
  {
    "progressValue": 10,
    "taskId": "34",
    "fileName": "xxx.mp4"
  }
  ```

### 3.3 预警信息推送
- **事件名**：updateHappeningAlert
- **数据格式**：
  ```json
  {
    "alertId": "34",
    "cameraId": "34",
    "cameraName": "二仙桥",
    "ruleRemark": "车流量预警"
  }
  ```

## 4. 接口安全设计

1. **认证机制**：
   - 所有接口(除登录接口外)需在Header中携带`X-HAHACAR-TOKEN`
   - WebSocket连接需在建立时发送认证信息

2. **权限控制**：
   - 用户权限分为普通用户(1)和管理员(2)
   - 敏感操作需验证管理员权限

3. **数据安全**：
   - 敏感数据传输使用HTTPS加密
   - 密码等敏感信息在传输和存储时需加密处理

## 5. 性能考虑

1. **分页设计**：
   - 列表类接口均支持分页查询
   - 返回数据包含总数便于前端分页计算

2. **数据压缩**：
   - 大体积数据(如图片、视频)采用流式传输
   - JSON数据启用GZIP压缩

3. **缓存策略**：
   - 静态资源(如图片)设置合理缓存头
   - 频繁访问的数据考虑使用缓存

## 6. 错误处理

1. **错误码规范**：
   - 业务错误通过code字段返回
   - 错误信息在msg字段中说明

2. **日志记录**：
   - 服务端记录详细的错误日志
   - 关键操作记录审计日志

## 7. 版本管理

1. **接口版本**：
   - 当前版本：v1.0.0
   - 后续变更需考虑版本兼容性

2. **变更记录**：
   - 所有接口变更需在Apifox平台记录
   - 重大变更需通知前后端开发人员