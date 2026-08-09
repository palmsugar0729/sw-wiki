---
name: email-verification-plan
description: 3.0 邮件验证功能方案：Resend + D1 + API 端点设计
metadata:
  type: project
---

## 背景

当前注册即自动验证邮箱（`email_verified` 直接设为 1），用户希望在 3.0 阶段接入真实邮件验证服务后，再将站点公开推广（做视频告诉粉丝）。

## 推荐方案

使用 **Resend**（100 封/天免费额度，SDK 简洁，小体量项目足够）。

## 需改动的内容

### 1. 数据库 migration
`migrations/0002_email_verify.sql`：
- users 表新增 `verify_token TEXT` + `verify_token_expires TEXT`

### 2. 新建邮件模块
`workers/email.ts`：
- 封装 Resend API 调用
- 生成验证链接：`https://sw-wiki.com/api/auth/verify-email?token=xxx`
- 模板：HTML 邮件，含验证按钮 + 说明文字

### 3. 改动注册逻辑
`workers/auth.ts` 的 `handleRegister`：
- 去掉 `markEmailVerified` 自动验证
- 改为生成随机 verify_token（crypto.randomUUID）+ 24h 过期时间
- 注册后调用 email 模块发送验证邮件
- 注册响应提示用户查收邮件

### 4. 新增验证端点
`functions/api/[[route]].ts`：
- `GET /api/auth/verify-email?token=xxx`
- 查 token 是否有效且未过期 → 标记 `email_verified=1` → 清除 token
- 返回验证成功/失败页面（或重定向到首页带提示）

### 可选：登录限制
- 未验证用户登录时提示"请先验证邮箱"

## 讨论决策

- 服务商：Resend（待用户确认）
- 验证链接有效期：24h
- 是否限制未验证用户登录：待讨论
