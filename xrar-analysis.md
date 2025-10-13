# XrayR 项目架构分析文档

## 目录
- [1. 项目概述](#1-项目概述)
- [2. 项目架构](#2-项目架构)
- [3. 核心API接口](#3-核心api接口)
- [4. 面板对接接口](#4-面板对接接口)
- [5. 协议配置参数](#5-协议配置参数)
- [6. 控制器配置](#6-控制器配置)
- [7. 调用逻辑流程](#7-调用逻辑流程)

---

## 1. 项目概述

XrayR 是一个基于 Xray-core 的后端框架，支持多种协议（V2ray/VMess、VLESS、Trojan、Shadowsocks）和多面板对接。

### 1.1 主要特性
- 永久开源免费
- 支持多协议：V2ray、Trojan、Shadowsocks
- 支持 VLESS 和 XTLS 等新特性
- 支持单实例对接多面板、多节点
- 支持限制在线IP
- 支持节点端口级别、用户级别限速
- 配置自动重启
- 支持 REALITY 协议

### 1.2 技术栈
- **编程语言**: Go
- **核心框架**: Xray-core
- **配置管理**: Viper
- **HTTP客户端**: Resty
- **日志**: Logrus

---

## 2. 项目架构

### 2.1 目录结构
```
XrayR/
├── api/              # 各面板API实现
│   ├── api.go        # API接口定义
│   ├── apimodel.go   # 数据模型定义
│   ├── sspanel/      # SSPanel对接实现
│   ├── newV2board/   # NewV2board对接实现
│   ├── pmpanel/      # PMPanel对接实现
│   ├── proxypanel/   # ProxyPanel对接实现
│   ├── v2raysocks/   # V2RaySocks对接实现
│   ├── gov2panel/    # GoV2Panel对接实现
│   └── bunpanel/     # BunPanel对接实现
├── app/              # 应用层组件
│   └── mydispatcher/ # 流量分发和嗅探
├── cmd/              # 命令行入口
│   ├── root.go       # 主命令
│   ├── version.go    # 版本信息
│   └── x25519.go     # 密钥生成
├── common/           # 公共组件
│   ├── limiter/      # 限速器
│   └── mylego/       # 证书管理
├── panel/            # 面板管理
│   ├── panel.go      # 核心面板逻辑
│   ├── config.go     # 配置定义
│   └── defaultConfig.go
├── service/          # 服务层
│   ├── service.go    # 服务接口
│   └── controller/   # 控制器实现
└── main.go           # 程序入口
```

### 2.2 核心组件

#### 2.2.1 API 层
- **接口定义** (`api/api.go`): 定义统一的面板API接口
- **数据模型** (`api/apimodel.go`): 定义节点、用户、流量等数据结构
- **面板实现**: 每个面板有独立的实现目录

#### 2.2.2 Panel 层
- **面板管理** (`panel/panel.go`): 管理多节点、多面板实例
- **Xray核心加载**: 配置DNS、路由、入站/出站规则
- **服务协调**: 启动和管理各个节点服务

#### 2.2.3 Service 层
- **Controller** (`service/controller/`): 
  - 管理入站连接
  - 用户流量统计
  - 节点状态监控
  - 审计规则检测

#### 2.2.4 Common 层
- **Limiter**: 速度限制和设备限制
- **MyLego**: TLS证书自动申请和续期

---

## 3. 核心API接口

### 3.1 API 接口定义

XrayR 定义了标准的 API 接口，所有面板对接都必须实现以下方法：

```go
type API interface {
    GetNodeInfo() (nodeInfo *NodeInfo, err error)
    GetUserList() (userList *[]UserInfo, err error)
    ReportNodeStatus(nodeStatus *NodeStatus) (err error)
    ReportNodeOnlineUsers(onlineUser *[]OnlineUser) (err error)
    ReportUserTraffic(userTraffic *[]UserTraffic) (err error)
    Describe() ClientInfo
    GetNodeRule() (ruleList *[]DetectRule, err error)
    ReportIllegal(detectResultList *[]DetectResult) (err error)
    Debug()
}
```

### 3.2 核心数据结构

#### 3.2.1 Config - API配置
```go
type Config struct {
    APIHost             string   // 面板API地址
    NodeID              int      // 节点ID
    Key                 string   // API密钥
    NodeType            string   // 节点类型: V2ray, Trojan, Shadowsocks
    EnableVless         bool     // 是否启用Vless
    VlessFlow           string   // Vless流控: xtls-rprx-vision
    Timeout             int      // API请求超时时间(秒)
    SpeedLimit          float64  // 速度限制(Mbps)
    DeviceLimit         int      // 设备数限制
    RuleListPath        string   // 本地规则列表路径
    DisableCustomConfig bool     // 禁用自定义配置(仅SSPanel)
}
```

#### 3.2.2 NodeInfo - 节点信息
```go
type NodeInfo struct {
    // 基础配置
    NodeType            string   // 节点类型: V2ray, Trojan, Shadowsocks
    NodeID              int      // 节点ID
    Port                uint32   // 监听端口
    SpeedLimit          uint64   // 速度限制(Bps)
    AlterID             uint16   // AlterID (VMess)
    
    // 传输配置
    TransportProtocol   string   // 传输协议: tcp, ws, grpc, h2等
    Host                string   // 域名/Host
    Path                string   // 路径
    ServiceName         string   // gRPC服务名
    
    // TLS配置
    EnableTLS           bool     // 启用TLS
    
    // VLESS配置
    EnableVless         bool     // 启用VLESS
    VlessFlow           string   // 流控模式
    
    // Shadowsocks配置
    CypherMethod        string   // 加密方式
    ServerKey           string   // 服务器密钥
    
    // REALITY配置
    EnableREALITY       bool     // 启用REALITY
    REALITYConfig       *REALITYConfig
    
    // 其他配置
    EnableSniffing      bool     // 启用流量嗅探
    RouteOnly           bool     // 仅路由
    AcceptProxyProtocol bool     // 接受Proxy Protocol
    NameServerConfig    []*NameServerConfig  // DNS配置
}
```

#### 3.2.3 UserInfo - 用户信息
```go
type UserInfo struct {
    UID         int      // 用户ID
    Email       string   // 用户邮箱
    UUID        string   // UUID (V2ray/Trojan)
    Passwd      string   // 密码 (Shadowsocks/Trojan)
    Port        uint32   // 用户端口 (单端口多用户)
    AlterID     uint16   // AlterID (VMess)
    Method      string   // 加密方式 (Shadowsocks)
    SpeedLimit  uint64   // 速度限制(Bps)
    DeviceLimit int      // 设备限制
}
```

#### 3.2.4 NodeStatus - 节点状态
```go
type NodeStatus struct {
    CPU    float64  // CPU使用率
    Mem    float64  // 内存使用率
    Disk   float64  // 磁盘使用率
    Uptime uint64   // 运行时间(秒)
}
```

#### 3.2.5 OnlineUser - 在线用户
```go
type OnlineUser struct {
    UID int     // 用户ID
    IP  string  // IP地址
}
```

#### 3.2.6 UserTraffic - 用户流量
```go
type UserTraffic struct {
    UID      int    // 用户ID
    Email    string // 用户邮箱
    Upload   int64  // 上传流量(字节)
    Download int64  // 下载流量(字节)
}
```

#### 3.2.7 DetectRule - 审计规则
```go
type DetectRule struct {
    ID      int            // 规则ID
    Pattern *regexp.Regexp // 正则表达式
}
```

#### 3.2.8 DetectResult - 审计结果
```go
type DetectResult struct {
    UID    int  // 用户ID
    RuleID int  // 规则ID
}
```

#### 3.2.9 REALITYConfig - REALITY配置
```go
type REALITYConfig struct {
    Dest             string     // 目标地址
    ProxyProtocolVer uint64     // Proxy Protocol版本
    ServerNames      []string   // 服务器名称列表
    PrivateKey       string     // 私钥
    MinClientVer     string     // 最小客户端版本
    MaxClientVer     string     // 最大客户端版本
    MaxTimeDiff      uint64     // 最大时间差(毫秒)
    ShortIds         []string   // Short ID列表
}
```

---

## 4. 面板对接接口

### 4.1 SSPanel

#### 4.1.1 基本信息
- **实现路径**: `api/sspanel/`
- **认证方式**: URL参数 `key` 和 `muKey`
- **支持协议**: V2ray, Trojan, Shadowsocks, Shadowsocks-Plugin

#### 4.1.2 API端点

| 方法 | 端点 | 说明 | HTTP方法 |
|------|------|------|----------|
| GetNodeInfo | `/mod_mu/nodes/{nodeId}/info` | 获取节点配置信息 | GET |
| GetUserList | `/mod_mu/users` | 获取用户列表 | GET |
| ReportNodeStatus | `/mod_mu/nodes/{nodeId}/info` | 上报节点状态 | POST |
| ReportNodeOnlineUsers | `/mod_mu/users/aliveip` | 上报在线用户 | POST |
| ReportUserTraffic | `/mod_mu/users/traffic` | 上报用户流量 | POST |
| GetNodeRule | `/mod_mu/func/detect_rules` | 获取审计规则 | GET |
| ReportIllegal | `/mod_mu/users/detectlog` | 上报违规记录 | POST |

#### 4.1.3 请求参数

**GetNodeInfo 请求参数**:
- `node_id`: 节点ID (URL路径参数)
- `key`: API密钥 (URL查询参数)

**GetUserList 请求参数**:
- `node_id`: 节点ID
- `key`: API密钥

**ReportNodeStatus 请求体**:
```json
{
  "uptime": 3600,
  "load": "0.5 0.4 0.3"
}
```

**ReportNodeOnlineUsers 请求体**:
```json
{
  "data": [
    {"user_id": 1, "ip": "1.2.3.4"}
  ]
}
```

**ReportUserTraffic 请求体**:
```json
{
  "data": [
    {"user_id": 1, "u": 1024000, "d": 2048000}
  ]
}
```

#### 4.1.4 响应格式
```json
{
  "ret": 1,
  "data": {...}
}
```

### 4.2 NewV2Board

#### 4.2.1 基本信息
- **实现路径**: `api/newV2board/`
- **认证方式**: URL参数 `token`, `node_id`, `node_type`
- **支持协议**: V2ray/VMess, VLESS, Trojan, Shadowsocks

#### 4.2.2 API端点

| 方法 | 端点 | 说明 | HTTP方法 |
|------|------|------|----------|
| GetNodeInfo | `/api/v1/server/UniProxy/config` | 获取节点配置 | GET |
| GetUserList | `/api/v1/server/UniProxy/user` | 获取用户列表 | GET |
| ReportNodeStatus | `/api/v1/server/UniProxy/push` | 上报节点状态、在线用户和流量 | POST |
| ReportNodeOnlineUsers | 集成在 push 中 | - | - |
| ReportUserTraffic | 集成在 push 中 | - | - |
| GetNodeRule | `/` | 获取审计规则 | GET |

#### 4.2.3 请求参数

**通用查询参数**:
- `node_id`: 节点ID
- `node_type`: 节点类型 (vmess/vless/trojan/shadowsocks)
- `token`: API令牌

**ReportNodeStatus 请求体**:
```json
{
  "uptime": 3600,
  "load": "0.5 0.4 0.3",
  "online": [
    {"user_id": 1, "ip": "1.2.3.4"}
  ],
  "data": [
    {"user_id": 1, "u": 1024, "d": 2048}
  ]
}
```

#### 4.2.4 响应格式
```json
{
  "success": true,
  "data": {...}
}
```

#### 4.2.5 配置参数

**ServerConfig**:
```json
{
  "server_port": 443,
  "base_config": {
    "push_interval": 60,
    "pull_interval": 60
  },
  "routes": [
    {
      "id": 1,
      "match": ["geosite:category-ads"],
      "action": "block",
      "action_value": ""
    }
  ]
}
```

**V2ray配置**:
```json
{
  "network": "ws",
  "networkSettings": {
    "path": "/",
    "host": "example.com"
  },
  "tls": 1
}
```

**Shadowsocks配置**:
```json
{
  "cipher": "aes-128-gcm",
  "server_key": "base64key"
}
```

**Trojan配置**:
```json
{
  "host": "example.com",
  "server_name": "example.com"
}
```

### 4.3 PMPanel

#### 4.3.1 基本信息
- **实现路径**: `api/pmpanel/`
- **认证方式**: HTTP Header `key`
- **支持协议**: V2ray, Trojan, Shadowsocks

#### 4.3.2 API端点

| 方法 | 端点 | 说明 | HTTP方法 |
|------|------|------|----------|
| GetNodeInfo | `/api/node` | 获取节点信息 | GET |
| GetUserList | `/api/users` | 获取用户列表 | GET |
| ReportNodeStatus | `/api/node/status` | 上报节点状态 | POST |
| ReportNodeOnlineUsers | `/api/users/online` | 上报在线用户 | POST |
| ReportUserTraffic | `/api/users/traffic` | 上报用户流量 | POST |

#### 4.3.3 请求参数

**GetNodeInfo 查询参数**:
- `type`: 节点类型 (ss/v2ray/trojan)
- `nodeId`: 节点ID

**GetUserList 查询参数**:
- `type`: 节点类型
- `nodeId`: 节点ID

#### 4.3.4 响应格式
```json
{
  "status": "success",
  "code": 200,
  "data": {...}
}
```

### 4.4 ProxyPanel

#### 4.4.1 基本信息
- **实现路径**: `api/proxypanel/`
- **认证方式**: URL参数 `key` 和 `id`
- **支持协议**: V2ray/VMess, VLESS, Trojan, Shadowsocks

#### 4.4.2 API端点

**V2ray节点**:
| 方法 | 端点 | 说明 | HTTP方法 |
|------|------|------|----------|
| GetNodeInfo | `/api/v2ray/v1/node/{nodeId}` | 获取节点信息 | GET |
| GetUserList | `/api/v2ray/v1/userList/{nodeId}` | 获取用户列表 | GET |
| ReportNodeStatus | `/api/v2ray/v1/nodeStatus/{nodeId}` | 上报节点状态 | POST |
| ReportNodeOnlineUsers | `/api/v2ray/v1/nodeOnline/{nodeId}` | 上报在线用户 | POST |
| ReportUserTraffic | `/api/v2ray/v1/userTraffic/{nodeId}` | 上报用户流量 | POST |

**Trojan节点**:
| 方法 | 端点 | 说明 | HTTP方法 |
|------|------|------|----------|
| GetNodeInfo | `/api/trojan/v1/node/{nodeId}` | 获取节点信息 | GET |
| GetUserList | `/api/trojan/v1/userList/{nodeId}` | 获取用户列表 | GET |
| ReportNodeStatus | `/api/trojan/v1/nodeStatus/{nodeId}` | 上报节点状态 | POST |
| ReportNodeOnlineUsers | `/api/trojan/v1/nodeOnline/{nodeId}` | 上报在线用户 | POST |
| ReportUserTraffic | `/api/trojan/v1/userTraffic/{nodeId}` | 上报用户流量 | POST |

**Shadowsocks节点**:
| 方法 | 端点 | 说明 | HTTP方法 |
|------|------|------|----------|
| GetNodeInfo | `/api/ss/v1/node/{nodeId}` | 获取节点信息 | GET |
| GetUserList | `/api/ss/v1/userList/{nodeId}` | 获取用户列表 | GET |
| ReportNodeStatus | `/api/ss/v1/nodeStatus/{nodeId}` | 上报节点状态 | POST |
| ReportNodeOnlineUsers | `/api/ss/v1/nodeOnline/{nodeId}` | 上报在线用户 | POST |
| ReportUserTraffic | `/api/ss/v1/userTraffic/{nodeId}` | 上报用户流量 | POST |

#### 4.4.3 响应格式
```json
{
  "status": "success",
  "code": 200,
  "data": {...},
  "message": "ok"
}
```

### 4.5 V2RaySocks (WHMCS)

#### 4.5.1 基本信息
- **实现路径**: `api/v2raysocks/`
- **认证方式**: URL参数 `node_id` 和 `token`
- **支持协议**: V2ray/VMess, VLESS, Trojan, Shadowsocks

#### 4.5.2 API端点

| 方法 | 端点 | 说明 | HTTP方法 |
|------|------|------|----------|
| GetNodeInfo | `/api/server` | 获取节点配置 | GET |
| GetUserList | `/api/users` | 获取用户列表 | GET |
| ReportNodeStatus | `/api/status` | 上报节点状态 | POST |
| ReportNodeOnlineUsers | `/api/online` | 上报在线用户 | POST |
| ReportUserTraffic | `/api/traffic` | 上报用户流量 | POST |

#### 4.5.3 请求参数

**通用查询参数**:
- `node_id`: 节点ID
- `token`: API令牌

### 4.6 GoV2Panel

#### 4.6.1 基本信息
- **实现路径**: `api/gov2panel/`
- **认证方式**: 请求体中的 `token` 和 `node_id`
- **支持协议**: V2ray, Trojan, Shadowsocks, VMess, VLESS
- **HTTP客户端**: GoFrame (gclient)

#### 4.6.2 API端点

| 方法 | 端点 | 说明 | HTTP方法 |
|------|------|------|----------|
| GetNodeInfo | `/api/server/config` | 获取节点配置 | POST |
| GetUserList | `/api/server/user` | 获取用户列表 | GET |
| ReportNodeStatus | `/api/server/status` | 上报节点状态 | POST |
| ReportNodeOnlineUsers | `/api/server/online` | 上报在线用户 | POST |
| ReportUserTraffic | `/api/server/traffic` | 上报用户流量 | POST |

#### 4.6.3 请求参数

**所有请求通用参数** (在请求体中):
- `token`: API令牌
- `node_id`: 节点ID

**GetNodeInfo 响应数据**:
```json
{
  "data": {
    "port": 443,
    "routes": [
      {
        "id": 1,
        "match": ["geosite:category-ads"],
        "action": "block",
        "action_value": ""
      }
    ]
  }
}
```

### 4.7 BunPanel

#### 4.7.1 基本信息
- **实现路径**: `api/bunpanel/`
- **认证方式**: URL参数 `serverId`, `nodeType`, `token`
- **支持协议**: V2ray, Trojan, Shadowsocks

#### 4.7.2 API端点

| 方法 | 端点 | 说明 | HTTP方法 |
|------|------|------|----------|
| GetNodeInfo | `/api/server/config` | 获取节点配置 | GET |
| GetUserList | `/api/server/user` | 获取用户列表 | GET |
| ReportNodeStatus | 不支持 | - | - |
| ReportNodeOnlineUsers | `/api/server/online` | 上报在线用户 | POST |
| ReportUserTraffic | `/api/server/traffic` | 上报用户流量 | POST |

#### 4.7.3 请求参数

**通用查询参数**:
- `serverId`: 服务器ID
- `nodeType`: 节点类型 (v2ray/trojan/shadowsocks)
- `token`: API令牌

---

## 5. 协议配置参数

### 5.1 V2ray/VMess 协议

#### 5.1.1 基础配置
- **NodeType**: `V2ray` 或 `Vmess`
- **Port**: 监听端口
- **AlterID**: 额外ID (0-65535)，推荐0

#### 5.1.2 传输协议配置

**TCP传输**:
```yaml
TransportProtocol: tcp
FakeType: none  # none, http
```

**WebSocket传输**:
```yaml
TransportProtocol: ws
Path: /path
Host: example.com
Headers:
  User-Agent: "custom-agent"
```

**HTTP/2传输**:
```yaml
TransportProtocol: h2
Path: /path
Host: example.com
```

**gRPC传输**:
```yaml
TransportProtocol: grpc
ServiceName: service_name
```

**QUIC传输**:
```yaml
TransportProtocol: quic
FakeType: none  # none, srtp, utp, wechat, dtls, wireguard
```

**mKCP传输**:
```yaml
TransportProtocol: mkcp
FakeType: none  # none, srtp, utp, wechat, dtls, wireguard
```

#### 5.1.3 TLS配置
```yaml
EnableTLS: true
CertConfig:
  CertMode: dns        # none, file, http, tls, dns
  CertDomain: node.example.com
  CertFile: /path/to/cert.pem
  KeyFile: /path/to/key.pem
  Provider: alidns     # DNS provider
  Email: admin@example.com
  DNSEnv:
    ALICLOUD_ACCESS_KEY: xxx
    ALICLOUD_SECRET_KEY: xxx
```

### 5.2 VLESS 协议

#### 5.2.1 基础配置
```yaml
NodeType: V2ray
EnableVless: true
VlessFlow: xtls-rprx-vision  # 流控模式
```

#### 5.2.2 Flow控制模式
- `xtls-rprx-vision`: REALITY/XTLS Vision流控
- `xtls-rprx-direct`: 直接流控 (已弃用)
- `none`: 无流控

#### 5.2.3 REALITY配置
```yaml
EnableREALITY: true
DisableLocalREALITYConfig: false
REALITYConfigs:
  Show: true                     # 显示调试信息
  Dest: www.amazon.com:443       # 目标地址
  ProxyProtocolVer: 0            # Proxy Protocol版本
  ServerNames:                   # 服务器名称列表
    - www.amazon.com
  PrivateKey: YOUR_PRIVATE_KEY   # 私钥 (通过 ./XrayR x25519 生成)
  MinClientVer: ""               # 最小客户端版本
  MaxClientVer: ""               # 最大客户端版本
  MaxTimeDiff: 0                 # 最大时间差(毫秒)
  ShortIds:                      # Short ID列表
    - ""
    - 0123456789abcdef
```

### 5.3 Trojan 协议

#### 5.3.1 基础配置
```yaml
NodeType: Trojan
Port: 443
```

#### 5.3.2 传输配置
支持的传输方式:
- TCP (默认)
- WebSocket
- gRPC

**WebSocket配置**:
```yaml
TransportProtocol: ws
Path: /trojan
Host: example.com
```

#### 5.3.3 TLS配置
Trojan必须配置TLS:
```yaml
EnableTLS: true
CertConfig:
  CertMode: dns
  CertDomain: trojan.example.com
  Provider: cloudflare
  Email: admin@example.com
  DNSEnv:
    CF_API_EMAIL: user@example.com
    CF_API_KEY: xxx
```

#### 5.3.4 回落配置
```yaml
EnableFallback: true
FallBackConfigs:
  - SNI: ""              # 空表示任意SNI
    Alpn: ""             # 空表示任意ALPN
    Path: ""             # 空表示任意路径
    Dest: 80             # 回落目标
    ProxyProtocolVer: 0  # Proxy Protocol版本
  - SNI: "example.com"
    Dest: 8080
```

### 5.4 Shadowsocks 协议

#### 5.4.1 基础配置
```yaml
NodeType: Shadowsocks
Port: 8388
```

#### 5.4.2 加密方式
支持的加密方式:
- `aes-128-gcm`
- `aes-256-gcm`
- `chacha20-poly1305`
- `chacha20-ietf-poly1305`
- `2022-blake3-aes-128-gcm` (Shadowsocks 2022)
- `2022-blake3-aes-256-gcm` (Shadowsocks 2022)
- `2022-blake3-chacha20-poly1305` (Shadowsocks 2022)

#### 5.4.3 Shadowsocks 2022配置
```yaml
CypherMethod: 2022-blake3-aes-128-gcm
ServerKey: base64_encoded_key  # 服务器密钥
```

#### 5.4.4 Shadowsocks-Plugin配置
```yaml
NodeType: Shadowsocks-Plugin
TransportProtocol: obfs        # 混淆类型
ObfsSettings:
  Mode: http                   # http 或 tls
  Host: example.com
```

### 5.5 通用配置参数

#### 5.5.1 速度限制
```yaml
# 节点级别限速(Mbps)
SpeedLimit: 100

# 用户级别限速在面板配置
```

#### 5.5.2 设备限制
```yaml
# 单节点设备限制
DeviceLimit: 3

# 全局设备限制(需要Redis)
GlobalDeviceLimitConfig:
  Enable: true
  RedisNetwork: tcp              # tcp 或 unix
  RedisAddr: 127.0.0.1:6379
  RedisUsername: ""
  RedisPassword: password
  RedisDB: 0
  Timeout: 5
  Expiry: 60
```

#### 5.5.3 Proxy Protocol
```yaml
EnableProxyProtocol: true  # 仅支持WebSocket和TCP传输
```

#### 5.5.4 DNS配置
```yaml
EnableDNS: true
DNSType: AsIs  # AsIs, UseIP, UseIPv4, UseIPv6
DnsConfigPath: /etc/XrayR/dns.json
```

DNS配置文件示例:
```json
{
  "servers": [
    {
      "address": "8.8.8.8",
      "port": 53,
      "domains": ["geosite:google"]
    },
    {
      "address": "1.1.1.1",
      "port": 53
    }
  ]
}
```

#### 5.5.5 路由配置
```yaml
RouteConfigPath: /etc/XrayR/route.json
```

路由配置文件示例:
```json
{
  "domainStrategy": "IPOnDemand",
  "rules": [
    {
      "type": "field",
      "domain": ["geosite:category-ads"],
      "outboundTag": "block"
    },
    {
      "type": "field",
      "ip": ["geoip:private"],
      "outboundTag": "block"
    }
  ]
}
```

---

## 6. 控制器配置

### 6.1 ControllerConfig 完整参数

```yaml
ControllerConfig:
  # 网络配置
  ListenIP: 0.0.0.0              # 监听IP地址
  SendIP: 0.0.0.0                # 发送IP地址
  
  # 更新配置
  UpdatePeriodic: 60             # 节点信息更新周期(秒)
  
  # DNS配置
  EnableDNS: false               # 启用自定义DNS配置
  DNSType: AsIs                  # DNS策略: AsIs, UseIP, UseIPv4, UseIPv6
  
  # 流量配置
  DisableUploadTraffic: false    # 禁用上传流量统计
  DisableGetRule: false          # 禁用获取审计规则
  
  # 协议配置
  EnableProxyProtocol: false     # 启用Proxy Protocol (仅WebSocket和TCP)
  DisableIVCheck: false          # 禁用IV检查 (Shadowsocks)
  DisableSniffing: false         # 禁用流量嗅探
  
  # 回落配置 (Trojan/VLESS)
  EnableFallback: false
  FallBackConfigs:
    - SNI: ""                    # TLS SNI，空表示任意
      Alpn: ""                   # ALPN，空表示任意
      Path: ""                   # HTTP路径，空表示任意
      Dest: 80                   # 回落目标地址
      ProxyProtocolVer: 0        # Proxy Protocol版本，0表示禁用
  
  # REALITY配置
  DisableLocalREALITYConfig: false
  EnableREALITY: false
  REALITYConfigs:
    Show: true
    Dest: www.amazon.com:443
    ProxyProtocolVer: 0
    ServerNames:
      - www.amazon.com
    PrivateKey: YOUR_PRIVATE_KEY
    MinClientVer: ""
    MaxClientVer: ""
    MaxTimeDiff: 0
    ShortIds:
      - ""
      - 0123456789abcdef
  
  # 证书配置
  CertConfig:
    CertMode: dns                # none, file, http, tls, dns
    CertDomain: node.example.com
    CertFile: /etc/XrayR/cert/node.cert
    KeyFile: /etc/XrayR/cert/node.key
    Provider: alidns             # DNS提供商
    Email: admin@example.com
    DNSEnv:
      ALICLOUD_ACCESS_KEY: xxx
      ALICLOUD_SECRET_KEY: xxx
  
  # 自动限速配置
  AutoSpeedLimitConfig:
    Limit: 0                     # 警告速度(Mbps)，0表示禁用
    WarnTimes: 0                 # 警告次数，0表示立即限速
    LimitSpeed: 0                # 限速值(Mbps)
    LimitDuration: 0             # 限速时长(分钟)
  
  # 全局设备限制
  GlobalDeviceLimitConfig:
    Enable: false
    RedisNetwork: tcp            # Redis协议: tcp 或 unix
    RedisAddr: 127.0.0.1:6379
    RedisUsername: ""
    RedisPassword: password
    RedisDB: 0
    Timeout: 5
    Expiry: 60
```

### 6.2 证书管理

#### 6.2.1 CertMode 选项
- **none**: 不使用TLS
- **file**: 使用本地证书文件
- **http**: HTTP-01质询
- **tls**: TLS-ALPN-01质询
- **dns**: DNS-01质询 (推荐)

#### 6.2.2 支持的DNS提供商
参考: https://go-acme.github.io/lego/dns/

常用提供商:
- `alidns`: 阿里云DNS
- `cloudflare`: Cloudflare
- `dnspod`: DNSPod
- `godaddy`: GoDaddy
- `route53`: AWS Route53
- `gandi`: Gandi

#### 6.2.3 DNS提供商环境变量

**阿里云**:
```yaml
DNSEnv:
  ALICLOUD_ACCESS_KEY: xxx
  ALICLOUD_SECRET_KEY: xxx
```

**Cloudflare**:
```yaml
DNSEnv:
  CF_API_EMAIL: user@example.com
  CF_API_KEY: xxx
  # 或使用 API Token
  CF_DNS_API_TOKEN: xxx
```

**DNSPod**:
```yaml
DNSEnv:
  DNSPOD_API_KEY: xxx
```

### 6.3 日志配置

```yaml
Log:
  Level: warning          # none, error, warning, info, debug
  AccessPath: ""          # 访问日志路径，空表示stdout
  ErrorPath: ""           # 错误日志路径，空表示stderr
```

### 6.4 连接配置

```yaml
ConnectionConfig:
  Handshake: 4           # 握手超时(秒)
  ConnIdle: 30           # 连接空闲超时(秒)
  UplinkOnly: 2          # 上行关闭后等待时间(秒)
  DownlinkOnly: 4        # 下行关闭后等待时间(秒)
  BufferSize: 64         # 每个连接的缓冲区大小(KB)
```

---

## 7. 调用逻辑流程

### 7.1 启动流程

```
main.go
  └─> cmd.Execute()
       └─> cmd/root.go: run()
            ├─> getConfig() - 加载配置文件
            ├─> panel.New(panelConfig) - 创建Panel实例
            │    └─> panel/panel.go: New()
            ├─> p.Start() - 启动Panel
            │    └─> panel/panel.go: Start()
            │         ├─> loadCore() - 加载Xray核心
            │         │    ├─> 加载日志配置
            │         │    ├─> 加载DNS配置
            │         │    ├─> 加载路由配置
            │         │    ├─> 加载自定义入站/出站配置
            │         │    └─> 创建core.Instance
            │         │
            │         └─> addNode() - 添加节点 (for each node)
            │              ├─> 创建API客户端
            │              │    ├─> sspanel.New()
            │              │    ├─> newV2board.New()
            │              │    ├─> pmpanel.New()
            │              │    ├─> proxypanel.New()
            │              │    ├─> v2raysocks.New()
            │              │    ├─> gov2panel.New()
            │              │    └─> bunpanel.New()
            │              │
            │              └─> controller.New() - 创建控制器
            │                   └─> service/controller/controller.go: New()
            │                        └─> c.Start() - 启动控制器
            │                             ├─> 获取节点信息
            │                             ├─> 添加入站配置
            │                             ├─> 启动用户同步任务
            │                             ├─> 启动流量统计任务
            │                             └─> 启动节点状态上报任务
            │
            └─> config.OnConfigChange() - 监听配置变更
```

### 7.2 控制器工作流程

```
Controller.Start()
  ├─> GetNodeInfo() - 获取节点信息
  │    └─> api.GetNodeInfo()
  │         └─> 返回 NodeInfo
  │
  ├─> AddInbound() - 添加入站配置
  │    ├─> BuildInbound() - 构建入站配置
  │    │    ├─> 根据NodeType选择协议
  │    │    ├─> 配置传输协议
  │    │    ├─> 配置TLS/REALITY
  │    │    └─> 配置回落
  │    │
  │    └─> Server.AddInbound() - 添加到Xray核心
  │
  ├─> userSyncTask (goroutine) - 用户同步任务
  │    └─> Loop每UpdatePeriodic秒:
  │         ├─> api.GetUserList() - 获取用户列表
  │         ├─> 对比用户变更
  │         ├─> AddUsers() - 添加新用户
  │         ├─> RemoveUsers() - 删除用户
  │         └─> UpdateUsers() - 更新用户
  │
  ├─> trafficTask (goroutine) - 流量统计任务
  │    └─> Loop每UpdatePeriodic秒:
  │         ├─> 获取用户流量统计
  │         ├─> 构建UserTraffic列表
  │         └─> api.ReportUserTraffic()
  │
  ├─> onlineTask (goroutine) - 在线用户统计
  │    └─> Loop每UpdatePeriodic秒:
  │         ├─> 获取在线用户列表
  │         └─> api.ReportNodeOnlineUsers()
  │
  └─> statusTask (goroutine) - 节点状态上报
       └─> Loop每UpdatePeriodic秒:
            ├─> 获取系统状态(CPU/内存/磁盘)
            └─> api.ReportNodeStatus()
```

### 7.3 用户流量统计流程

```
TrafficTask()
  ├─> statsManager.QueryStats() - 查询流量统计
  │    └─> 从Xray核心获取每个用户的上传/下载流量
  │
  ├─> 构建UserTraffic数组
  │    └─> for each user:
  │         └─> UserTraffic{
  │              UID: user.UID,
  │              Upload: upload_bytes,
  │              Download: download_bytes
  │            }
  │
  └─> api.ReportUserTraffic(userTrafficList)
       └─> 发送HTTP请求到面板
```

### 7.4 审计规则流程

```
GetNodeRule()
  ├─> api.GetNodeRule() - 从面板获取规则
  │    └─> 返回 []DetectRule
  │
  ├─> 合并本地规则(RuleListPath)
  │
  └─> 应用到流量检测器
       └─> dispatcher.Sniffer
            ├─> 检测协议类型
            ├─> 提取域名/URL
            ├─> 匹配审计规则
            └─> 触发违规时:
                 └─> api.ReportIllegal(detectResults)
```

### 7.5 速度限制流程

```
SpeedLimit处理:
  ├─> 节点级别限速
  │    └─> NodeInfo.SpeedLimit (Bps)
  │
  ├─> 用户级别限速
  │    └─> UserInfo.SpeedLimit (Bps)
  │
  └─> 自动限速
       └─> AutoSpeedLimitConfig:
            ├─> 监控用户速度
            ├─> 超过Limit时警告
            ├─> 达到WarnTimes后:
            │    ├─> 应用LimitSpeed限速
            │    └─> 持续LimitDuration分钟
            │
            └─> 在limiter中实现速度控制
```

### 7.6 设备限制流程

```
DeviceLimit处理:
  ├─> 本地设备限制
  │    └─> 在Controller中统计在线IP
  │         └─> 超过DeviceLimit时拒绝新连接
  │
  └─> 全局设备限制(Redis)
       └─> GlobalDeviceLimitConfig:
            ├─> 用户连接时:
            │    ├─> Redis.SADD(user_id, ip)
            │    ├─> Redis.EXPIRE(user_id, Expiry)
            │    └─> Redis.SCARD(user_id) > Limit?
            │         └─> 拒绝连接
            │
            └─> 用户断开时:
                 └─> Redis.SREM(user_id, ip)
```

### 7.7 TLS证书自动管理

```
CertConfig处理:
  ├─> CertMode = dns:
  │    └─> mylego.DNSCert()
  │         ├─> 使用ACME DNS-01质询
  │         ├─> 调用DNS Provider API
  │         ├─> 获取Let's Encrypt证书
  │         ├─> 保存证书文件
  │         └─> 设置自动续期(每天检查)
  │
  ├─> CertMode = http:
  │    └─> mylego.HTTPCert()
  │         └─> 使用HTTP-01质询
  │
  ├─> CertMode = file:
  │    └─> 从CertFile和KeyFile加载
  │
  └─> CertMode = none:
       └─> 不使用TLS
```

### 7.8 协议处理流程

#### 7.8.1 V2ray/VMess处理
```
V2ray入站:
  ├─> 接收客户端连接
  ├─> TLS握手(如果启用)
  ├─> VMess协议解密
  ├─> 用户认证(UUID + AlterID)
  ├─> 流量统计
  ├─> 速度限制
  ├─> 流量嗅探
  ├─> 审计检测
  └─> 转发到目标
```

#### 7.8.2 VLESS处理
```
VLESS入站:
  ├─> REALITY握手(如果启用)
  │    ├─> 验证ServerName
  │    ├─> 验证ShortId
  │    ├─> 时间差检测
  │    └─> 客户端版本检查
  │
  ├─> VLESS协议解析
  ├─> 用户认证(UUID)
  ├─> Flow控制(xtls-rprx-vision)
  ├─> 流量统计
  └─> 转发到目标
```

#### 7.8.3 Trojan处理
```
Trojan入站:
  ├─> TLS握手
  ├─> Trojan协议解析
  ├─> 密码验证
  ├─> 流量统计
  ├─> 审计检测
  └─> 转发或回落
       └─> 验证失败时回落到FallbackDest
```

#### 7.8.4 Shadowsocks处理
```
Shadowsocks入站:
  ├─> 接收加密数据
  ├─> AEAD解密
  ├─> 用户认证(密码/ServerKey)
  ├─> 流量统计
  ├─> 速度限制
  └─> 转发到目标
```

### 7.9 流量嗅探流程

```
Dispatcher.Sniffer:
  ├─> 接收入站连接
  ├─> 读取协议头
  ├─> 协议检测:
  │    ├─> HTTP检测
  │    ├─> TLS检测
  │    ├─> BitTorrent检测
  │    ├─> QUIC检测
  │    └─> 其他协议
  │
  ├─> 域名提取
  ├─> 匹配审计规则
  └─> 触发检测结果:
       └─> ReportIllegal(detectResults)
```

### 7.10 多节点管理

```
Panel支持多节点:
  └─> NodesConfig数组:
       ├─> Node 1:
       │    ├─> PanelType: SSpanel
       │    ├─> ApiConfig
       │    └─> ControllerConfig
       │
       ├─> Node 2:
       │    ├─> PanelType: NewV2Board
       │    ├─> ApiConfig
       │    └─> ControllerConfig
       │
       └─> 每个节点独立运行:
            ├─> 独立的API客户端
            ├─> 独立的Controller
            ├─> 独立的入站端口
            └─> 共享Xray核心实例
```

---

## 8. 配置示例

### 8.1 完整配置示例

```yaml
Log:
  Level: warning
  AccessPath: /var/log/XrayR/access.log
  ErrorPath: /var/log/XrayR/error.log

DnsConfigPath: /etc/XrayR/dns.json
RouteConfigPath: /etc/XrayR/route.json
InboundConfigPath: /etc/XrayR/custom_inbound.json
OutboundConfigPath: /etc/XrayR/custom_outbound.json

ConnectionConfig:
  Handshake: 4
  ConnIdle: 30
  UplinkOnly: 2
  DownlinkOnly: 4
  BufferSize: 64

Nodes:
  # SSPanel V2ray节点
  - PanelType: "SSpanel"
    ApiConfig:
      ApiHost: "https://panel.example.com"
      ApiKey: "your_api_key"
      NodeID: 1
      NodeType: V2ray
      Timeout: 30
      EnableVless: false
      SpeedLimit: 0
      DeviceLimit: 0
      RuleListPath: /etc/XrayR/rulelist
      DisableCustomConfig: false
    ControllerConfig:
      ListenIP: 0.0.0.0
      SendIP: 0.0.0.0
      UpdatePeriodic: 60
      EnableDNS: false
      DNSType: AsIs
      EnableProxyProtocol: false
      DisableSniffing: false
      CertConfig:
        CertMode: dns
        CertDomain: "v2ray.example.com"
        Provider: cloudflare
        Email: admin@example.com
        DNSEnv:
          CF_DNS_API_TOKEN: your_token

  # NewV2Board VLESS+REALITY节点
  - PanelType: "NewV2Board"
    ApiConfig:
      ApiHost: "https://v2board.example.com"
      ApiKey: "your_token"
      NodeID: 2
      NodeType: V2ray
      EnableVless: true
      VlessFlow: "xtls-rprx-vision"
      Timeout: 30
    ControllerConfig:
      ListenIP: 0.0.0.0
      UpdatePeriodic: 60
      EnableREALITY: true
      REALITYConfigs:
        Show: true
        Dest: www.amazon.com:443
        ServerNames:
          - www.amazon.com
        PrivateKey: YOUR_PRIVATE_KEY
        ShortIds:
          - ""
          - 0123456789abcdef

  # ProxyPanel Trojan节点
  - PanelType: "Proxypanel"
    ApiConfig:
      ApiHost: "https://proxy.example.com"
      ApiKey: "your_key"
      NodeID: 3
      NodeType: Trojan
      Timeout: 30
    ControllerConfig:
      ListenIP: 0.0.0.0
      UpdatePeriodic: 60
      EnableFallback: true
      FallBackConfigs:
        - SNI: ""
          Dest: 80
          ProxyProtocolVer: 0
      CertConfig:
        CertMode: dns
        CertDomain: "trojan.example.com"
        Provider: alidns
        Email: admin@example.com
        DNSEnv:
          ALICLOUD_ACCESS_KEY: xxx
          ALICLOUD_SECRET_KEY: xxx
```

### 8.2 单节点最小配置

```yaml
Log:
  Level: warning

Nodes:
  - PanelType: "SSpanel"
    ApiConfig:
      ApiHost: "http://127.0.0.1:8080"
      ApiKey: "your_api_key"
      NodeID: 1
      NodeType: V2ray
    ControllerConfig:
      ListenIP: 0.0.0.0
      UpdatePeriodic: 60
      CertConfig:
        CertMode: none
```

---

## 9. 总结

### 9.1 核心特性总结
1. **多面板支持**: 7种主流面板
2. **多协议支持**: V2ray/VMess, VLESS, Trojan, Shadowsocks
3. **自动证书管理**: 支持多种ACME质询方式
4. **流量控制**: 节点级和用户级限速
5. **设备限制**: 本地和全局(Redis)设备限制
6. **审计功能**: 流量嗅探和规则匹配
7. **REALITY支持**: 最新的反审查协议

### 9.2 扩展性
- 插件化的API接口设计
- 易于添加新面板支持
- 灵活的配置系统
- 热重载配置

### 9.3 生产部署建议
1. 使用DNS证书模式自动管理TLS证书
2. 配置适当的日志级别
3. 使用全局设备限制避免滥用
4. 配置审计规则合规使用
5. 定期更新Xray核心版本
6. 监控节点状态和流量

---

## 附录

### A. 常用命令

```bash
# 启动XrayR
./XrayR -c /etc/XrayR/config.yml

# 生成REALITY密钥
./XrayR x25519

# 查看版本
./XrayR version

# 测试配置
./XrayR -c /etc/XrayR/config.yml -test
```

### B. 故障排查

1. **节点无法连接面板**
   - 检查ApiHost是否正确
   - 检查ApiKey是否匹配
   - 检查网络连接

2. **用户无法连接**
   - 检查端口是否开放
   - 检查证书是否有效
   - 检查协议配置是否匹配

3. **流量统计不准确**
   - 检查UpdatePeriodic设置
   - 检查面板接口是否正常

### C. 参考链接

- [XrayR官方文档](https://xrayr-project.github.io/XrayR-doc/)
- [Xray-core文档](https://xtls.github.io/)
- [Go-ACME/Lego DNS提供商](https://go-acme.github.io/lego/dns/)
- [项目GitHub](https://github.com/XrayR-project/XrayR)

---

*文档生成时间: 2025-10-13*
*XrayR版本: 基于当前代码库分析*
