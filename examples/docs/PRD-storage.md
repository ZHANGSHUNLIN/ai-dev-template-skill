# PRD-storage.md

职责: 存储层抽象定义，不涉及具体实现
目标: 统一本地和云存储接口
依赖: PRD-core.md

# 接口定义
Storage
  - Read(path string) ([]byte, error)
  - Write(path string, data []byte) error
  - Delete(path string) error
  - List(path string) ([]File, error)
  - Exists(path string) bool
  - Move(src, dst string) error
  - Copy(src, dst string) error

# 本地存储
LocalStorage
  - 实现 Storage 接口
  - 特点: 直接操作文件系统
  - 限制: 不能跨机器访问

配置:
  - RootPath: string, 根目录

# 云存储
CloudStorage
  - 实现 Storage 接口
  - 特点: 通过 API 访问
  - 支持: S3, GCS

配置:
  - Bucket: string
  - Region: string
  - Credentials: credentials

# 存储工厂
StorageFactory
  - Create(config Location) (Storage, error)
  - 根据 Location.Type 创建对应实现

# 错误处理
StorageError
  - NotFound: 文件不存在
  - PermissionDenied: 无权限
  - QuotaExceeded: 存储配额超限
  - NetworkError: 网络错误（仅云存储）