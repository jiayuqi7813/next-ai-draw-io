# Next AI Draw.io 安全评估报告

## Security Assessment Report

**评估日期 / Assessment Date:** 2026-02-03  
**项目 / Project:** Next AI Draw.io  
**版本 / Version:** 0.4.12  

---

## 目录 / Table of Contents

1. [执行摘要 / Executive Summary](#1-执行摘要--executive-summary)
2. [风险等级说明 / Risk Level Definitions](#2-风险等级说明--risk-level-definitions)
3. [发现的安全问题 / Security Findings](#3-发现的安全问题--security-findings)
4. [详细分析 / Detailed Analysis](#4-详细分析--detailed-analysis)
5. [修复建议 / Remediation Recommendations](#5-修复建议--remediation-recommendations)
6. [安全最佳实践 / Security Best Practices](#6-安全最佳实践--security-best-practices)

---

## 1. 执行摘要 / Executive Summary

本报告对 Next AI Draw.io 项目进行了全面的安全评估，涵盖 OWASP Top 10、逻辑漏洞、远程代码执行(RCE)等安全风险。

This report provides a comprehensive security assessment of the Next AI Draw.io project, covering OWASP Top 10, logic vulnerabilities, Remote Code Execution (RCE), and other security risks.

### 关键发现统计 / Key Findings Summary

| 风险等级 / Risk Level | 数量 / Count |
|----------------------|--------------|
| 严重 / Critical      | 0            |
| 高危 / High          | 2            |
| 中危 / Medium        | 5            |
| 低危 / Low           | 4            |
| 信息 / Info          | 3            |

---

## 2. 风险等级说明 / Risk Level Definitions

| 等级 / Level | 描述 / Description |
|-------------|-------------------|
| **严重 / Critical** | 可能导致系统被完全控制或大规模数据泄露 / Could lead to complete system compromise or large-scale data breach |
| **高危 / High** | 可能导致严重的安全影响，需要立即修复 / Could lead to serious security impact, requires immediate remediation |
| **中危 / Medium** | 存在潜在风险，应在下一版本中修复 / Potential risk exists, should be fixed in next release |
| **低危 / Low** | 较小的安全风险，可按计划修复 / Minor security risk, can be fixed as scheduled |
| **信息 / Info** | 安全建议或最佳实践 / Security recommendations or best practices |

---

## 3. 发现的安全问题 / Security Findings

### 3.1 高危问题 / High Risk Issues

#### VULN-001: SSRF 保护可被绕过 / SSRF Protection Bypass

**位置 / Location:** `lib/ssrf-protection.ts`

**描述 / Description:**
SSRF 保护功能默认允许访问私有网络（`ALLOW_PRIVATE_URLS` 默认为 `true`）。攻击者可能利用此功能访问内部服务或云元数据端点。

The SSRF protection is disabled by default (`ALLOW_PRIVATE_URLS` defaults to `true`). Attackers may exploit this to access internal services or cloud metadata endpoints.

**受影响的代码 / Affected Code:**
```typescript
// lib/ssrf-protection.ts
export const allowPrivateUrls = process.env.ALLOW_PRIVATE_URLS !== "false"
```

**风险 / Risk:**
- 访问云提供商元数据服务 (169.254.169.254)
- 访问内部网络服务
- 信息泄露

**修复建议 / Remediation:**
```typescript
// 建议默认禁用私有URL访问
export const allowPrivateUrls = process.env.ALLOW_PRIVATE_URLS === "true"
```

---

#### VULN-002: 访问码验证缺乏速率限制 / Access Code Verification Lacks Rate Limiting

**位置 / Location:** `app/api/verify-access-code/route.ts`

**描述 / Description:**
访问码验证端点没有实现速率限制，攻击者可以进行暴力破解攻击。

The access code verification endpoint lacks rate limiting, allowing brute-force attacks.

**受影响的代码 / Affected Code:**
```typescript
// app/api/verify-access-code/route.ts
export async function POST(req: Request) {
    // 没有速率限制检查
    // No rate limiting check
    if (!accessCodes.includes(accessCodeHeader)) {
        return Response.json(
            { valid: false, message: "Invalid access code" },
            { status: 401 },
        )
    }
}
```

**风险 / Risk:**
- 暴力破解访问码
- 未授权访问系统

**修复建议 / Remediation:**
- 实现基于 IP 的速率限制
- 增加访问码尝试失败后的延迟
- 记录异常的访问尝试

---

### 3.2 中危问题 / Medium Risk Issues

#### VULN-003: XSS 风险 - dangerouslySetInnerHTML 使用 / XSS Risk - dangerouslySetInnerHTML Usage

**位置 / Location:** `components/quota-limit-toast.tsx`, `app/[lang]/layout.tsx`

**描述 / Description:**
代码中使用了 `dangerouslySetInnerHTML` 来渲染 HTML 内容。虽然当前内容来自静态的国际化文件，但如果这些文件被恶意修改，可能导致 XSS 攻击。

The code uses `dangerouslySetInnerHTML` to render HTML content. While current content comes from static i18n files, malicious modification of these files could lead to XSS attacks.

**受影响的代码 / Affected Code:**
```typescript
// components/quota-limit-toast.tsx:80-86
<p dangerouslySetInnerHTML={{
    __html: formatMessage(dict.quota.doubaoSponsorship, { link: "..." }),
}}/>
<p dangerouslySetInnerHTML={{ __html: dict.quota.tip }} />
```

**风险 / Risk:**
- 如果 i18n 文件被污染，可能执行恶意脚本
- 供应链攻击风险

**修复建议 / Remediation:**
- 使用 React 组件替代原始 HTML
- 如必须使用 HTML，请确保内容经过净化 (sanitization)
- 考虑使用 DOMPurify 库

---

#### VULN-004: CORS 配置过于宽松 / Overly Permissive CORS Configuration

**位置 / Location:** `edge-functions/api/edgeai/chat/completions.ts`, `packages/mcp-server/src/http-server.ts`

**描述 / Description:**
CORS 配置允许来自任何来源的请求 (`Access-Control-Allow-Origin: *`)，这可能导致跨站请求伪造 (CSRF) 风险。

CORS configuration allows requests from any origin (`Access-Control-Allow-Origin: *`), which may lead to Cross-Site Request Forgery (CSRF) risks.

**受影响的代码 / Affected Code:**
```typescript
// edge-functions/api/edgeai/chat/completions.ts
const CORS_HEADERS = {
    "Access-Control-Allow-Origin": "*",
    // ...
}

// packages/mcp-server/src/http-server.ts
res.setHeader("Access-Control-Allow-Origin", "*")
```

**风险 / Risk:**
- 任何网站都可以调用 API
- 可能被用于发起 CSRF 攻击

**修复建议 / Remediation:**
- 配置允许的来源白名单
- 使用环境变量配置允许的域名
- 实现 CSRF token 验证

---

#### VULN-005: 配额管理失败时默认放行 / Quota Management Fails Open

**位置 / Location:** `lib/dynamo-quota-manager.ts`

**描述 / Description:**
当配额检查发生错误时，系统默认允许请求继续 (fail-open)。这可能被利用来绕过配额限制。

When quota checking encounters errors, the system allows requests to continue by default (fail-open). This could be exploited to bypass quota limits.

**受影响的代码 / Affected Code:**
```typescript
// lib/dynamo-quota-manager.ts:165-170
// Other DynamoDB errors - fail open
console.error(`[quota] DynamoDB error (fail-open)...`)
return { allowed: true }
```

**风险 / Risk:**
- 配额系统可被绕过
- 可能导致资源滥用

**修复建议 / Remediation:**
- 考虑实现 fail-close 策略
- 添加断路器模式
- 实现本地缓存的配额检查作为后备

---

#### VULN-006: 用户 ID 生成算法可预测 / Predictable User ID Generation

**位置 / Location:** `lib/user-id.ts`

**描述 / Description:**
用户 ID 通过 Base64 编码 IP 地址生成，这种方法是可逆的，可能泄露用户 IP 地址。

User IDs are generated by Base64 encoding IP addresses, which is reversible and may leak user IP addresses.

**受影响的代码 / Affected Code:**
```typescript
// lib/user-id.ts
export function getUserIdFromRequest(req: Request): string {
    const forwardedFor = req.headers.get("x-forwarded-for")
    const rawIp = forwardedFor?.split(",")[0]?.trim() || "anonymous"
    return rawIp === "anonymous"
        ? rawIp
        : `user-${Buffer.from(rawIp).toString("base64url")}`
}
```

**风险 / Risk:**
- 用户 IP 地址可能被泄露
- 用户跟踪和识别

**修复建议 / Remediation:**
- 使用单向哈希函数（如 SHA-256）
- 添加应用级别的 salt
- 考虑隐私保护的用户标识方案

---

#### VULN-007: Electron 应用安全配置 / Electron Application Security Configuration

**位置 / Location:** `electron/main/index.ts`, `electron/preload/index.ts`

**描述 / Description:**
Electron 应用正确使用了 `contextBridge` 和 preload 脚本，但 `webContents.setWindowOpenHandler` 的配置可能允许不安全的窗口创建。

The Electron app correctly uses `contextBridge` and preload scripts, but the `webContents.setWindowOpenHandler` configuration may allow unsafe window creation.

**受影响的代码 / Affected Code:**
```typescript
// electron/main/index.ts
contents.setWindowOpenHandler(({ url }) => {
    if (url.includes("diagrams.net") || url.includes("draw.io") || 
        url.startsWith("http://localhost")) {
        return { action: "allow" }  // 可能存在风险
    }
    // ...
})
```

**风险 / Risk:**
- localhost URL 可能被滥用
- 潜在的开放重定向风险

**修复建议 / Remediation:**
- 严格验证允许的 URL
- 使用完整的 URL 匹配而非子字符串匹配
- 考虑使用 URL 白名单

---

### 3.3 低危问题 / Low Risk Issues

#### VULN-008: 错误消息可能泄露敏感信息 / Error Messages May Leak Sensitive Information

**位置 / Location:** `app/api/chat/route.ts`

**描述 / Description:**
在开发模式下，错误响应包含详细的堆栈跟踪和错误细节，这些信息可能泄露系统架构。

In development mode, error responses include detailed stack traces and error details, which may reveal system architecture.

**受影响的代码 / Affected Code:**
```typescript
// app/api/chat/route.ts
return Response.json({
    error: safeMessage,
    ...(isDev && {
        details: message,
        stack: error instanceof Error ? error.stack : undefined,
    }),
}, { status })
```

**风险 / Risk:**
- 开发环境可能暴露敏感信息
- 攻击者可获取系统结构信息

**修复建议 / Remediation:**
- 确保生产环境的 `NODE_ENV` 正确设置
- 不要在生产环境返回堆栈跟踪

---

#### VULN-009: 文件上传大小限制可在客户端绕过 / File Upload Size Limit Can Be Bypassed Client-Side

**位置 / Location:** `lib/chat-helpers.ts`

**描述 / Description:**
虽然服务器端有文件大小验证，但限制常量同时在客户端和服务器端定义，可能导致不一致。

While there is server-side file size validation, the limit constants are defined on both client and server, potentially leading to inconsistencies.

**受影响的代码 / Affected Code:**
```typescript
// lib/chat-helpers.ts
export const MAX_FILE_SIZE = 2 * 1024 * 1024 // 2MB
export const MAX_FILES = 5
```

**修复建议 / Remediation:**
- 确保服务器端验证是权威的
- 统一配置管理

---

#### VULN-010: innerHTML 用于 HTML 实体解码 / innerHTML Used for HTML Entity Decoding

**位置 / Location:** `lib/utils.ts`

**描述 / Description:**
代码使用 `innerHTML` 进行 HTML 实体解码。虽然输入来自内部 XML 处理，但这种模式存在潜在风险。

The code uses `innerHTML` for HTML entity decoding. While the input comes from internal XML processing, this pattern poses potential risks.

**受影响的代码 / Affected Code:**
```typescript
// lib/utils.ts:1690-1700
function decodeHtmlEntities(str: string) {
    const textarea = document.createElement("textarea")
    textarea.innerHTML = str
    return textarea.value
}
```

**修复建议 / Remediation:**
- 使用专门的 HTML 实体解码库
- 或使用 DOMParser 进行安全解析

---

#### VULN-011: 会话 TTL 清理可能存在竞态条件 / Session TTL Cleanup May Have Race Condition

**位置 / Location:** `packages/mcp-server/src/http-server.ts`

**描述 / Description:**
会话清理使用 `setInterval`，在高并发情况下可能存在竞态条件。

Session cleanup uses `setInterval`, which may have race conditions under high concurrency.

**风险 / Risk:**
- 会话可能在清理过程中被访问
- 数据不一致

**修复建议 / Remediation:**
- 使用锁或原子操作
- 考虑使用更健壮的会话管理方案

---

### 3.4 信息性发现 / Informational Findings

#### INFO-001: Dockerfile 安全配置良好 / Dockerfile Security Configuration is Good

**描述 / Description:**
Dockerfile 使用了多阶段构建，并使用非 root 用户运行应用程序，这是良好的安全实践。

The Dockerfile uses multi-stage builds and runs the application as a non-root user, which is a good security practice.

**良好实践 / Good Practices:**
- ✅ 多阶段构建减少攻击面
- ✅ 使用非 root 用户 (nextjs:nodejs)
- ✅ 禁用 Next.js 遥测

---

#### INFO-002: 路径遍历保护已实现 / Path Traversal Protection Implemented

**位置 / Location:** `app/api/chat/route.ts`

**描述 / Description:**
`get_shape_library` 工具正确实现了路径遍历保护。

The `get_shape_library` tool correctly implements path traversal protection.

**良好实践 / Good Practices:**
```typescript
// 输入净化
const sanitizedLibrary = library.toLowerCase().replace(/[^a-z0-9_-]/g, "")

// 路径验证
const resolvedPath = path.resolve(filePath)
if (!resolvedPath.startsWith(path.resolve(baseDir))) {
    return `Invalid library path.`
}
```

---

#### INFO-003: API 密钥安全处理 / API Key Security Handling

**位置 / Location:** `app/api/chat/route.ts`

**描述 / Description:**
错误处理中包含了防止泄露 API 密钥的安全过滤。

Error handling includes security filters to prevent API key leakage.

**良好实践 / Good Practices:**
```typescript
// 防止泄露敏感信息
const safeMessage = lowerMessage.includes("key") || 
    lowerMessage.includes("token") || ...
    ? "Authentication failed. Please check your credentials."
    : message
```

---

## 4. 详细分析 / Detailed Analysis

### 4.1 OWASP Top 10 对照分析 / OWASP Top 10 Analysis

| OWASP 类别 / Category | 状态 / Status | 备注 / Notes |
|----------------------|--------------|-------------|
| A01:2021 - 访问控制失效 / Broken Access Control | ⚠️ 中危 | 访问码缺乏速率限制 |
| A02:2021 - 加密机制失效 / Cryptographic Failures | ✅ 良好 | 未发现明显问题 |
| A03:2021 - 注入 / Injection | ⚠️ 低危 | XSS 风险可控 |
| A04:2021 - 不安全设计 / Insecure Design | ⚠️ 中危 | SSRF 默认配置 |
| A05:2021 - 安全配置错误 / Security Misconfiguration | ⚠️ 中危 | CORS 过于宽松 |
| A06:2021 - 自带缺陷和过时组件 / Vulnerable Components | ℹ️ 待检查 | 建议定期扫描依赖 |
| A07:2021 - 身份识别和验证失效 / Authentication Failures | ⚠️ 高危 | 缺乏速率限制 |
| A08:2021 - 软件和数据完整性失效 / Integrity Failures | ✅ 良好 | 使用 Zod 验证 |
| A09:2021 - 安全日志和监控失效 / Logging Failures | ⚠️ 低危 | 建议增强日志 |
| A10:2021 - SSRF / Server-Side Request Forgery | ⚠️ 高危 | 默认允许私有URL |

### 4.2 代码执行风险分析 / Code Execution Risk Analysis

**RCE (远程代码执行) 评估:**
- ❌ 未发现 `eval()` 用于动态代码执行
- ❌ 未发现 `child_process` 的不安全使用
- ❌ 未发现模板注入漏洞
- ✅ XML 处理使用 DOMParser，未发现 XXE 风险

### 4.3 数据处理安全分析 / Data Handling Security Analysis

| 数据类型 / Data Type | 处理方式 / Handling | 评估 / Assessment |
|---------------------|--------------------|--------------------|
| API 密钥 / API Keys | 客户端存储 (localStorage) | ⚠️ 可接受，但敏感 |
| 会话数据 / Session Data | IndexedDB | ✅ 良好 |
| 用户输入 / User Input | Zod 验证 | ✅ 良好 |
| 文件上传 / File Upload | 大小限制 + 类型检查 | ✅ 良好 |

---

## 5. 修复建议 / Remediation Recommendations

### 高优先级 / High Priority

1. **SSRF 保护增强**
   ```typescript
   // lib/ssrf-protection.ts
   // 建议修改默认值为 false
   export const allowPrivateUrls = process.env.ALLOW_PRIVATE_URLS === "true"
   ```

2. **实现速率限制**
   ```typescript
   // 使用 IP 或 fingerprint 进行速率限制
   const rateLimiter = new Map<string, { count: number; resetTime: number }>()
   
   function checkRateLimit(ip: string, maxAttempts: number, windowMs: number): boolean {
       const now = Date.now()
       const record = rateLimiter.get(ip)
       
       if (!record || now > record.resetTime) {
           rateLimiter.set(ip, { count: 1, resetTime: now + windowMs })
           return true
       }
       
       if (record.count >= maxAttempts) {
           return false
       }
       
       record.count++
       return true
   }
   ```

### 中优先级 / Medium Priority

3. **CORS 配置收紧**
   ```typescript
   const ALLOWED_ORIGINS = process.env.ALLOWED_ORIGINS?.split(',') || []
   
   function getCorsHeaders(origin: string) {
       if (ALLOWED_ORIGINS.includes(origin) || ALLOWED_ORIGINS.includes('*')) {
           return { "Access-Control-Allow-Origin": origin }
       }
       return {}
   }
   ```

4. **用户 ID 哈希化**
   ```typescript
   import { createHash } from 'crypto'
   
   export function getUserIdFromRequest(req: Request): string {
       const forwardedFor = req.headers.get("x-forwarded-for")
       const rawIp = forwardedFor?.split(",")[0]?.trim() || "anonymous"
       if (rawIp === "anonymous") return rawIp
       
       const hash = createHash('sha256')
           .update(rawIp + process.env.USER_ID_SALT || '')
           .digest('hex')
           .substring(0, 16)
       return `user-${hash}`
   }
   ```

### 低优先级 / Low Priority

5. **使用安全的 HTML 实体解码**
   ```typescript
   // 使用 he 库进行 HTML 实体解码
   import { decode } from 'he'
   const xmlContent = decode(encodedContent)
   ```

6. **增强日志记录**
   - 添加安全事件日志
   - 记录异常访问模式
   - 实现告警机制

---

## 6. 安全最佳实践 / Security Best Practices

### 已实现的良好实践 / Implemented Good Practices ✅

1. **输入验证**: 使用 Zod schema 进行严格的输入验证
2. **非 root 容器运行**: Docker 容器以非特权用户运行
3. **路径遍历保护**: 文件系统操作有适当的路径验证
4. **敏感信息过滤**: 错误消息中过滤敏感关键词
5. **Electron 安全**: 正确使用 contextBridge 和 preload

### 建议实施的实践 / Recommended Practices 📋

1. **依赖安全扫描**: 定期运行 `npm audit` 并修复漏洞
2. **安全头设置**: 添加 CSP、X-Frame-Options 等安全头
3. **密钥管理**: 考虑使用密钥管理服务
4. **审计日志**: 实现详细的安全审计日志
5. **渗透测试**: 定期进行安全测试

---

## 附录 / Appendix

### 扫描范围 / Scope of Analysis

- API 端点安全
- 认证和授权机制
- 输入验证和数据处理
- 客户端安全 (XSS, CSRF)
- 服务器端安全 (SSRF, 注入)
- Electron 应用安全
- Docker 容器安全
- 配置安全

### 工具和方法 / Tools and Methodology

- 静态代码分析
- 模式匹配 (regex)
- OWASP 安全指南参考
- 代码审查

---

**报告编制 / Report Prepared By:** Security Assessment System  
**审核日期 / Review Date:** 2026-02-03

---

*此报告仅供内部安全评估使用。发现的问题应按优先级进行修复。*

*This report is for internal security assessment purposes only. Identified issues should be remediated according to priority.*
