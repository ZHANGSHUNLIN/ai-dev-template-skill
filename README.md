# AI Dev Template Skill

一套让 AI Agent 理解项目、遵守规范、高效开发的 Skill 包。

## 这是什么？

当你用 Claude、Cursor、Copilot 等 AI 编程助手时，它们往往：
- 不了解你的项目结构
- 不遵守你的代码规范
- 每次都要重新解释上下文

**AI Dev Template Skill 解决这个问题。**

它提供一套文档结构，让 AI：
- 理解项目架构和模块关系
- 遵守你的编码规范
- 按需查阅详细设计文档
- 像一个熟悉项目的开发者一样工作

## 核心理念

```
代码说明"做什么"，注释解释"为什么"
文档说明"怎么设计"，模板定义"如何生成"
```

## 平台支持

适用于所有 AI 平台：

| 平台 | 使用方式 |
|------|----------|
| **Claude Code** | CLAUDE.md 放项目根目录，自动加载 |
| **Cursor** | CLAUDE.md 放项目根目录，自动加载 |
| **ChatGPT** | CLAUDE.md 复制到 Custom Instructions |
| **其他 AI** | CLAUDE.md 作为系统提示词使用 |

生成的文档是通用的，一劳永逸。

## 快速开始

### 使用 Skill

1. 复制 `skill.yaml` 到你的技能目录
2. 调用命令：

   ```
   /init-dev-specs
   ```

3. 按提示输入项目信息

   ```
   project_name: my-api
   project_type: Web服务
   tech_stack: Java 17, Spring Boot
   modules: auth, user, api
   ```

4. 自动生成文档，通用适用于所有平台

### 完整包（包含文档和示例）

如果你想查看详细文档或示例，复制整个仓库：

1. 复制全部文件到项目目录
2. 参考 docs/ 和 examples/

### 手动使用模板（备用）

将 `GENERIC-DEVELOPMENT.md` 内容复制给 AI（Claude / Cursor / 其他）

### 2. 填写项目信息

```markdown
## 项目信息
- 项目名称: your-project
- 项目类型: Web服务
- 技术栈: Java, Spring Boot, React
- 核心功能: 用户管理、订单处理

## 模块划分
- user: 用户模块
- order: 订单模块
- api: 接口层
```

### 3. 生成文档

AI 会自动生成：
- `CLAUDE.md` - 入口文档（系统指令）
- `docs/code-comment-style.md` - 注释规范
- `docs/PRD-*.md` - 各模块设计文档

### 4. 放入项目

将生成的文档放入项目根目录，AI 就能自动参考。

## 文档结构

```
your-project/
├── CLAUDE.md              # 入口文档，AI 系统指令
└── docs/
    ├── code-comment-style.md   # 代码注释规范
    ├── PRD-architecture.md     # 架构设计
    ├── PRD-api.md              # API 设计
    └── PRD-*.md                # 其他模块设计
```

## 为什么有效？

| 传统方式 | AI Dev Template Skill |
|----------|---------------------|
| 每次手动解释项目 | 文档持久化，AI 自动参考 |
| 规范靠口头说 | 结构化文档，强制约束 |
| 上下文容易丢失 | 索引 + 按需读取 |
| 复用性差 | 模板化，一键生成 |

## 适用场景

- ✅ 使用 Claude Code / Cursor / Copilot 开发
- ✅ 项目有明确的架构和规范
- ✅ 希望 AI 遵守团队规范
- ✅ 多人协作，需要统一的 AI 行为

## 文件说明

| 文件 | 用途 |
|------|------|
| [GENERIC-DEVELOPMENT.md](GENERIC-DEVELOPMENT.md) | 核心 prompt 模板，给 AI 生成文档 |
| [examples/](examples/) | 完整示例，参考用 |
| [docs/getting-started.md](docs/getting-started.md) | 详细使用指南 |
| [docs/best-practices.md](docs/best-practices.md) | 最佳实践 |
| [docs/why-this-way.md](docs/why-this-way.md) | 设计理念 |

## License

MIT