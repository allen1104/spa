---
name: build-module
description: 全栈实现一个模块。用户说"开始开发"、"实现XX模块"时触发。
---

# 全栈模块实现流程

## 准备
1. 读 SPEC.md 中当前模块章节
2. 更新根目录 CLAUDE.md 的"⚡ 当前模块"为本模块名

## 后端实现
3. 创建 Entity（含 @TableLogic 逻辑删除）
4. 创建 Mapper 继承 BaseMapper
5. 创建 Request/Response DTO + MapStruct Converter
6. 实现 Service 接口 + ServiceImpl（含分页、CRUD）
7. 实现 Controller（含 Swagger 注解、权限注解、统一 Result 返回）
8. 运行 `cd backend && mvn compile`，确认 0 错误

## 接口导出
9. 确认后端服务运行中
10. 执行 `curl http://localhost:8080/v3/api-docs > openapi.json`

## 前端实现
11. 执行 `cd frontend && pnpm gen:api`
12. 创建 hooks/use{Module}.ts（useQuery 查询 + useMutation 增删改）
13. 创建列表页（含筛选、分页、操作列）
14. 创建表单组件（含校验、提交、成功后刷新列表）
15. 运行 `pnpm typecheck`，确认 0 错误

## 完成
16. 运行 `docker-compose up -d` 做冒烟测试
17. 更新 CLAUDE.md 模块列表（打勾）
18. 更新 PROGRESS.md