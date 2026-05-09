# 工作流规范

## 全栈单 session 开发顺序
每个模块按以下顺序完成，不要跳步：

1. 读 SPEC.md 对应模块章节
2. 后端：Entity → Mapper → Service → Controller
3. 运行 `mvn compile` 确认编译通过
4. 导出：`curl http://localhost:8080/v3/api-docs > openapi.json`
5. 前端：`pnpm gen:api` 更新类型
6. 前端：API hook → 页面组件
7. 运行 `pnpm typecheck` 确认类型通过
8. 更新 CLAUDE.md 的模块状态（勾选完成）
9. 更新 PROGRESS.md

## 上下文管理
- 上下文到 50% 时立即 dump 进度到 PROGRESS.md，然后 /clear
- 新 session 启动时先读 PROGRESS.md 了解当前状态

## IMPORTANT
- 禁止在没有读 SPEC 的情况下开始写代码
- 每次 /clear 前必须更新 PROGRESS.md
- 后端改了接口必须重新导出 openapi.json 再继续前端