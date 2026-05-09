# 权利要求撰写模块（claims）

所属项目: @SPEC.md
模块状态: ⏳ 未开始
最后更新: 2026-05-09

---

## 功能目标
基于说明书内容，AI 辅助撰写权利要求书，生成独立权利要求（主权利要求）和从属权利要求，支持多层次权利要求结构的构建。

---

## 数据库设计

### claim 表
| 字段           | 类型         | 必填 | 说明                            |
| -------------- | ------------ | ---- | ------------------------------- |
| id             | BIGINT       | 是   | 主键，自增                      |
| specification_id | BIGINT     | 是   | 关联的说明书ID                  |
| agent_id       | BIGINT       | 是   | 负责的专利代理人ID               |
| claim_number   | INT          | 是   | 权利要求编号（1、2、3...）      |
| claim_type     | VARCHAR(20)  | 是   | 类型: INDEPENDENT/DEDPENDENT    |
| parent_id      | BIGINT       | -    | 父权利要求ID（从属时必填）      |
| content        | TEXT         | 是   | 权利要求内容                    |
| reference      | TEXT         | -    | 引用其他权利要求的引用关系       |
| status         | TINYINT      | 是   | 1=草稿 2=生成中 3=已完成 0=异常 |
| created_at     | DATETIME     | -    | 创建时间                        |
| updated_at     | DATETIME     | -    | 更新时间                        |
| is_deleted     | TINYINT      | -    | 逻辑删除，默认0                 |

---

## 后端接口

### POST /api/v1/claims/{specificationId}
**说明**: 初始化权利要求（基于说明书）

**Headers**: Authorization: Bearer {token}

**Response**:
```json
{
  "code": 200,
  "data": {
    "specificationId": 1,
    "message": "权利要求结构已初始化"
  }
}
```

---

### POST /api/v1/claims/{specificationId}/generate
**说明**: AI 生成权利要求

**Headers**: Authorization: Bearer {token}

**Request Body**:
```json
{
  "targetClaims": 10,
  "independents": 1
}
```

**Response**:
```json
{
  "code": 200,
  "message": "生成任务已提交"
}
```

---

### GET /api/v1/claims/{specificationId}
**说明**: 获取权利要求列表

**Headers**: Authorization: Bearer {token}

**Response**:
```json
{
  "code": 200,
  "data": {
    "records": [
      {
        "id": 1,
        "claimNumber": 1,
        "claimType": "INDEPENDENT",
        "content": "一种图像增强方法...",
        "parentId": null
      },
      {
        "id": 2,
        "claimNumber": 2,
        "claimType": "DEPENDENT",
        "content": "如权利要求1所述...",
        "parentId": 1
      }
    ]
  }
}
```

---

### PUT /api/v1/claims/{id}
**说明**: 更新单条权利要求

**Headers**: Authorization: Bearer {token}

**Request Body**:
```json
{
  "content": "如权利要求1所述的图像增强方法，其特征在于..."
}
```

**Response**:
```json
{ "code": 200, "message": "保存成功" }
```

---

### POST /api/v1/claims/{specificationId}/export
**说明**: 导出权利要求书Word

**Headers**: Authorization: Bearer {token}

**Response**: 二进制Word文件流

---

## 前端页面

### 权利要求编辑页（/dashboard/claims/:specificationId）
- 左侧：权利要求树形列表
  - 独立权利要求（主权利要求）
  - 从属权利要求（缩进显示引用关系）
- 右侧：选中权利要求的编辑区
- 生成控制栏（生成按钮、参数配置）
- 导出按钮

### 业务规则
- 生成任务异步执行，前端轮询状态
- 权利要求编号自动维护
- 删除权利要求时自动重新编号

## 完成标准
- [ ] 初始化权利要求接口联调通过
- [ ] AI生成接口联调通过
- [ ] 权利要求树形列表页完成
- [ ] 单条编辑保存功能生效
- [ ] 导出Word功能生效
