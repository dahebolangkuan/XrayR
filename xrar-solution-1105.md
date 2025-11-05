# XrayR 运营平台开发方案

**文档版本**: v1.0  
**创建日期**: 2025-11-05  
**适用场景**: 多实例 XrayR 服务配置与管理

---

## 目录

- [1. 项目概述](#1-项目概述)
- [2. 系统架构设计](#2-系统架构设计)
- [3. 核心功能模块](#3-核心功能模块)
- [4. API 接口设计](#4-api-接口设计)
- [5. 数据模型设计](#5-数据模型设计)
- [6. 配置管理方案](#6-配置管理方案)
- [7. 技术实现方案](#7-技术实现方案)
- [8. MVP 开发计划](#8-mvp-开发计划)
- [9. 部署与运维](#9-部署与运维)

---

## 1. 项目概述

### 1.1 背景

基于 XrayR 的架构分析，XrayR 支持多面板对接、多协议配置、多节点管理。运营平台需要提供统一的配置管理界面，简化 XrayR 实例的配置和监控流程。

### 1.2 目标

构建一个**最小可用、极简好用**的运营平台，实现：

1. **多实例管理**: 统一管理多个 XrayR 实例
2. **配置生成**: 通过 UI 生成符合 XrayR 规范的配置文件
3. **配置验证**: 实时校验配置的正确性和完整性
4. **配置对比**: 比较不同实例或版本间的配置差异
5. **配置下发**: 将配置推送到 XrayR 实例并重启服务

### 1.3 核心价值

- **降低运维复杂度**: 图形化配置替代手工编辑 YAML
- **减少配置错误**: 实时验证、智能提示
- **提升管理效率**: 批量操作、配置模板、快速复制
- **增强可观测性**: 配置历史、变更追踪、对比分析

---

## 2. 系统架构设计

### 2.1 整体架构

```
┌─────────────────────────────────────────────────────────┐
│                     前端 Web UI                          │
│              (React + Ant Design / Vue3 + Element Plus)  │
└────────────────────┬────────────────────────────────────┘
                     │ REST API
┌────────────────────▼────────────────────────────────────┐
│                   后端 API 服务                          │
│              (Go / Python FastAPI / Node.js Express)     │
│  ┌──────────┬──────────┬──────────┬───────────────────┐ │
│  │实例管理  │配置管理  │验证引擎  │ 对比&历史管理    │ │
│  └──────────┴──────────┴──────────┴───────────────────┘ │
└────────────────────┬────────────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
┌───────▼──────┐ ┌──▼──────┐ ┌──▼─────────────┐
│  数据库      │ │ 配置存储 │ │ XrayR 实例集群│
│ (PostgreSQL/ │ │ (文件/DB)│ │ (SSH/API访问) │
│  MySQL/SQLite)│ └─────────┘ └───────────────┘
└──────────────┘
```

### 2.2 技术栈选型

#### 2.2.1 前端技术栈 (推荐方案)

- **框架**: React 18 + TypeScript
- **UI 组件库**: Ant Design 5.x
- **状态管理**: Zustand / Redux Toolkit
- **HTTP 客户端**: Axios
- **表单验证**: React Hook Form + Yup
- **代码编辑器**: Monaco Editor (配置编辑)
- **Diff 工具**: react-diff-viewer (配置对比)

#### 2.2.2 后端技术栈 (推荐方案)

- **语言**: Go 1.21+
- **Web 框架**: Gin / Fiber
- **ORM**: GORM
- **配置解析**: Viper (与 XrayR 保持一致)
- **YAML 处理**: gopkg.in/yaml.v3
- **验证库**: go-playground/validator
- **SSH 客户端**: golang.org/x/crypto/ssh

#### 2.2.3 数据库

- **开发/小规模**: SQLite
- **生产环境**: PostgreSQL / MySQL

### 2.3 部署架构

```
┌──────────────────────────────────────────────────┐
│               Nginx (反向代理 + SSL)             │
└─────────────┬────────────────────────────────────┘
              │
    ┌─────────┴─────────┐
    │                   │
┌───▼──────────┐  ┌────▼────────────┐
│  前端静态文件 │  │  后端 API 服务  │
│  (dist/)     │  │  (Port: 8080)   │
└──────────────┘  └─────────┬───────┘
                            │
                    ┌───────┴────────┐
                    │   数据库服务    │
                    │  (Port: 5432)  │
                    └────────────────┘
```

---

## 3. 核心功能模块

### 3.1 实例管理模块

#### 功能清单

1. **实例注册**
   - 添加 XrayR 实例信息 (IP、端口、SSH 凭证)
   - 验证连接可用性
   - 自动探测已安装的 XrayR 版本

2. **实例列表**
   - 显示所有已注册实例
   - 实例状态监控 (在线/离线)
   - 快速操作 (启动/停止/重启/删除)

3. **实例分组**
   - 按环境分组 (生产/测试/开发)
   - 按地域分组 (国内/国外)
   - 自定义标签

#### 数据模型

```go
type Instance struct {
    ID          uint      `json:"id" gorm:"primaryKey"`
    Name        string    `json:"name" gorm:"uniqueIndex;not null"`
    Host        string    `json:"host" gorm:"not null"`
    SSHPort     int       `json:"ssh_port" gorm:"default:22"`
    SSHUser     string    `json:"ssh_user" gorm:"not null"`
    SSHPassword string    `json:"-" gorm:"column:ssh_password"` // 加密存储
    SSHKeyPath  string    `json:"ssh_key_path"`
    ConfigPath  string    `json:"config_path" gorm:"default:/etc/XrayR/config.yml"`
    Status      string    `json:"status" gorm:"default:unknown"` // online/offline/unknown
    Version     string    `json:"version"`
    Tags        []string  `json:"tags" gorm:"type:json"`
    CreatedAt   time.Time `json:"created_at"`
    UpdatedAt   time.Time `json:"updated_at"`
}
```

### 3.2 配置管理模块

#### 功能清单

1. **配置创建**
   - 表单式配置生成
   - 向导式配置流程 (新手模式)
   - 模板复制创建

2. **配置编辑**
   - 图形化配置编辑器
   - YAML 源码编辑模式
   - 双栏对比编辑

3. **配置模板**
   - 预设常用配置模板
   - 自定义模板保存
   - 模板分享与导入

4. **配置版本**
   - 自动保存配置历史
   - 版本回退功能
   - 变更记录追踪

#### 核心配置表单设计

基于 XrayR 配置结构,设计分层表单:

**第一层: 基础配置**
```yaml
日志配置:
  - 日志级别: [none, error, warning, info, debug]
  - 访问日志路径
  - 错误日志路径

连接配置:
  - 握手超时: 4s
  - 连接空闲超时: 30s
  - 上行关闭等待: 2s
  - 下行关闭等待: 4s
  - 缓冲区大小: 64KB
```

**第二层: 节点配置**
```yaml
节点列表: (可添加多个)
  - 面板类型: [SSpanel, NewV2Board, PMPanel, ProxyPanel, V2RaySocks, GoV2Panel, BunPanel]
  - API 配置:
      * API 地址
      * API 密钥
      * 节点 ID
      * 节点类型: [V2ray, Trojan, Shadowsocks]
      * 超时时间
      * 启用 VLESS
      * VLESS 流控模式
  - 控制器配置:
      * 监听 IP
      * 发送 IP
      * 更新周期
      * DNS 配置
      * 证书配置
      * REALITY 配置 (可选)
```

### 3.3 验证引擎模块

#### 验证规则

1. **语法验证**
   - YAML 格式正确性
   - JSON 格式正确性 (DNS/路由配置)
   - 必填字段检查

2. **语义验证**
   - 端口范围检查 (1-65535)
   - IP 地址格式验证
   - 域名格式验证
   - 证书路径存在性检查

3. **逻辑验证**
   - TLS 配置与协议匹配 (Trojan 必须启用 TLS)
   - REALITY 配置完整性 (启用 REALITY 时检查必需参数)
   - 端口冲突检测 (同一实例不同节点端口不冲突)
   - API 类型与节点类型匹配

4. **安全验证**
   - 密钥强度检查
   - 证书有效期检查
   - 敏感信息脱敏提示

#### 验证示例

```go
type ConfigValidator struct {
    rules []ValidationRule
}

type ValidationRule interface {
    Validate(config *XrayRConfig) []ValidationError
}

type ValidationError struct {
    Field    string `json:"field"`
    Message  string `json:"message"`
    Level    string `json:"level"` // error, warning, info
    Location string `json:"location"` // 配置中的位置路径
}

// 端口验证规则
type PortValidator struct{}

func (v *PortValidator) Validate(config *XrayRConfig) []ValidationError {
    var errors []ValidationError
    portMap := make(map[int]string)
    
    for i, node := range config.Nodes {
        if node.ApiConfig.NodeType == "" {
            errors = append(errors, ValidationError{
                Field:    fmt.Sprintf("Nodes[%d].ApiConfig.NodeType", i),
                Message:  "节点类型不能为空",
                Level:    "error",
                Location: fmt.Sprintf("Nodes[%d]", i),
            })
        }
        
        // 检查端口冲突 (需要从面板获取实际端口,这里简化处理)
        // 实际实现中需要调用 GetNodeInfo 获取端口信息
    }
    
    return errors
}
```

### 3.4 配置对比模块

#### 功能设计

1. **实例间对比**
   - 选择两个实例进行配置对比
   - 高亮显示差异部分
   - 差异分类 (新增/删除/修改)

2. **版本对比**
   - 同一实例不同历史版本对比
   - 显示变更时间和操作人
   - 快速回退到历史版本

3. **模板对比**
   - 当前配置与标准模板对比
   - 检测配置偏离度
   - 推荐优化建议

#### 对比算法

```go
type ConfigDiff struct {
    Path      string      `json:"path"`      // 配置路径 如 Nodes[0].ApiConfig.ApiHost
    Type      string      `json:"type"`      // added, removed, modified
    OldValue  interface{} `json:"old_value"`
    NewValue  interface{} `json:"new_value"`
}

func CompareConfigs(config1, config2 *XrayRConfig) []ConfigDiff {
    // 使用深度对比算法
    // 1. 将配置展平为 key-value 对
    // 2. 逐项对比
    // 3. 标记差异类型
    // 4. 返回差异列表
}
```

#### UI 展示

- **并排对比视图**: 左右分栏显示两个配置
- **统一视图**: 单栏显示,差异部分标记颜色
  - 绿色: 新增
  - 红色: 删除
  - 黄色: 修改
- **差异统计**: 显示新增/删除/修改的数量
- **快速定位**: 点击差异项跳转到对应位置

---

## 4. API 接口设计

### 4.1 实例管理 API

#### 创建实例
```http
POST /api/v1/instances
Content-Type: application/json

{
  "name": "prod-node-1",
  "host": "192.168.1.100",
  "ssh_port": 22,
  "ssh_user": "root",
  "ssh_password": "encrypted_password",
  "ssh_key_path": "/path/to/key",
  "config_path": "/etc/XrayR/config.yml",
  "tags": ["production", "asia"]
}

Response:
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 1,
    "name": "prod-node-1",
    "status": "online",
    "version": "0.9.0",
    ...
  }
}
```

#### 获取实例列表
```http
GET /api/v1/instances?page=1&size=20&tags=production

Response:
{
  "code": 0,
  "message": "success",
  "data": {
    "total": 50,
    "items": [
      {
        "id": 1,
        "name": "prod-node-1",
        "host": "192.168.1.100",
        "status": "online",
        "version": "0.9.0",
        "tags": ["production", "asia"],
        "created_at": "2025-11-01T10:00:00Z"
      }
    ]
  }
}
```

#### 测试实例连接
```http
POST /api/v1/instances/{id}/test

Response:
{
  "code": 0,
  "message": "success",
  "data": {
    "ssh_accessible": true,
    "xrayr_installed": true,
    "xrayr_version": "0.9.0",
    "config_exists": true,
    "xrayr_running": true
  }
}
```

#### 控制实例服务
```http
POST /api/v1/instances/{id}/control
Content-Type: application/json

{
  "action": "restart"  // start, stop, restart
}

Response:
{
  "code": 0,
  "message": "XrayR service restarted successfully",
  "data": {
    "status": "online",
    "pid": 12345
  }
}
```

### 4.2 配置管理 API

#### 获取实例配置
```http
GET /api/v1/instances/{id}/config

Response:
{
  "code": 0,
  "message": "success",
  "data": {
    "config": {
      "Log": {...},
      "Nodes": [...]
    },
    "version": 5,
    "updated_at": "2025-11-05T10:00:00Z"
  }
}
```

#### 更新实例配置
```http
PUT /api/v1/instances/{id}/config
Content-Type: application/json

{
  "config": {
    "Log": {...},
    "Nodes": [...]
  },
  "auto_restart": true  // 是否自动重启服务
}

Response:
{
  "code": 0,
  "message": "Configuration updated successfully",
  "data": {
    "version": 6,
    "validation_errors": [],
    "restarted": true
  }
}
```

#### 验证配置
```http
POST /api/v1/config/validate
Content-Type: application/json

{
  "config": {
    "Log": {...},
    "Nodes": [...]
  }
}

Response:
{
  "code": 0,
  "message": "success",
  "data": {
    "valid": false,
    "errors": [
      {
        "field": "Nodes[0].ApiConfig.NodeType",
        "message": "节点类型不能为空",
        "level": "error",
        "location": "Nodes[0]"
      }
    ],
    "warnings": [
      {
        "field": "Log.Level",
        "message": "建议在生产环境使用 warning 或 error 级别",
        "level": "warning"
      }
    ]
  }
}
```

#### 对比配置
```http
POST /api/v1/config/compare
Content-Type: application/json

{
  "source": "instance",  // instance, version, template
  "source_id": 1,
  "target": "instance",
  "target_id": 2
}

Response:
{
  "code": 0,
  "message": "success",
  "data": {
    "diffs": [
      {
        "path": "Nodes[0].ApiConfig.ApiHost",
        "type": "modified",
        "old_value": "https://panel1.example.com",
        "new_value": "https://panel2.example.com"
      }
    ],
    "summary": {
      "added": 2,
      "removed": 1,
      "modified": 5
    }
  }
}
```

### 4.3 模板管理 API

#### 获取模板列表
```http
GET /api/v1/templates?category=all

Response:
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [
      {
        "id": 1,
        "name": "SSPanel + V2ray + WebSocket + TLS",
        "description": "适用于 SSPanel 面板的 V2ray WebSocket+TLS 配置",
        "category": "v2ray",
        "config": {...},
        "created_at": "2025-11-01T10:00:00Z"
      }
    ]
  }
}
```

#### 应用模板到实例
```http
POST /api/v1/instances/{id}/apply-template
Content-Type: application/json

{
  "template_id": 1,
  "overrides": {
    "Nodes[0].ApiConfig.ApiHost": "https://my-panel.com",
    "Nodes[0].ApiConfig.ApiKey": "my-api-key"
  }
}

Response:
{
  "code": 0,
  "message": "Template applied successfully",
  "data": {
    "config": {...},
    "validation_errors": []
  }
}
```

### 4.4 历史记录 API

#### 获取配置历史
```http
GET /api/v1/instances/{id}/config/history?page=1&size=10

Response:
{
  "code": 0,
  "message": "success",
  "data": {
    "total": 25,
    "items": [
      {
        "version": 5,
        "config": {...},
        "created_by": "admin",
        "created_at": "2025-11-05T10:00:00Z",
        "comment": "更新证书配置"
      }
    ]
  }
}
```

#### 回退到历史版本
```http
POST /api/v1/instances/{id}/config/rollback
Content-Type: application/json

{
  "version": 3
}

Response:
{
  "code": 0,
  "message": "Configuration rolled back to version 3",
  "data": {
    "current_version": 6,
    "config": {...}
  }
}
```

---

## 5. 数据模型设计

### 5.1 实例表 (instances)

```sql
CREATE TABLE instances (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) UNIQUE NOT NULL,
    host VARCHAR(255) NOT NULL,
    ssh_port INTEGER DEFAULT 22,
    ssh_user VARCHAR(50) NOT NULL,
    ssh_password TEXT,  -- 加密存储
    ssh_key_path VARCHAR(255),
    config_path VARCHAR(255) DEFAULT '/etc/XrayR/config.yml',
    status VARCHAR(20) DEFAULT 'unknown',
    version VARCHAR(20),
    tags JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_instances_status ON instances(status);
CREATE INDEX idx_instances_tags ON instances USING gin(tags);
```

### 5.2 配置表 (configurations)

```sql
CREATE TABLE configurations (
    id SERIAL PRIMARY KEY,
    instance_id INTEGER REFERENCES instances(id) ON DELETE CASCADE,
    version INTEGER NOT NULL,
    config JSONB NOT NULL,  -- 存储完整配置
    created_by VARCHAR(50),
    comment TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(instance_id, version)
);

CREATE INDEX idx_configs_instance ON configurations(instance_id);
CREATE INDEX idx_configs_created_at ON configurations(created_at);
```

### 5.3 模板表 (templates)

```sql
CREATE TABLE templates (
    id SERIAL PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    category VARCHAR(50),
    config JSONB NOT NULL,
    is_public BOOLEAN DEFAULT false,
    created_by VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_templates_category ON templates(category);
```

### 5.4 用户表 (users)

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) DEFAULT 'viewer',  -- admin, editor, viewer
    email VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP
);
```

### 5.5 操作日志表 (audit_logs)

```sql
CREATE TABLE audit_logs (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    action VARCHAR(50) NOT NULL,  -- create, update, delete, restart, etc.
    resource_type VARCHAR(50),  -- instance, config, template
    resource_id INTEGER,
    details JSONB,
    ip_address VARCHAR(45),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_audit_logs_user ON audit_logs(user_id);
CREATE INDEX idx_audit_logs_created_at ON audit_logs(created_at);
```

---

## 6. 配置管理方案

### 6.1 配置生成流程

```
用户填写表单
    ↓
前端验证
    ↓
提交到后端
    ↓
后端验证 (ValidationEngine)
    ↓
生成 YAML 配置
    ↓
存储到数据库 (版本化)
    ↓
推送到实例 (通过 SSH)
    ↓
重启 XrayR 服务
    ↓
验证服务状态
```

### 6.2 配置模板系统

#### 预设模板类型

1. **SSPanel 模板**
   - V2ray + TCP
   - V2ray + WebSocket + TLS
   - V2ray + gRPC + TLS
   - Trojan + TCP + TLS
   - Shadowsocks

2. **NewV2Board 模板**
   - VLESS + REALITY
   - VLESS + Vision + TLS
   - Trojan + WebSocket + TLS

3. **通用模板**
   - 多节点配置模板
   - 证书自动管理模板
   - 设备限制模板
   - 流量审计模板

#### 模板变量替换

模板支持变量占位符:

```yaml
Nodes:
  - PanelType: "{{PANEL_TYPE}}"
    ApiConfig:
      ApiHost: "{{API_HOST}}"
      ApiKey: "{{API_KEY}}"
      NodeID: {{NODE_ID}}
      NodeType: "{{NODE_TYPE}}"
    ControllerConfig:
      CertConfig:
        CertDomain: "{{CERT_DOMAIN}}"
        Email: "{{EMAIL}}"
```

用户填写变量值后,系统自动替换生成最终配置。

### 6.3 配置验证策略

#### 三级验证

1. **前端实时验证**
   - 字段格式检查
   - 必填项提示
   - 联动字段验证

2. **后端完整验证**
   - 语法验证
   - 语义验证
   - 逻辑验证

3. **实例部署前验证**
   - 端口可用性检查
   - 证书文件存在性
   - 面板 API 连通性

#### 验证规则配置化

```json
{
  "validation_rules": [
    {
      "field": "Nodes[*].ApiConfig.ApiHost",
      "type": "url",
      "required": true,
      "message": "API 地址必须是有效的 URL"
    },
    {
      "field": "Nodes[*].ApiConfig.NodeType",
      "type": "enum",
      "values": ["V2ray", "Trojan", "Shadowsocks"],
      "required": true
    },
    {
      "field": "Nodes[*].ControllerConfig.CertConfig.CertMode",
      "type": "enum",
      "values": ["none", "file", "http", "tls", "dns"],
      "required": true,
      "depends_on": {
        "field": "Nodes[*].ApiConfig.NodeType",
        "value": "Trojan",
        "constraint": "must_not_be_none"
      }
    }
  ]
}
```

### 6.4 配置下发机制

#### SSH 方式 (推荐)

```go
type ConfigDeployer struct {
    sshClient *ssh.Client
}

func (d *ConfigDeployer) Deploy(instance *Instance, config string) error {
    // 1. 建立 SSH 连接
    client, err := d.connect(instance)
    if err != nil {
        return err
    }
    defer client.Close()
    
    // 2. 备份当前配置
    if err := d.backupConfig(client, instance.ConfigPath); err != nil {
        return err
    }
    
    // 3. 写入新配置
    if err := d.writeConfig(client, instance.ConfigPath, config); err != nil {
        return err
    }
    
    // 4. 验证配置语法 (可选)
    // ./XrayR -c /etc/XrayR/config.yml -test
    
    // 5. 重启服务
    if err := d.restartService(client); err != nil {
        // 失败时恢复备份
        d.restoreConfig(client, instance.ConfigPath)
        return err
    }
    
    // 6. 检查服务状态
    return d.checkServiceStatus(client)
}
```

#### API 方式 (未来扩展)

若 XrayR 提供 HTTP API,可直接调用:

```go
POST http://{instance_host}:9999/api/config
Authorization: Bearer {token}

{
  "config": {...}
}
```

---

## 7. 技术实现方案

### 7.1 后端实现 (Go)

#### 项目结构

```
xrayr-admin/
├── cmd/
│   └── server/
│       └── main.go
├── internal/
│   ├── api/              # HTTP handlers
│   │   ├── instance.go
│   │   ├── config.go
│   │   └── template.go
│   ├── model/            # 数据模型
│   │   ├── instance.go
│   │   ├── config.go
│   │   └── template.go
│   ├── service/          # 业务逻辑
│   │   ├── instance.go
│   │   ├── config.go
│   │   ├── validator.go
│   │   └── deployer.go
│   ├── repository/       # 数据访问
│   │   ├── instance.go
│   │   └── config.go
│   └── pkg/              # 工具包
│       ├── ssh/
│       ├── yaml/
│       └── diff/
├── web/                  # 前端代码
├── configs/              # 配置文件
│   └── config.yaml
├── migrations/           # 数据库迁移
└── go.mod
```

#### 核心代码示例

**配置验证器**:

```go
package service

import (
    "fmt"
    "regexp"
    "gopkg.in/yaml.v3"
)

type ConfigValidator struct {
    rules []ValidationRule
}

func NewConfigValidator() *ConfigValidator {
    return &ConfigValidator{
        rules: []ValidationRule{
            &RequiredFieldRule{},
            &PortRangeRule{},
            &URLFormatRule{},
            &TLSRequirementRule{},
        },
    }
}

func (v *ConfigValidator) Validate(configYAML string) ([]ValidationError, error) {
    var config XrayRConfig
    if err := yaml.Unmarshal([]byte(configYAML), &config); err != nil {
        return nil, fmt.Errorf("invalid YAML syntax: %w", err)
    }
    
    var errors []ValidationError
    for _, rule := range v.rules {
        errs := rule.Validate(&config)
        errors = append(errors, errs...)
    }
    
    return errors, nil
}

// URL 格式验证规则
type URLFormatRule struct{}

func (r *URLFormatRule) Validate(config *XrayRConfig) []ValidationError {
    var errors []ValidationError
    urlPattern := regexp.MustCompile(`^https?://`)
    
    for i, node := range config.Nodes {
        if !urlPattern.MatchString(node.ApiConfig.ApiHost) {
            errors = append(errors, ValidationError{
                Field:    fmt.Sprintf("Nodes[%d].ApiConfig.ApiHost", i),
                Message:  "API 地址必须以 http:// 或 https:// 开头",
                Level:    "error",
                Location: fmt.Sprintf("Nodes[%d]", i),
            })
        }
    }
    
    return errors
}
```

**SSH 部署器**:

```go
package service

import (
    "fmt"
    "golang.org/x/crypto/ssh"
    "time"
)

type SSHDeployer struct {
    timeout time.Duration
}

func NewSSHDeployer() *SSHDeployer {
    return &SSHDeployer{
        timeout: 30 * time.Second,
    }
}

func (d *SSHDeployer) Deploy(instance *Instance, configContent string) error {
    // 建立 SSH 连接
    config := &ssh.ClientConfig{
        User: instance.SSHUser,
        Auth: []ssh.AuthMethod{
            ssh.Password(instance.SSHPassword),
        },
        HostKeyCallback: ssh.InsecureIgnoreHostKey(),
        Timeout:         d.timeout,
    }
    
    addr := fmt.Sprintf("%s:%d", instance.Host, instance.SSHPort)
    client, err := ssh.Dial("tcp", addr, config)
    if err != nil {
        return fmt.Errorf("SSH connection failed: %w", err)
    }
    defer client.Close()
    
    // 备份原配置
    backupPath := instance.ConfigPath + ".backup"
    if err := d.executeCommand(client, fmt.Sprintf("cp %s %s", instance.ConfigPath, backupPath)); err != nil {
        return fmt.Errorf("backup failed: %w", err)
    }
    
    // 写入新配置
    writeCmd := fmt.Sprintf("cat > %s << 'EOF'\n%s\nEOF", instance.ConfigPath, configContent)
    if err := d.executeCommand(client, writeCmd); err != nil {
        return fmt.Errorf("write config failed: %w", err)
    }
    
    // 重启 XrayR 服务
    if err := d.executeCommand(client, "systemctl restart XrayR"); err != nil {
        // 恢复备份
        d.executeCommand(client, fmt.Sprintf("cp %s %s", backupPath, instance.ConfigPath))
        return fmt.Errorf("restart service failed: %w", err)
    }
    
    // 等待服务启动
    time.Sleep(2 * time.Second)
    
    // 检查服务状态
    if err := d.executeCommand(client, "systemctl is-active XrayR"); err != nil {
        return fmt.Errorf("service is not running: %w", err)
    }
    
    return nil
}

func (d *SSHDeployer) executeCommand(client *ssh.Client, cmd string) error {
    session, err := client.NewSession()
    if err != nil {
        return err
    }
    defer session.Close()
    
    return session.Run(cmd)
}
```

### 7.2 前端实现 (React)

#### 项目结构

```
web/
├── src/
│   ├── components/
│   │   ├── InstanceList/
│   │   ├── ConfigEditor/
│   │   ├── ConfigDiff/
│   │   └── TemplateSelector/
│   ├── pages/
│   │   ├── Dashboard/
│   │   ├── Instances/
│   │   ├── Configurations/
│   │   └── Templates/
│   ├── services/
│   │   ├── api.ts
│   │   ├── instance.ts
│   │   └── config.ts
│   ├── types/
│   │   ├── instance.ts
│   │   └── config.ts
│   ├── utils/
│   │   ├── validator.ts
│   │   └── formatter.ts
│   ├── App.tsx
│   └── main.tsx
├── package.json
└── vite.config.ts
```

#### 配置编辑器组件示例

```tsx
import React, { useState } from 'react';
import { Form, Input, Select, Button, message } from 'antd';
import MonacoEditor from '@monaco-editor/react';
import { validateConfig } from '../services/api';

interface ConfigEditorProps {
  instanceId: number;
  initialConfig?: string;
  onSave: (config: string) => void;
}

export const ConfigEditor: React.FC<ConfigEditorProps> = ({
  instanceId,
  initialConfig = '',
  onSave
}) => {
  const [mode, setMode] = useState<'form' | 'yaml'>('form');
  const [config, setConfig] = useState(initialConfig);
  const [errors, setErrors] = useState([]);
  const [form] = Form.useForm();

  const handleValidate = async () => {
    try {
      const result = await validateConfig(config);
      if (result.data.valid) {
        message.success('配置验证通过');
        setErrors([]);
      } else {
        setErrors(result.data.errors);
        message.error(`发现 ${result.data.errors.length} 个错误`);
      }
    } catch (error) {
      message.error('验证失败');
    }
  };

  const handleSave = async () => {
    await handleValidate();
    if (errors.length === 0) {
      onSave(config);
    }
  };

  return (
    <div className="config-editor">
      <div className="toolbar">
        <Button.Group>
          <Button 
            type={mode === 'form' ? 'primary' : 'default'}
            onClick={() => setMode('form')}
          >
            表单模式
          </Button>
          <Button 
            type={mode === 'yaml' ? 'primary' : 'default'}
            onClick={() => setMode('yaml')}
          >
            YAML 模式
          </Button>
        </Button.Group>
        <Button onClick={handleValidate}>验证配置</Button>
        <Button type="primary" onClick={handleSave}>保存配置</Button>
      </div>

      {mode === 'form' ? (
        <Form form={form} layout="vertical">
          {/* 表单字段 */}
        </Form>
      ) : (
        <MonacoEditor
          height="600px"
          language="yaml"
          value={config}
          onChange={(value) => setConfig(value || '')}
          options={{
            minimap: { enabled: false },
            scrollBeyondLastLine: false,
          }}
        />
      )}

      {errors.length > 0 && (
        <div className="validation-errors">
          {errors.map((err, idx) => (
            <div key={idx} className={`error-item error-${err.level}`}>
              <strong>{err.field}:</strong> {err.message}
            </div>
          ))}
        </div>
      )}
    </div>
  );
};
```

#### 配置对比组件

```tsx
import React from 'react';
import ReactDiffViewer from 'react-diff-viewer';

interface ConfigDiffViewerProps {
  oldConfig: string;
  newConfig: string;
  oldTitle?: string;
  newTitle?: string;
}

export const ConfigDiffViewer: React.FC<ConfigDiffViewerProps> = ({
  oldConfig,
  newConfig,
  oldTitle = '原配置',
  newTitle = '新配置'
}) => {
  return (
    <div className="config-diff-viewer">
      <ReactDiffViewer
        oldValue={oldConfig}
        newValue={newConfig}
        splitView={true}
        leftTitle={oldTitle}
        rightTitle={newTitle}
        showDiffOnly={false}
      />
    </div>
  );
};
```

### 7.3 数据库设计实现

#### 迁移脚本 (使用 GORM AutoMigrate)

```go
package main

import (
    "gorm.io/driver/postgres"
    "gorm.io/gorm"
)

func InitDB() (*gorm.DB, error) {
    dsn := "host=localhost user=xrayr password=password dbname=xrayr_admin port=5432 sslmode=disable"
    db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
    if err != nil {
        return nil, err
    }
    
    // 自动迁移
    db.AutoMigrate(
        &Instance{},
        &Configuration{},
        &Template{},
        &User{},
        &AuditLog{},
    )
    
    return db, nil
}
```

---

## 8. MVP 开发计划

### 8.1 阶段划分

#### 第一阶段: 核心功能 (2 周)

**目标**: 实现基本的实例管理和配置编辑

- [ ] 后端基础框架搭建
  - [ ] 项目结构初始化
  - [ ] 数据库模型设计
  - [ ] API 路由定义
- [ ] 实例管理功能
  - [ ] 添加/编辑/删除实例
  - [ ] 实例列表展示
  - [ ] SSH 连接测试
- [ ] 配置管理基础
  - [ ] 获取实例配置
  - [ ] YAML 编辑器集成
  - [ ] 配置保存功能
- [ ] 前端基础框架
  - [ ] React + Ant Design 环境搭建
  - [ ] 路由配置
  - [ ] 基本页面布局

#### 第二阶段: 验证与部署 (1.5 周)

**目标**: 实现配置验证和自动部署

- [ ] 配置验证引擎
  - [ ] 语法验证
  - [ ] 语义验证
  - [ ] 前端实时验证提示
- [ ] SSH 部署功能
  - [ ] 配置文件推送
  - [ ] 服务重启控制
  - [ ] 部署状态反馈
- [ ] 表单式配置编辑
  - [ ] 节点配置表单
  - [ ] API 配置表单
  - [ ] 证书配置表单

#### 第三阶段: 模板与对比 (1 周)

**目标**: 提供模板支持和配置对比

- [ ] 配置模板功能
  - [ ] 预设模板加载
  - [ ] 模板应用到实例
  - [ ] 自定义模板保存
- [ ] 配置对比功能
  - [ ] 实例间配置对比
  - [ ] Diff 可视化展示
  - [ ] 对比结果导出

#### 第四阶段: 完善与优化 (1.5 周)

**目标**: 增强用户体验,完善系统功能

- [ ] 配置历史管理
  - [ ] 历史版本列表
  - [ ] 版本对比
  - [ ] 配置回退
- [ ] 用户权限管理
  - [ ] 用户登录/认证
  - [ ] 角色权限控制
- [ ] 操作审计日志
- [ ] 系统设置与监控
  - [ ] 实例状态监控
  - [ ] 批量操作
- [ ] 文档与帮助
  - [ ] 使用文档
  - [ ] 配置示例
  - [ ] 在线帮助

### 8.2 技术债务管理

- 单元测试覆盖率 > 60%
- API 文档自动生成 (Swagger)
- 代码质量检查 (golangci-lint)
- 前端代码规范 (ESLint + Prettier)

### 8.3 里程碑

- **M1 (2周)**: MVP 核心功能完成,可进行内部测试
- **M2 (3.5周)**: 完整功能实现,Beta 版本发布
- **M3 (5周)**: 优化完善,正式版本发布

---

## 9. 部署与运维

### 9.1 部署方案

#### 单机部署 (推荐小规模使用)

```bash
# 1. 安装依赖
sudo apt update
sudo apt install -y postgresql nginx

# 2. 创建数据库
sudo -u postgres createdb xrayr_admin

# 3. 部署后端
cd /opt/xrayr-admin
./xrayr-admin-server -c config.yaml

# 4. 部署前端
sudo cp -r web/dist/* /var/www/xrayr-admin/

# 5. 配置 Nginx
sudo nano /etc/nginx/sites-available/xrayr-admin
# 配置反向代理

# 6. 启动服务
sudo systemctl start xrayr-admin
sudo systemctl enable xrayr-admin
```

#### Docker 部署 (推荐)

**docker-compose.yml**:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: xrayr_admin
      POSTGRES_USER: xrayr
      POSTGRES_PASSWORD: your_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - xrayr-net

  backend:
    build: .
    ports:
      - "8080:8080"
    environment:
      DATABASE_URL: postgres://xrayr:your_password@postgres:5432/xrayr_admin
    depends_on:
      - postgres
    networks:
      - xrayr-net

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./web/dist:/usr/share/nginx/html
      - ./certs:/etc/nginx/certs
    depends_on:
      - backend
    networks:
      - xrayr-net

volumes:
  postgres_data:

networks:
  xrayr-net:
```

**Dockerfile**:

```dockerfile
# 构建阶段
FROM golang:1.21-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o xrayr-admin cmd/server/main.go

# 运行阶段
FROM alpine:latest

RUN apk --no-cache add ca-certificates openssh-client

WORKDIR /root/
COPY --from=builder /app/xrayr-admin .
COPY configs/config.yaml ./configs/

EXPOSE 8080

CMD ["./xrayr-admin", "-c", "configs/config.yaml"]
```

### 9.2 配置文件示例

**config.yaml**:

```yaml
server:
  port: 8080
  mode: release  # debug, release

database:
  driver: postgres
  host: localhost
  port: 5432
  username: xrayr
  password: your_password
  database: xrayr_admin
  max_idle_conns: 10
  max_open_conns: 100

security:
  jwt_secret: your_jwt_secret_key
  session_timeout: 3600  # seconds

ssh:
  default_timeout: 30  # seconds
  max_connections: 10

logging:
  level: info  # debug, info, warn, error
  output: stdout  # stdout, file
  file_path: /var/log/xrayr-admin/app.log
```

### 9.3 安全建议

1. **数据加密**
   - SSH 密码使用 AES 加密存储
   - 数据库连接使用 SSL
   - JWT Token 签名

2. **访问控制**
   - 强制 HTTPS
   - IP 白名单 (可选)
   - 基于角色的权限控制 (RBAC)

3. **审计日志**
   - 记录所有配置变更
   - 记录所有实例操作
   - 登录/登出日志

4. **备份策略**
   - 数据库定期备份
   - 配置文件版本化存储
   - 支持快速恢复

### 9.4 监控与告警

#### 监控指标

- 实例在线状态
- API 响应时间
- 数据库连接池状态
- 配置部署成功率

#### 告警策略

- 实例离线告警
- 配置部署失败告警
- 系统异常告警

#### 推荐工具

- Prometheus + Grafana (指标监控)
- ELK Stack (日志分析)
- Sentry (错误追踪)

---

## 10. 总结

### 10.1 核心优势

1. **简化运维**: 图形化界面替代手工编辑,降低错误率
2. **提升效率**: 配置模板、批量操作、快速复制
3. **增强安全**: 配置验证、版本控制、操作审计
4. **易于扩展**: 插件化架构,支持自定义验证规则和模板

### 10.2 技术亮点

- **前后端分离**: 独立开发部署,易于维护
- **RESTful API**: 标准化接口,便于集成
- **SSH 自动化**: 无需手动登录实例,一键部署
- **实时验证**: 减少配置错误,提高成功率
- **版本控制**: 配置历史追溯,支持快速回退

### 10.3 未来规划

1. **第二期功能**
   - 多租户支持
   - 配置模板市场
   - 智能配置推荐
   - 性能优化建议

2. **第三期功能**
   - XrayR 实例自动部署
   - 流量监控与分析
   - 告警与通知
   - 移动端支持

3. **生态集成**
   - 与主流面板深度集成
   - 提供 Webhook 支持
   - 开放 API 供第三方调用

---

## 附录

### A. 相关技术文档

- [XrayR 官方文档](https://xrayr-project.github.io/XrayR-doc/)
- [Xray-core 文档](https://xtls.github.io/)
- [YAML 规范](https://yaml.org/spec/)
- [React 官方文档](https://react.dev/)
- [Ant Design 组件库](https://ant.design/)
- [Gin Web 框架](https://gin-gonic.com/)

### B. 开发工具推荐

- **IDE**: VSCode / GoLand
- **API 测试**: Postman / Insomnia
- **数据库管理**: DBeaver / pgAdmin
- **版本控制**: Git + GitHub/GitLab
- **CI/CD**: GitHub Actions / GitLab CI

### C. 代码仓库结构

```
xrayr-admin/
├── README.md
├── LICENSE
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── Makefile
├── go.mod
├── go.sum
├── cmd/
│   └── server/
│       └── main.go
├── internal/
│   ├── api/
│   ├── model/
│   ├── service/
│   └── repository/
├── pkg/
├── configs/
│   └── config.yaml
├── migrations/
├── web/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
├── docs/
│   ├── api.md
│   ├── deployment.md
│   └── user-guide.md
└── scripts/
    ├── build.sh
    └── deploy.sh
```

### D. FAQ

**Q1: 运营平台如何保证 XrayR 实例的安全性?**

A: 平台通过以下措施保证安全:
- SSH 密码加密存储
- 支持 SSH 密钥认证
- 操作审计日志
- 基于角色的权限控制
- HTTPS 强制加密传输

**Q2: 配置部署失败后如何回滚?**

A: 平台在部署前会自动备份原配置,部署失败时自动恢复。同时支持手动回退到历史任意版本。

**Q3: 是否支持离线环境部署?**

A: 支持。可以将平台和 XrayR 实例部署在同一内网环境,无需公网访问。

**Q4: 如何扩展支持新的面板类型?**

A: 只需添加对应面板的配置模板和验证规则,无需修改核心代码。

**Q5: 平台本身的配置如何管理?**

A: 平台配置通过 config.yaml 管理,支持环境变量覆盖,便于容器化部署。

---

**文档结束**

*本方案基于 XrayR 架构分析文档编写,旨在提供最小可用、极简好用的运营平台解决方案。*

*版本: v1.0 | 日期: 2025-11-05 | 作者: XrayR Operations Team*
