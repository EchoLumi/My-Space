---
title: GitHub OAuth第三方登录完整实现指南
published: 2024-02-20
description: 从零实现GitHub OAuth 2.0第三方登录，包括前后端完整代码和最佳实践
tags: [OAuth, GitHub, 第三方登录, 身份认证]
category: 后端开发
draft: false
---

## OAuth 2.0 授权流程

GitHub OAuth遵循标准的OAuth 2.0授权码模式：

```mermaid
sequenceDiagram
    participant User as 用户
    participant Client as 客户端应用
    participant GitHub as GitHub
    participant Server as 后端服务器
    
    User->>Client: 点击"使用GitHub登录"
    Client->>GitHub: 重定向到授权页面
    GitHub->>User: 显示授权确认页面
    User->>GitHub: 同意授权
    GitHub->>Client: 重定向回调URL + code
    Client->>Server: 发送code到后端
    Server->>GitHub: 用code换取access_token
    GitHub->>Server: 返回access_token
    Server->>GitHub: 用token获取用户信息
    GitHub->>Server: 返回用户信息
    Server->>Client: 返回JWT token
```

## 第一步：在GitHub创建OAuth应用

1. 访问 GitHub Settings > Developer settings > OAuth Apps
2. 点击 "New OAuth App"
3. 填写应用信息：
   - Application name: 你的应用名称
   - Homepage URL: `http://localhost:3000`
   - Authorization callback URL: `http://localhost:3000/api/auth/github/callback`

4. 获取 Client ID 和 Client Secret

## 第二步：环境配置

```bash
# .env
GITHUB_CLIENT_ID=your_client_id
GITHUB_CLIENT_SECRET=your_client_secret
GITHUB_CALLBACK_URL=http://localhost:3000/api/auth/github/callback
JWT_SECRET=your_jwt_secret
```

## 第三步：前端实现

### React登录按钮组件

```tsx
// components/GitHubLoginButton.tsx
import { useState } from 'react';

export function GitHubLoginButton() {
  const [loading, setLoading] = useState(false);

  const handleLogin = () => {
    const clientId = process.env.NEXT_PUBLIC_GITHUB_CLIENT_ID;
    const redirectUri = encodeURIComponent(
      `${window.location.origin}/api/auth/github/callback`
    );
    const scope = 'read:user user:email';
    const state = generateRandomState(); // 防止CSRF攻击
    
    // 保存state到sessionStorage
    sessionStorage.setItem('github_oauth_state', state);
    
    const githubAuthUrl = 
      `https://github.com/login/oauth/authorize?` +
      `client_id=${clientId}&` +
      `redirect_uri=${redirectUri}&` +
      `scope=${scope}&` +
      `state=${state}`;
    
    window.location.href = githubAuthUrl;
  };

  return (
    <button
      onClick={handleLogin}
      disabled={loading}
      className="flex items-center gap-2 px-4 py-2 bg-gray-900 text-white rounded-lg hover:bg-gray-800"
    >
      <svg className="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
        <path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/>
      </svg>
      使用 GitHub 登录
    </button>
  );
}

function generateRandomState(): string {
  return Math.random().toString(36).substring(2, 15);
}
```


### 回调页面处理

```tsx
// pages/api/auth/github/callback.tsx
import { useEffect } from 'react';
import { useRouter } from 'next/router';

export default function GitHubCallback() {
  const router = useRouter();

  useEffect(() => {
    const handleCallback = async () => {
      const { code, state } = router.query;
      
      // 验证state防止CSRF
      const savedState = sessionStorage.getItem('github_oauth_state');
      if (state !== savedState) {
        console.error('State mismatch - possible CSRF attack');
        router.push('/login?error=invalid_state');
        return;
      }
      
      try {
        // 发送code到后端
        const response = await fetch('/api/auth/github', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ code })
        });
        
        const data = await response.json();
        
        if (data.token) {
          // 保存JWT token
          localStorage.setItem('auth_token', data.token);
          router.push('/dashboard');
        } else {
          router.push('/login?error=auth_failed');
        }
      } catch (error) {
        console.error('Authentication error:', error);
        router.push('/login?error=server_error');
      }
    };

    if (router.query.code) {
      handleCallback();
    }
  }, [router.query]);

  return (
    <div className="flex items-center justify-center min-h-screen">
      <div className="text-center">
        <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-gray-900 mx-auto"></div>
        <p className="mt-4 text-gray-600">正在登录...</p>
      </div>
    </div>
  );
}
```

## 第四步：后端实现

### Node.js + Express 实现

```typescript
// routes/auth.ts
import express from 'express';
import axios from 'axios';
import jwt from 'jsonwebtoken';

const router = express.Router();

interface GitHubUser {
  id: number;
  login: string;
  email: string;
  name: string;
  avatar_url: string;
}

// 用code换取access_token
router.post('/auth/github', async (req, res) => {
  const { code } = req.body;

  try {
    // 1. 用code换取access_token
    const tokenResponse = await axios.post(
      'https://github.com/login/oauth/access_token',
      {
        client_id: process.env.GITHUB_CLIENT_ID,
        client_secret: process.env.GITHUB_CLIENT_SECRET,
        code,
        redirect_uri: process.env.GITHUB_CALLBACK_URL
      },
      {
        headers: { Accept: 'application/json' }
      }
    );

    const { access_token } = tokenResponse.data;

    if (!access_token) {
      return res.status(400).json({ error: 'Failed to get access token' });
    }

    // 2. 用access_token获取用户信息
    const userResponse = await axios.get<GitHubUser>(
      'https://api.github.com/user',
      {
        headers: {
          Authorization: `Bearer ${access_token}`,
          Accept: 'application/json'
        }
      }
    );

    const githubUser = userResponse.data;

    // 3. 获取用户邮箱（如果主信息中没有）
    if (!githubUser.email) {
      const emailResponse = await axios.get(
        'https://api.github.com/user/emails',
        {
          headers: {
            Authorization: `Bearer ${access_token}`,
            Accept: 'application/json'
          }
        }
      );
      
      const primaryEmail = emailResponse.data.find(
        (email: any) => email.primary
      );
      githubUser.email = primaryEmail?.email;
    }

    // 4. 在数据库中查找或创建用户
    let user = await db.users.findUnique({
      where: { githubId: githubUser.id.toString() }
    });

    if (!user) {
      user = await db.users.create({
        data: {
          githubId: githubUser.id.toString(),
          username: githubUser.login,
          email: githubUser.email,
          name: githubUser.name,
          avatar: githubUser.avatar_url,
          provider: 'github'
        }
      });
    } else {
      // 更新用户信息
      user = await db.users.update({
        where: { id: user.id },
        data: {
          username: githubUser.login,
          name: githubUser.name,
          avatar: githubUser.avatar_url,
          lastLoginAt: new Date()
        }
      });
    }

    // 5. 生成JWT token
    const token = jwt.sign(
      {
        userId: user.id,
        email: user.email,
        provider: 'github'
      },
      process.env.JWT_SECRET!,
      { expiresIn: '7d' }
    );

    res.json({
      token,
      user: {
        id: user.id,
        username: user.username,
        email: user.email,
        name: user.name,
        avatar: user.avatar
      }
    });

  } catch (error) {
    console.error('GitHub OAuth error:', error);
    res.status(500).json({ error: 'Authentication failed' });
  }
});

export default router;
```

### 认证中间件

```typescript
// middleware/auth.ts
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';

interface JWTPayload {
  userId: string;
  email: string;
  provider: string;
}

export function authenticateToken(
  req: Request,
  res: Response,
  next: NextFunction
) {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1];

  if (!token) {
    return res.status(401).json({ error: 'Access token required' });
  }

  try {
    const payload = jwt.verify(
      token,
      process.env.JWT_SECRET!
    ) as JWTPayload;
    
    req.user = payload;
    next();
  } catch (error) {
    return res.status(403).json({ error: 'Invalid or expired token' });
  }
}

// 使用示例
router.get('/api/profile', authenticateToken, async (req, res) => {
  const user = await db.users.findUnique({
    where: { id: req.user.userId }
  });
  res.json(user);
});
```

## 数据库模型

```prisma
// schema.prisma
model User {
  id          String   @id @default(cuid())
  githubId    String?  @unique
  username    String   @unique
  email       String   @unique
  name        String?
  avatar      String?
  provider    String   // 'github', 'google', 'email'
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  lastLoginAt DateTime?
}
```

## 安全最佳实践

### 1. State参数防CSRF

```typescript
// 生成加密的state
import crypto from 'crypto';

function generateSecureState(): string {
  return crypto.randomBytes(32).toString('hex');
}

// 验证state
function verifyState(receivedState: string, savedState: string): boolean {
  return crypto.timingSafeEqual(
    Buffer.from(receivedState),
    Buffer.from(savedState)
  );
}
```

### 2. Token安全存储

```typescript
// 使用HttpOnly Cookie存储token（更安全）
res.cookie('auth_token', token, {
  httpOnly: true,
  secure: process.env.NODE_ENV === 'production',
  sameSite: 'lax',
  maxAge: 7 * 24 * 60 * 60 * 1000 // 7天
});
```

### 3. 刷新Token机制

```typescript
interface TokenPair {
  accessToken: string;
  refreshToken: string;
}

function generateTokenPair(userId: string): TokenPair {
  const accessToken = jwt.sign(
    { userId },
    process.env.JWT_SECRET!,
    { expiresIn: '15m' }
  );
  
  const refreshToken = jwt.sign(
    { userId, type: 'refresh' },
    process.env.JWT_REFRESH_SECRET!,
    { expiresIn: '7d' }
  );
  
  return { accessToken, refreshToken };
}

// 刷新token端点
router.post('/auth/refresh', async (req, res) => {
  const { refreshToken } = req.body;
  
  try {
    const payload = jwt.verify(
      refreshToken,
      process.env.JWT_REFRESH_SECRET!
    ) as any;
    
    if (payload.type !== 'refresh') {
      throw new Error('Invalid token type');
    }
    
    const tokens = generateTokenPair(payload.userId);
    res.json(tokens);
  } catch (error) {
    res.status(403).json({ error: 'Invalid refresh token' });
  }
});
```

## 错误处理

```typescript
class OAuthError extends Error {
  constructor(
    public code: string,
    message: string,
    public statusCode: number = 400
  ) {
    super(message);
    this.name = 'OAuthError';
  }
}

// 统一错误处理
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  if (err instanceof OAuthError) {
    return res.status(err.statusCode).json({
      error: err.code,
      message: err.message
    });
  }
  
  console.error('Unexpected error:', err);
  res.status(500).json({ error: 'internal_server_error' });
});
```

## 测试

```typescript
// __tests__/github-oauth.test.ts
import { describe, it, expect, vi } from 'vitest';
import axios from 'axios';

vi.mock('axios');

describe('GitHub OAuth', () => {
  it('should exchange code for access token', async () => {
    const mockResponse = {
      data: { access_token: 'gho_test_token' }
    };
    
    vi.mocked(axios.post).mockResolvedValue(mockResponse);
    
    const response = await axios.post(
      'https://github.com/login/oauth/access_token',
      { code: 'test_code' }
    );
    
    expect(response.data.access_token).toBe('gho_test_token');
  });
});
```

## 总结

实现GitHub OAuth登录的关键步骤：

1. 在GitHub创建OAuth应用获取凭证
2. 前端引导用户到GitHub授权页面
3. 处理回调获取授权码
4. 后端用授权码换取access_token
5. 用token获取用户信息并创建会话
6. 实施安全措施（state验证、token刷新等）

这套方案可以轻松扩展到其他OAuth提供商（Google、微软等）。
