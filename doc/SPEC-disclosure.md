# 技术交底理解模块（disclosure）

所属项目: @SPEC.md
模块状态: ⏳ 未开始
最后更新: 2026-05-09

---

## 功能目标
接收发明人提交的技术交底书（文本或文件），通过 AI 解析理解技术方案，提取核心创新点、技术问题、技术效果，为后续生成说明书和权利要求提供结构化输入。

---

## 数据库设计

### disclosure 表
| 字段          | 类型          | 必填 | 说明                              |
| ------------- | ------------- | ---- | --------------------------------- |
| id            | BIGINT        | 是   | 主键，自增                        |
| project_id    | BIGINT        | 是   | 关联项目ID                        |
| agent_id      | BIGINT        | 是   | 负责的专利代理人ID                |
| title         | VARCHAR(200)  | 是   | 技术交底标题                      |
| raw_text      | TEXT          | 是   | 原始交底文本内容                   |
| parsed_data   | JSON          | -    | AI解析后的结构化数据               |
| innovation    | TEXT          | -    | 核心创新点摘要                    |
| tech_problem  | TEXT          | -    | 技术问题描述                      |
| tech_effect   | TEXT          | -    | 技术效果描述                      |
| status        | TINYINT       | 是   | 1=待解析 2=解析中 3=已完成 0=异常 |
| created_at    | DATETIME      | -    | 创建时间                          |
| updated_at    | DATETIME      | -    | 更新时间                          |
| is_deleted    | TINYINT       | -    | 逻辑删除，默认0                    |

---

## 后端接口

### POST /api/v1/disclosure
**说明**: 新增技术交底

**Headers**: Authorization: Bearer {token}

**Request Body**:
```json
{
  "projectId": 1,
  "title": "一种基于深度学习的图像增强方法",
  "rawText": "本发明公开了一种图像增强方法...",
  "clientName": "张三"
}
```

**Response**:
```json
{
  "code": 200,
  "data": {
    "id": 1,
    "projectId": 1,
    "title": "一种基于深度学习的图像增强方法",
    "status": 1
  }
}
```

---

### POST /api/v1/disclosure/{id}/parse
**说明**: AI 解析技术交底，提取核心信息

**Headers**: Authorization: Bearer {token}

**Response**:
```json
{
  "code": 200,
  "message": "解析任务已提交"
}
```

---

### GET /api/v1/disclosure/{id}
**说明**: 获取技术交底详情（含解析结果）

**Headers**: Authorization: Bearer {token}

**Response**:
```json
{
  "code": 200,
  "data": {
    "id": 1,
    "projectId": 1,
    "title": "一种基于深度学习的图像增强方法",
    "rawText": "本发明公开了一种...",
    "parsedData": { ... },
    "innovation": "通过自适应特征提取...",
    "techProblem": "现有技术存在噪声放大...",
    "techEffect": "实现psnr提升2db...",
    "status": 3
  }
}
```

---

### GET /api/v1/disclosure/list
**说明**: 分页查询技术交底列表

**Headers**: Authorization: Bearer {token}

**Query**: page=0&size=10&projectId=1

**Response**:
```json
{
  "code": 200,
  "data": {
    "records": [...],
    "total": 20,
    "current": 0,
    "size": 10
  }
}
```

---

## 前端页面

### 交底列表页（/dashboard/disclosure）
- 项目筛选下拉框
- 交底列表（标题、状态、创建时间）
- 新增交底按钮
- 点击行跳转详情

### 交底详情页（/dashboard/disclosure/:id）
- 原始文本展示区（只读）
- 解析控制栏（解析按钮、解析状态）
- AI解析结果展示区：
  - 核心创新点
  - 技术问题
  - 技术效果
- 编辑保存按钮

---

## 业务规则
- 解析任务异步执行，前端轮询状态
- rawText 支持的最大长度：50000字符
- 解析过程超时时间：60秒

## 完成标准
- [ ] 新增交底接口联调通过
- [ ] AI解析接口联调通过
- [ ] 交底列表页完成
- [ ] 交底详情页完成
- [ ] 解析状态轮询生效
