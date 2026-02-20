---
title: 多租户架构设计与实践
published: 2024-02-15
description: 深入探讨多租户SaaS应用的架构设计模式，包括数据隔离、租户管理和性能优化策略
tags: [多租户, SaaS, 架构设计, 后端开发]
category: 架构设计
draft: false
---

## 什么是多租户架构？

多租户架构（Multi-Tenancy）是一种软件架构模式，允许单个应用实例为多个客户（租户）提供服务。每个租户的数据和配置相互隔离，但共享相同的应用代码和基础设施。

## 多租户的三种数据隔离模式

### 1. 独立数据库模式

每个租户拥有独立的数据库实例。

**优点：**
- 数据隔离性最强
- 易于备份和恢复
- 可为不同租户定制数据库配置

**缺点：**
- 成本较高
- 维护复杂度高
- 扩展性受限

```typescript
// 数据库连接管理示例
class DatabaseManager {
  private connections: Map<string, Connection> = new Map();

  async getConnection(tenantId: string): Promise<Connection> {
    if (!this.connections.has(tenantId)) {
      const config = await this.getTenantDbConfig(tenantId);
      this.connections.set(tenantId, await createConnection(config));
    }
    return this.connections.get(tenantId)!;
  }
}
```

### 2. 共享数据库独立Schema模式

所有租户共享同一数据库，但每个租户有独立的Schema。

**优点：**
- 平衡了隔离性和成本
- 便于管理和监控
- 资源利用率较高

**缺点：**
- 需要数据库支持Schema隔离
- 跨租户查询复杂

```sql
-- 为租户创建独立Schema
CREATE SCHEMA tenant_001;
CREATE SCHEMA tenant_002;

-- 租户表结构
CREATE TABLE tenant_001.users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(100),
  email VARCHAR(255)
);
```

### 3. 共享数据库共享Schema模式

所有租户共享数据库和Schema，通过tenant_id字段区分数据。

**优点：**
- 成本最低
- 易于扩展
- 维护简单

**缺点：**
- 数据隔离性最弱
- 需要严格的访问控制
- 查询性能可能受影响

```typescript
// 租户数据过滤中间件
export class TenantMiddleware {
  async use(req: Request, res: Response, next: NextFunction) {
    const tenantId = req.headers['x-tenant-id'];
    
    if (!tenantId) {
      return res.status(400).json({ error: 'Tenant ID required' });
    }
    
    // 将租户ID注入到请求上下文
    req.tenantId = tenantId;
    next();
  }
}

// 数据访问层自动添加租户过滤
class UserRepository {
  async findAll(tenantId: string) {
    return db.users.findMany({
      where: { tenant_id: tenantId }
    });
  }
}
```

## 租户识别策略

### 1. 子域名识别

```typescript
// tenant1.example.com -> tenant1
function getTenantFromSubdomain(hostname: string): string {
  const parts = hostname.split('.');
  return parts[0];
}
```

### 2. 请求头识别

```typescript
// X-Tenant-ID: tenant-123
function getTenantFromHeader(req: Request): string {
  return req.headers['x-tenant-id'] as string;
}
```

### 3. JWT Token识别

```typescript
interface JWTPayload {
  userId: string;
  tenantId: string;
  role: string;
}

function getTenantFromToken(token: string): string {
  const payload = jwt.verify(token, SECRET) as JWTPayload;
  return payload.tenantId;
}
```

## 性能优化策略

### 1. 连接池管理

```typescript
class TenantConnectionPool {
  private pools: Map<string, Pool> = new Map();
  
  getPool(tenantId: string): Pool {
    if (!this.pools.has(tenantId)) {
      this.pools.set(tenantId, new Pool({
        max: 10,
        min: 2,
        idleTimeoutMillis: 30000
      }));
    }
    return this.pools.get(tenantId)!;
  }
}
```

### 2. 缓存策略

```typescript
// 租户级别的缓存键
function getCacheKey(tenantId: string, key: string): string {
  return `tenant:${tenantId}:${key}`;
}

// 使用Redis缓存租户配置
async function getTenantConfig(tenantId: string) {
  const cacheKey = getCacheKey(tenantId, 'config');
  let config = await redis.get(cacheKey);
  
  if (!config) {
    config = await db.tenantConfig.findUnique({
      where: { tenantId }
    });
    await redis.setex(cacheKey, 3600, JSON.stringify(config));
  }
  
  return JSON.parse(config);
}
```

## 安全考虑

### 1. 数据隔离验证

```typescript
// 确保用户只能访问自己租户的数据
async function validateTenantAccess(userId: string, tenantId: string) {
  const user = await db.users.findUnique({
    where: { id: userId }
  });
  
  if (user.tenantId !== tenantId) {
    throw new Error('Unauthorized access to tenant data');
  }
}
```

### 2. 行级安全策略（PostgreSQL）

```sql
-- 启用行级安全
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

-- 创建策略
CREATE POLICY tenant_isolation ON users
  USING (tenant_id = current_setting('app.current_tenant')::uuid);
```

## 总结

选择合适的多租户架构需要权衡：
- **独立数据库**：适合对数据隔离要求极高的场景
- **独立Schema**：适合中等规模的SaaS应用
- **共享Schema**：适合初创公司和成本敏感的场景

关键是要在隔离性、成本和复杂度之间找到平衡点。
