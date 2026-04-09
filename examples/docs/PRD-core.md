# PRD-core.md

职责: 核心数据模型定义，不涉及存储实现
目标: 统一文件/文件夹的数据结构
依赖: 无

# 文件模型
File
  - ID: string, 唯一标识
  - Name: string, 文件名
  - Path: string, 完整路径
  - Size: int64, 字节大小
  - Modified: time.Time, 修改时间
  - IsDir: bool, 是否文件夹

约束:
  - Path 必须是绝对路径
  - Name 不能包含 `/` 或 `\`
  - Size ≥ 0

# 文件夹模型
Folder
  - 继承 File
  - Children: []File, 子文件列表
  - Count: int, 子文件数量

约束:
  - IsDir 必须为 true
  - Children 可能为空（懒加载）

# 存储位置
Location
  - Type: enum [local, s3, gcs]
  - Path: string, 根路径
  - Config: map[string]string, 存储配置

约束:
  - Type 决定 Config 的必需字段
  - local: 无额外配置
  - s3: bucket, region, credentials
  - gcs: bucket, credentials