# 格式/合规检查模块（review）

所属项目: @SPEC.md
模块状态: ⏳ 未开始
最后更新: 2026-05-09

---

## 功能目标
对生成的说明书和权利要求进行格式检查与法律合规性审查，包括专利法规定的必要内容检查、格式规范检查、权利要求引用关系校验等。

---

## 数据库设计

### review_record 表
| 字段          | 类型         | 必填 | 说明                              |
| ------------- | ------------ | ---- | --------------------------------- |
| id            | BIGINT       | 是   | 主键，自增                        |
| specification_id | BIGINT    | 是   | 关联的说明书ID                    |
| agent_id      | BIGINT       | 是   | 执行检查的代理人ID                |
| check_type    | VARCHAR(50)  | 是   | 检查类型: FORMAT/LEGAL/COMPLETE   |
| check_result  | JSON         | 是   | 检查结果（问题列表）              |
| pass_count    | INT          | 是   | 通过项数量                        |
| fail_count    | INT          | 是   | 失败项数量                        |
| status        | TINYINT      | 是   | 1=通过 0=不通过                   |
| created_at    | DATETIME     | -    | 创建时间                          |
| updated_at    | DATETIME     | -    | 更新时间                          |
| is_deleted    | TINYINT      | -    | 逻辑删除，默认0                    |

---

## 后端接口

### POST /api/v1/review/{specificationId}/check
**说明**: 执行合规检查

**Headers**: Authorization: Bearer {token}

**Request Body**:
```json
{
  "checkTypes": ["FORMAT", "LEGAL", "COMPLETE"]
}
```

**Response**:
```json
{
  "code": 200,
  "data": {
    "recordId": 1,
    "checkResult": {
      "format": [
        { "item": "标题字数", "status": "pass" },
        { "item": "章节完整性", "status": "fail", "message": "缺少'具体实施方式'" }
      ],
      "legal": [...],
      "complete": [...]
    },
    "passCount": 8,
    "failCount": 2,
    "status": 0
  }
}
```

---

### GET /api/v1/review/{specificationId}/history
**说明**: 获取检查历史

**Headers**: Authorization: Bearer {token}

**Response**:
```json
{
  "code": 200,
  "data": {
    "records": [
      {
        "id": 1,
        "checkType": "FORMAT",
        "passCount": 8,
        "failCount": 2,
        "status": 0,
        "createdAt": "2026-05-09T10:00:00Z"
      }
    ]
  }
}
```

---

### GET /api/v1/review/record/{id}
**说明**: 获取检查详情

**Headers**: Authorization: Bearer {token}

**Response**:
```json
{
  "code": 200,
  "data": {
    "id": 1,
    "specificationId": 1,
    "checkType": "FORMAT",
    "checkResult": { ... },
    "passCount": 8,
    "failCount": 2,
    "status": 0
  }
}
```

---

## 前端页面

### 检查面板（集成在说明书/权利要求编辑页）
- 检查类型选择：格式/法律合规/完整性
- 开始检查按钮
- 检查结果展示：
  - 通过项（绿色勾）
  - 失败项（红色叉 + 详细说明）
- 全部通过后显示通过标识

### 检查历史弹窗
- 检查时间、检查类型、通过率
- 点击查看详细结果

---

## 业务规则
- 检查为同步执行，实时返回结果
- 三种检查类型可单独或组合执行
- 检查不通过不影响编辑，允许跳过

## 完成标准
- [ ] 检查接口联调通过
- [ ] 三种检查类型生效
- [ ] 检查结果展示正确
- [ ] 检查历史记录功能生效
