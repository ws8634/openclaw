# OpenClaw 企业内部试运行方案

## 一、现状分析

### 1.1 现有能力

| 能力领域 | 状态 | 说明 |
|---------|------|------|
| 多 Agent 隔离 | ✅ 已有 | 通过 `agents.list` 配置多个独立 Agent |
| 任务持久化 | ✅ 已有 | SQLite 存储，完整的任务生命周期 |
| 会话可见性 | ✅ 已有 | `sessions.visibility` 配置 |
| 跨 Agent 通信 | ⚠️ 部分 | `tools.agentToAgent` 配置，默认关闭 |
| 通知系统 | ⚠️ 部分 | 移动端通知，无 Email/Webhook |
| 告警系统 | ❌ 缺失 | 需要扩展 |
| 统一 RBAC | ❌ 缺失 | 需要扩展 |

### 1.2 核心测试文件

| 测试文件 | 覆盖内容 |
|---------|---------|
| `src/tasks/task-registry.test.ts` | 任务创建、状态流转、取消 |
| `src/agents/subagent-announce.test.ts` | 子代理完成通知 |
| `src/agents/tools/sessions-access.test.ts` | 会话可见性、跨 Agent 权限 |

---

## 二、分阶段实施计划

### Phase 1: 任务保障与通知（核心）

**目标**：确保任务可靠执行，完成后能通知用户

**改造点**：

#### 1. 增强任务状态机

**现有代码**：`src/tasks/task-registry.ts`

**改造内容**：
- 新增 `retrying` 状态
- 新增状态流转验证
- 新增状态变更事件

**关键代码位置**：
```typescript
// 现有状态
type TaskStatus = 
  | "queued"
  | "running"
  | "succeeded"
  | "failed"
  | "timed_out"
  | "cancelled"
  | "lost";

// 改造后新增
type TaskStatus = 
  | "queued"
  | "running"
  | "cancelling"      // 新增
  | "retrying"        // 新增
  | "succeeded"
  | "failed"
  | "timed_out"
  | "cancelled"
  | "lost";
```

#### 2. 新增重试机制

**新建文件**：`src/tasks/task-retry.ts`

**功能**：
- 可重试错误类型配置
- 指数退避策略
- 最大重试次数

**配置示例**：
```json5
{
  taskRetry: {
    maxRetries: 3,
    retryDelayMs: 1000,
    backoffMultiplier: 2,
    retryableErrors: [
      "rate_limit",
      "overloaded",
      "network_error",
      "timeout",
    ],
  },
}
```

#### 3. 增强通知系统

**新建文件**：`src/monitoring/notification-service.ts`

**功能**：
- 多渠道通知（Email、Slack、Webhook）
- 通知模板
- 通知策略

**配置示例**：
```json5
{
  notifications: {
    channels: {
      email: {
        enabled: true,
        smtp: {
          host: "smtp.company.com",
          port: 587,
          user: "openclaw@company.com",
        },
      },
      slack: {
        enabled: true,
        webhookUrl: "${SLACK_WEBHOOK_URL}",
      },
    },
    policies: {
      onSuccess: ["email", "slack"],
      onFailure: ["email", "slack"],
      onTimeout: ["email", "slack"],
    },
  },
}
```

**测试验证**：
- 运行 `pnpm test src/tasks/task-registry.test.ts` 验证现有任务功能
- 新增测试验证重试机制
- 新增测试验证通知发送

---

### Phase 2: 权限系统（RBAC）

**目标**：实现企业级权限控制

**改造点**：

#### 1. 新增用户解析器

**新建文件**：`src/enterprise/user-resolver.ts`

**功能**：
- 解析用户身份
- 映射用户到角色
- 验证用户权限

**配置示例**：
```json5
{
  enterprise: {
    users: [
      {
        id: "user-001",
        name: "张三",
        email: "zhangsan@company.com",
        roles: ["admin"],
        allowedAgents: ["*"],
      },
      {
        id: "user-002",
        name: "李四",
        email: "lisi@company.com",
        roles: ["operator"],
        allowedAgents: ["code-reviewer"],
      },
    ],
  },
}
```

#### 2. 新增权限检查中间件

**新建文件**：`src/enterprise/rbac-middleware.ts`

**功能**：
- 权限检查
- 角色继承
- 权限缓存

**权限矩阵**：

| 权限项 | admin | operator | viewer |
|-------|-------|----------|--------|
| task:create | ✅ | ✅ | ❌ |
| task:read | ✅ | ✅ | ✅ |
| task:cancel | ✅ | ✅ (自有) | ❌ |
| agent:create | ✅ | ❌ | ❌ |
| agent:read | ✅ | ✅ | ✅ |

**测试验证**：
- 运行 `pnpm test src/agents/tools/sessions-access.test.ts` 验证现有权限
- 新增测试验证 RBAC 中间件

---

### Phase 3: 监控与告警

**目标**：实现系统状态监控和告警

**改造点**：

#### 1. 新增指标采集器

**新建文件**：`src/monitoring/metrics-collector.ts`

**采集指标**：
- 任务指标（排队数、运行数、成功率）
- 会话指标（活跃数、持续时间）
- 系统指标（CPU、内存、磁盘）

#### 2. 新增告警管理器

**新建文件**：`src/monitoring/alert-manager.ts`

**告警规则**：
```json5
{
  alerts: {
    rules: [
      {
        name: "高任务失败率",
        metric: "task_success_rate",
        condition: "< 0.95",
        severity: "critical",
        notifications: ["email:admin@company.com"],
      },
      {
        name: "任务队列积压",
        metric: "task_queued_count",
        condition: "> 100",
        severity: "warning",
        notifications: ["slack:#alerts"],
      },
    ],
  },
}
```

**测试验证**：
- 新增测试验证指标采集
- 新增测试验证告警触发

---

## 三、开发计划

### 3.1 任务分解

| 任务 | 优先级 | 预计工作量 | 依赖 |
|------|--------|------------|------|
| 增强任务状态机 | P0 | 2 天 | 无 |
| 新增重试机制 | P0 | 2 天 | 状态机 |
| 增强通知系统 | P0 | 3 天 | 无 |
| 新增用户解析器 | P1 | 2 天 | 无 |
| 新增 RBAC 中间件 | P1 | 3 天 | 用户解析器 |
| 新增指标采集器 | P2 | 2 天 | 无 |
| 新增告警管理器 | P2 | 3 天 | 指标采集器 |

### 3.2 里程碑

| 里程碑 | 时间点 | 交付物 |
|--------|--------|--------|
| M1 | Week 1 | 任务保障机制（重试、通知） |
| M2 | Week 2 | 权限系统（RBAC） |
| M3 | Week 3 | 监控与告警 |
| M4 | Week 4 | 集成测试、文档 |

---

## 四、测试策略

### 4.1 现有测试运行

```bash
# 核心任务测试
pnpm test src/tasks/task-registry.test.ts

# 子代理通知测试
pnpm test src/agents/subagent-announce.test.ts

# 权限测试
pnpm test src/agents/tools/sessions-access.test.ts

# 完整测试
pnpm test
```

### 4.2 新增测试

| 测试文件 | 测试内容 |
|---------|---------|
| `src/tasks/task-retry.test.ts` | 重试机制 |
| `src/monitoring/notification-service.test.ts` | 通知服务 |
| `src/enterprise/rbac-middleware.test.ts` | RBAC 中间件 |
| `src/enterprise/user-resolver.test.ts` | 用户解析 |
| `src/monitoring/metrics-collector.test.ts` | 指标采集 |
| `src/monitoring/alert-manager.test.ts` | 告警管理 |

### 4.3 端到端测试场景

| 场景 | 步骤 | 预期结果 |
|------|------|---------|
| 任务成功执行 | 创建任务 → 执行 → 完成 | 收到成功通知 |
| 任务失败重试 | 创建任务 → 失败 → 重试 | 自动重试指定次数 |
| 权限验证 | 不同角色执行操作 | 符合权限矩阵 |
| 告警触发 | 指标超过阈值 | 触发告警通知 |

---

## 五、风险与缓解

| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| 性能影响 | 新增功能可能影响性能 | 性能测试、缓存优化 |
| 兼容性 | 改造可能影响现有功能 | 完整回归测试 |
| 配置复杂度 | 企业配置较复杂 | 提供配置模板 |

---

## 六、快速开始

### 6.1 验证现有功能

```bash
# 安装依赖
pnpm install

# 运行核心测试
pnpm test src/tasks/task-registry.test.ts
pnpm test src/agents/subagent-announce.test.ts
pnpm test src/agents/tools/sessions-access.test.ts
```

### 6.2 配置示例

创建企业配置文件 `~/.openclaw/enterprise/config.json5`：

```json5
{
  // Phase 1: 任务保障
  taskRetry: {
    maxRetries: 3,
    retryDelayMs: 1000,
    backoffMultiplier: 2,
  },
  
  notifications: {
    channels: {
      email: {
        enabled: true,
        smtp: {
          host: "smtp.company.com",
          port: 587,
          user: "openclaw@company.com",
        },
      },
    },
    policies: {
      onSuccess: ["email"],
      onFailure: ["email"],
    },
  },
  
  // Phase 2: 权限系统
  enterprise: {
    users: [
      {
        id: "admin-001",
        name: "系统管理员",
        email: "admin@company.com",
        roles: ["admin"],
        allowedAgents: ["*"],
      },
    ],
  },
}
```

---

## 七、关键文件索引

### 7.1 现有文件

| 文件路径 | 功能 |
|---------|------|
| `src/tasks/task-registry.ts` | 任务管理核心 |
| `src/tasks/task-registry.store.sqlite.ts` | SQLite 存储 |
| `src/agents/subagent-announce.ts` | 子代理通知 |
| `src/agents/tools/sessions-access.ts` | 会话权限 |

### 7.2 新增文件

| 文件路径 | 功能 | 阶段 |
|---------|------|------|
| `src/tasks/task-retry.ts` | 重试机制 | Phase 1 |
| `src/monitoring/notification-service.ts` | 通知服务 | Phase 1 |
| `src/enterprise/user-resolver.ts` | 用户解析 | Phase 2 |
| `src/enterprise/rbac-middleware.ts` | RBAC 中间件 | Phase 2 |
| `src/monitoring/metrics-collector.ts` | 指标采集 | Phase 3 |
| `src/monitoring/alert-manager.ts` | 告警管理 | Phase 3 |

---

## 八、下一步行动

1. **立即执行**：运行现有测试，验证当前状态
   ```bash
   pnpm test src/tasks/task-registry.test.ts
   ```

2. **第一周**：实现 Phase 1（任务保障与通知）
   - 增强任务状态机
   - 实现重试机制
   - 实现通知服务

3. **第二周**：实现 Phase 2（权限系统）
   - 实现用户解析器
   - 实现 RBAC 中间件

4. **第三周**：实现 Phase 3（监控与告警）
   - 实现指标采集器
   - 实现告警管理器

5. **第四周**：集成测试与文档
   - 端到端测试
   - 完善文档
