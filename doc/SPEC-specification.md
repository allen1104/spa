# 说明书结构生成模块（specification）

所属项目: @SPEC.md
模块状态: ⏳ 未开始
最后更新: 2026-05-09

---

## 功能目标
基于技术交底的解析结果，自动生成专利说明书各章节（技术领域、背景技术、发明内容、附图说明、具体实施方式等），辅助专利代理人快速形成完整说明书草稿。

---

## 数据库设计

### specification 表
| 字段           | 类型         | 必填 | 说明                            |
| -------------- | ------------ | ---- | ------------------------------- |
| id             | BIGINT       | 是   | 主键，自增                      |
| disclosure_id  | BIGINT       | 是   | 关联的技术交底ID                |
| agent_id       | BIGINT       | 是   | 负责的专利代理人ID               |
| title          | VARCHAR(200) | 是   | 说明书标题                      |
| tech_domain    | TEXT         | -    | 技术领域                        |
| background     | TEXT         | -    | 背景技术                        |
| invention_content | TEXT     | -    | 发明内容（核心）                |
| drawings_desc  | TEXT         | -    | 附图说明                        |
| embodiments   | TEXT         | -    | 具体实施方式                    |
| status         | TINYINT      | 是   | 1=草稿 2=生成中 3=已完成 0=异常 |
| version        | INT          | 是   | 版本号，默认1                   |
| created_at     | DATETIME     | -    | 创建时间                        |
| updated_at     | DATETIME     | -    | 更新时间                        |
| is_deleted     | TINYINT      | -    | 逻辑删除，默认0                 |

---

## 后端接口

### POST /api/v1/specification
**说明**: 新增说明书（基于交底）

**Headers**: Authorization: Bearer {token}

**Request Body**:
```json
{
  "disclosureId": 1,
  "title": "一种基于深度学习的图像增强方法及装置"
}
```

**Response**:
```json
{
  "code": 200,
  "data": {
    "id": 1,
    "disclosureId": 1,
    "title": "一种基于深度学习的图像增强方法及装置",
    "status": 1
  }
}
```

---

### POST /api/v1/specification/{id}/generate
**说明**: AI 生成说明书各章节

**Headers**: Authorization: Bearer {token}

**Response**:
```json
{
  "code": 200,
  "message": "生成任务已提交"
}
```

---

### GET /api/v1/specification/{id}
**说明**: 获取说明书详情

**Headers**: Authorization: Bearer {token}

**Response**:
```json
{
  "code": 200,
  "data": {
    "id": 1,
    "disclosureId": 1,
    "title": "一种基于深度学习的图像增强方法及装置",
    "techDomain": "本发明涉及图像处理领域...",
    "background": "图像增强技术是计算机视觉...",
    "inventionContent": "为解决上述问题，本发明...",
    "drawingsDesc": "图1为...",
    "embodiments": "下面结合附图详细说明...",
    "status": 3
  }
}
```

---

### PUT /api/v1/specification/{id}
**说明**: 更新说明书内容（编辑保存）

**Headers**: Authorization: Bearer {token}

**Request Body**:
```json
{
  "techDomain": "...",
  "background": "...",
  "inventionContent": "...",
  "drawingsDesc": "...",
  "embodiments": "..."
}
```

**Response**:
```json
{ "code": 200, "message": "保存成功" }
```

---

### GET /api/v1/specification/list
**说明**: 分页查询说明书列表

**Headers**: Authorization: Bearer {token}

**Query**: page=0&size=10&disclosureId=1

**Response**:
```json
{
  "code": 200,
  "data": {
    "records": [...],
    "total": 5,
    "current": 0,
    "size": 10
  }
}
```

---

## 前端页面

### 说明书列表页（/dashboard/specification）
- 技术交底筛选下拉框
- 说明书列表（标题、状态、交底标题、创建时间）
- 新建说明书按钮
- 点击行跳转编辑页

### 说明书编辑页（/dashboard/specification/:id）
- 各章节编辑区（富文本）：
  - 技术领域
  - 背景技术
  - 发明内容
  - 附图说明
  - 具体实施方式
- 生成控制栏（生成按钮、状态）
- 保存按钮
- 导出Word按钮

---

## 业务规则
- 生成任务异步执行，前端轮询状态
- 各章节内容支持富文本编辑
- 版本号随保存递增

## 完成标准
- [ ] 新增说明书接口联调通过
- [ ] AI生成接口联调通过
- [ ] 说明书列表页完成
- [ ] 说明书编辑页完成
- [ ] 保存功能生效
- [ ] 导出Word功能生效
