# Docker Multi-Projects Repository

这是一个用于测试Docker容器化项目分析的示例仓库，包含多种类型的Docker项目配置。

## 项目结构

```
docker-multi-projects/
├── web-frontend/          # Node.js前端项目 (Alpine轻量镜像)
│   ├── Dockerfile
│   ├── .dockerignore
│   └── package.json
├── api-service/           # Python API服务 (多阶段构建)
│   ├── Dockerfile
│   ├── .dockerignore
│   └── requirements.txt
├── database-service/      # PostgreSQL数据库 (健康检查)
│   ├── Dockerfile
│   └── init-scripts/
│       └── 01-init.sql
├── microservice/          # Go微服务 (非root用户安全配置)
│   ├── Dockerfile
│   ├── go.mod
│   └── go.sum
├── full-stack/            # 全栈应用 (docker-compose多服务)
│   ├── docker-compose.yml
│   └── nginx/
│       └── nginx.conf
├── broken-config/         # 配置错误项目 (测试错误处理)
│   ├── Dockerfile
│   └── docker-compose.yml
└── README.md
```

## 项目特性

### 🚀 **web-frontend**
- **技术栈**: Node.js 18 + Alpine Linux
- **特性**: 轻量镜像、非root用户、健康检查
- **端口**: 3000, 9229
- **环境变量**: 5个
- **卷挂载**: 2个

### 🐍 **api-service**
- **技术栈**: Python 3.11 + Django
- **特性**: 多阶段构建、非root用户、健康检查
- **端口**: 8000, 8001, 5432
- **环境变量**: 7个
- **卷挂载**: 3个

### 🗄️ **database-service**
- **技术栈**: PostgreSQL 15 + Alpine
- **特性**: 健康检查、数据持久化
- **端口**: 5432
- **环境变量**: 4个
- **卷挂载**: 1个

### ⚡ **microservice**
- **技术栈**: Go 1.21 + Scratch镜像
- **特性**: 极轻量镜像、非root用户、安全配置
- **端口**: 8080
- **环境变量**: 5个
- **卷挂载**: 0个

### 🌐 **full-stack**
- **技术栈**: 多服务架构
- **服务**: Frontend, Backend, Database, Redis, Nginx
- **特性**: 完整的全栈应用、服务编排
- **端口**: 多个服务端口
- **环境变量**: 大量配置

### ❌ **broken-config**
- **目的**: 测试错误处理
- **特性**: 故意配置错误、语法问题
- **用途**: 验证分析工具的容错能力

## 分析统计

| 项目 | 配置文件类型 | 基础镜像类型 | 安全配置 | 优化技术 |
|------|-------------|-------------|----------|----------|
| web-frontend | Dockerfile | 轻量镜像 | ✅ 非root用户 | ✅ 健康检查 |
| api-service | Dockerfile | 标准镜像 | ✅ 非root用户 | ✅ 多阶段构建 |
| database-service | Dockerfile | 轻量镜像 | ❌ | ✅ 健康检查 |
| microservice | Dockerfile | 轻量镜像 | ✅ 非root用户 | ✅ 极简镜像 |
| full-stack | docker-compose.yml | 混合 | ✅ 部分服务 | ✅ 服务编排 |
| broken-config | 多种 | 无效 | ❌ | ❌ |

## 使用说明

这个仓库专为Docker容器化项目分析任务设计，包含了：

- ✅ **6个不同类型的项目**
- ✅ **多种Docker配置文件格式**
- ✅ **安全配置和优化技术示例**
- ✅ **错误配置测试用例**
- ✅ **丰富的分析数据点**

适合用于测试和验证Docker项目分析工具的准确性和完整性。
