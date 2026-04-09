# CLAUDE.md

# 项目概览
文件管理 CLI 工具 | 本地/云存储统一接口
技术栈: Go 1.21 | Cobra | Viper
模块: core | storage | cmd | config
非目标: GUI 界面 | 数据库操作

# 开发规范

## 需求分类
新功能 | Bugfix | 重构 | 优化 | 测试 | 文档

## 开发流程
规划 → 设计 → 开发 → 测试 → 验收

## 代码规范
命名: 结构体 PascalCase | 方法/变量 camelCase | 常量 UPPER_SNAKE
注释: 详见 docs/code-comment-style.md
错误处理: 统一错误码 + 日志记录

## 测试要求
命名: TestFunctionName_scenario_expectedResult
覆盖率: ≥ 70%

## 验收标准
测试通过 | 覆盖率达标 | 无 TODO/FIXME

# 章节索引

## 核心模型
PRD-core.md: #文件模型(8) #文件夹模型(18) #存储位置(28)

## 存储抽象
PRD-storage.md: #接口定义(8) #本地存储(22) #云存储(45)