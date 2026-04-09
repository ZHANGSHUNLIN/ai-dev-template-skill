# 快速开始

## 第一步：准备项目信息

在开始之前，整理好你的项目信息：

| 信息项 | 示例 |
|--------|------|
| 项目名称 | my-api |
| 项目类型 | Web服务 / CLI工具 / 库 |
| 技术栈 | Java 17, Spring Boot, PostgreSQL |
| 核心功能 | 用户认证、数据管理、报表生成 |
| 模块划分 | auth, user, report, api |

## 第二步：使用 Skill 生成文档

### 如果你使用 Claude Code

1. 将 `skill.yaml` 复制到你的技能目录
2. 调用命令：

   ```
   /init-dev-specs
   ```

3. 按提示输入项目信息

### 通用方式（任何 AI）

将 `GENERIC-DEVELOPMENT.md` 内容复制给 AI，并在末尾添加项目信息。

## 第三步：手动使用模板（备选方案）

```markdown
## 项目信息
- 项目名称: my-api
- 项目类型: Web服务
- 技术栈: Java 17, Spring Boot, PostgreSQL
- 核心功能: 用户认证、数据管理

## 模块划分
- auth: 认证模块
- user: 用户管理
- report: 报表服务
```

4. Claude 会生成所有文档

### 方式二：使用 Cursor

1. 打开 Cursor
2. 新建文件，粘贴 `GENERIC-DEVELOPMENT.md`
3. 在末尾添加项目信息
4. 选中全部，按 `Cmd+K`（或 `Ctrl+K`）
5. 输入："根据上面的模板生成文档"

### 方式三：使用其他 AI

任何支持长文本的 AI 都可以使用：
- ChatGPT（需要 GPT-4）
- Claude Web
- 其他 AI 编程助手

## 第三步：放入项目

将生成的文件放入项目：

```
your-project/
├── CLAUDE.md                    # 放在根目录
└── docs/
    ├── code-comment-style.md    # 注释规范
    ├── PRD-auth.md              # 认证模块设计
    ├── PRD-user.md              # 用户模块设计
    └── PRD-report.md            # 报表模块设计
```

## 第四步：验证效果

试着让 AI 完成一个任务：

```
实现用户登录功能
```

AI 应该：
1. 参考 PRD-auth.md 的设计
2. 遵守 CLAUDE.md 的规范
3. 使用正确的注释风格

## 进阶用法

### 添加新的 PRD

当项目新增模块时，让 AI 生成对应的 PRD：

```
参考现有的 PRD 格式，为新模块 "payment" 生成 PRD-payment.md
```

### 更新索引

PRD 更新后，同步更新 CLAUDE.md 中的行号索引：

```
重新生成 CLAUDE.md 的章节索引，确保行号正确
```

### 定制规范

根据项目需求，调整 `code-comment-style.md`：

```
添加一条规则：所有 public 方法必须有 Javadoc
```

## 常见问题

### Q: AI 没有参考 PRD 怎么办？

确保：
1. CLAUDE.md 在项目根目录
2. AI 知道要参考文档（Claude Code 自动加载）
3. 索引行号正确

### Q: 行号索引失效了？

PRD 更新后，让 AI 重新生成索引：

```
重新扫描 docs/ 目录，更新 CLAUDE.md 中的章节索引
```

### Q: 文档太多了，token 消耗大？

CLAUDE.md 是入口，只加载核心规则。PRD 按需读取，不会全部加载。