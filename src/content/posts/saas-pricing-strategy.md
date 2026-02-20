---
title: SaaS产品定价策略与订阅管理实现
published: 2026-02-18
description: 探讨SaaS产品的定价模型、订阅管理系统设计，以及如何实现灵活的计费系统
tags: [SaaS, 订阅管理, 定价策略, 产品设计]
category: 产品设计
draft: false
---

## SaaS定价模型

### 1. 常见定价策略

#### 按用户数定价（Per User Pricing）

最常见的SaaS定价模式，适合协作工具。

```typescript
interface PricingPlan {
  name: string;
  pricePerUser: number;
  minUsers: number;
  maxUsers?: number;
}

const plans: PricingPlan[] = [
  { name: 'Starter', pricePerUser: 10, minUsers: 1, maxUsers: 5 },
  { name: 'Professional', pricePerUser: 25, minUsers: 5, maxUsers: 50 },
  { name: 'Enterprise', pricePerUser: 50, minUsers: 50 }
];

function calculatePrice(plan: PricingPlan, userCount: number): number {
  return plan.pricePerUser * userCount;
}
```

#### 分层定价（Tiered Pricing）

根据功能和使用量划分不同套餐。

```typescript
interface Tier {
  name: string;
  monthlyPrice: number;
  features: string[];
  limits: {
    storage: number; // GB
    apiCalls: number;
    projects: number;
  };
}

const tiers: Tier[] = [
  {
    name: 'Free',
    monthlyPrice: 0,
    features: ['基础功能', '社区支持'],
    limits: { storage: 1, apiCalls: 1000, projects: 3 }
  },
  {
    name: 'Pro',
    monthlyPrice: 29,
    features: ['所有基础功能', '高级分析', '优先支持'],
    limits: { storage: 50, apiCalls: 50000, projects: 50 }
  },
  {
    name: 'Enterprise',
    monthlyPrice: 99,
    features: ['所有Pro功能', '自定义集成', '专属客户经理'],
    limits: { storage: -1, apiCalls: -1, projects: -1 } // 无限制
  }
];
```

#### 按使用量计费（Usage-Based Pricing）

根据实际使用量收费，适合API服务和云服务。

```typescript
interface UsageMetrics {
  apiCalls: number;
  storage: number; // GB
  bandwidth: number; // GB
}

interface UsagePricing {
  apiCallPrice: number; // 每1000次调用
  storagePrice: number; // 每GB/月
  bandwidthPrice: number; // 每GB
}

const pricing: UsagePricing = {
  apiCallPrice: 0.01,
  storagePrice: 0.10,
  bandwidthPrice: 0.05
};

function calculateUsageCost(usage: UsageMetrics): number {
  return (
    (usage.apiCalls / 1000) * pricing.apiCallPrice +
    usage.storage * pricing.storagePrice +
    usage.bandwidth * pricing.bandwidthPrice
  );
}
```

## 订阅管理系统设计

### 数据模型

```typescript
// 订阅计划
interface SubscriptionPlan {
  id: string;
  name: string;
  price: number;
  billingCycle: 'monthly' | 'yearly';
  features: Feature[];
  trialDays: number;
}

// 订阅记录
interface Subscription {
  id: string;
  tenantId: string;
  planId: string;
  status: 'trial' | 'active' | 'past_due' | 'canceled' | 'expired';
  currentPeriodStart: Date;
  currentPeriodEnd: Date;
  cancelAtPeriodEnd: boolean;
  trialEnd?: Date;
  createdAt: Date;
  updatedAt: Date;
}

// 使用量记录
interface UsageRecord {
  id: string;
  tenantId: string;
  subscriptionId: string;
  metricName: string;
  quantity: number;
  timestamp: Date;
}
```

### 订阅生命周期管理

```typescript
class SubscriptionManager {
  // 创建订阅
  async createSubscription(
    tenantId: string,
    planId: string,
    withTrial: boolean = true
  ): Promise<Subscription> {
    const plan = await this.getPlan(planId);
    const now = new Date();
    
    const subscription: Subscription = {
      id: generateId(),
      tenantId,
      planId,
      status: withTrial ? 'trial' : 'active',
      currentPeriodStart: now,
      currentPeriodEnd: this.calculatePeriodEnd(now, plan.billingCycle),
      cancelAtPeriodEnd: false,
      trialEnd: withTrial ? addDays(now, plan.trialDays) : undefined,
      createdAt: now,
      updatedAt: now
    };
    
    await db.subscriptions.create({ data: subscription });
    return subscription;
  }
  
  // 升级/降级订阅
  async changeSubscription(
    subscriptionId: string,
    newPlanId: string,
    immediate: boolean = false
  ): Promise<Subscription> {
    const subscription = await db.subscriptions.findUnique({
      where: { id: subscriptionId }
    });
    
    if (immediate) {
      // 立即生效，计算按比例退款
      const prorationAmount = this.calculateProration(subscription);
      
      subscription.planId = newPlanId;
      subscription.updatedAt = new Date();
      
      await this.processProration(subscription, prorationAmount);
    } else {
      // 在当前周期结束时生效
      await db.subscriptionChanges.create({
        data: {
          subscriptionId,
          newPlanId,
          effectiveDate: subscription.currentPeriodEnd
        }
      });
    }
    
    await db.subscriptions.update({
      where: { id: subscriptionId },
      data: subscription
    });
    
    return subscription;
  }
  
  // 取消订阅
  async cancelSubscription(
    subscriptionId: string,
    immediately: boolean = false
  ): Promise<void> {
    if (immediately) {
      await db.subscriptions.update({
        where: { id: subscriptionId },
        data: {
          status: 'canceled',
          updatedAt: new Date()
        }
      });
    } else {
      await db.subscriptions.update({
        where: { id: subscriptionId },
        data: {
          cancelAtPeriodEnd: true,
          updatedAt: new Date()
        }
      });
    }
  }
  
  // 续订处理
  async renewSubscription(subscriptionId: string): Promise<void> {
    const subscription = await db.subscriptions.findUnique({
      where: { id: subscriptionId },
      include: { plan: true }
    });
    
    // 处理支付
    const paymentSuccess = await this.processPayment(subscription);
    
    if (paymentSuccess) {
      const newPeriodEnd = this.calculatePeriodEnd(
        subscription.currentPeriodEnd,
        subscription.plan.billingCycle
      );
      
      await db.subscriptions.update({
        where: { id: subscriptionId },
        data: {
          status: 'active',
          currentPeriodStart: subscription.currentPeriodEnd,
          currentPeriodEnd: newPeriodEnd,
          updatedAt: new Date()
        }
      });
    } else {
      await db.subscriptions.update({
        where: { id: subscriptionId },
        data: {
          status: 'past_due',
          updatedAt: new Date()
        }
      });
    }
  }
  
  private calculatePeriodEnd(start: Date, cycle: string): Date {
    return cycle === 'monthly' 
      ? addMonths(start, 1) 
      : addYears(start, 1);
  }
  
  private calculateProration(subscription: Subscription): number {
    const now = new Date();
    const totalDays = differenceInDays(
      subscription.currentPeriodEnd,
      subscription.currentPeriodStart
    );
    const remainingDays = differenceInDays(
      subscription.currentPeriodEnd,
      now
    );
    
    return (remainingDays / totalDays) * subscription.plan.price;
  }
}
```

## 使用量追踪与限制

```typescript
class UsageTracker {
  // 记录使用量
  async trackUsage(
    tenantId: string,
    metricName: string,
    quantity: number
  ): Promise<void> {
    await db.usageRecords.create({
      data: {
        id: generateId(),
        tenantId,
        subscriptionId: await this.getActiveSubscriptionId(tenantId),
        metricName,
        quantity,
        timestamp: new Date()
      }
    });
    
    // 更新缓存中的使用量
    await this.updateUsageCache(tenantId, metricName, quantity);
  }
  
  // 检查是否超出限制
  async checkLimit(
    tenantId: string,
    metricName: string,
    requestedQuantity: number = 1
  ): Promise<boolean> {
    const subscription = await this.getActiveSubscription(tenantId);
    const plan = subscription.plan;
    const limit = plan.limits[metricName];
    
    // -1 表示无限制
    if (limit === -1) return true;
    
    const currentUsage = await this.getCurrentUsage(tenantId, metricName);
    return (currentUsage + requestedQuantity) <= limit;
  }
  
  // 获取当前周期使用量
  async getCurrentUsage(
    tenantId: string,
    metricName: string
  ): Promise<number> {
    const subscription = await this.getActiveSubscription(tenantId);
    
    const result = await db.usageRecords.aggregate({
      where: {
        tenantId,
        metricName,
        timestamp: {
          gte: subscription.currentPeriodStart,
          lte: subscription.currentPeriodEnd
        }
      },
      _sum: { quantity: true }
    });
    
    return result._sum.quantity || 0;
  }
}
```

## 支付集成

```typescript
// Stripe集成示例
class PaymentProcessor {
  private stripe: Stripe;
  
  constructor() {
    this.stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);
  }
  
  // 创建客户
  async createCustomer(tenant: Tenant): Promise<string> {
    const customer = await this.stripe.customers.create({
      email: tenant.email,
      name: tenant.name,
      metadata: { tenantId: tenant.id }
    });
    
    return customer.id;
  }
  
  // 创建订阅
  async createStripeSubscription(
    customerId: string,
    priceId: string
  ): Promise<string> {
    const subscription = await this.stripe.subscriptions.create({
      customer: customerId,
      items: [{ price: priceId }],
      trial_period_days: 14,
      payment_behavior: 'default_incomplete',
      expand: ['latest_invoice.payment_intent']
    });
    
    return subscription.id;
  }
  
  // 处理Webhook
  async handleWebhook(event: Stripe.Event): Promise<void> {
    switch (event.type) {
      case 'customer.subscription.created':
        await this.handleSubscriptionCreated(event.data.object);
        break;
      case 'customer.subscription.updated':
        await this.handleSubscriptionUpdated(event.data.object);
        break;
      case 'customer.subscription.deleted':
        await this.handleSubscriptionDeleted(event.data.object);
        break;
      case 'invoice.payment_succeeded':
        await this.handlePaymentSucceeded(event.data.object);
        break;
      case 'invoice.payment_failed':
        await this.handlePaymentFailed(event.data.object);
        break;
    }
  }
}
```

## 总结

构建SaaS订阅系统的关键要素：

1. **灵活的定价模型** - 支持多种计费方式
2. **完善的订阅管理** - 处理升级、降级、取消等场景
3. **精确的使用量追踪** - 实时监控和限制
4. **可靠的支付集成** - 自动化计费和收款
5. **清晰的账单系统** - 透明的费用明细

选择合适的定价策略和技术架构，能够为SaaS产品的长期发展奠定坚实基础。
