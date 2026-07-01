---
name: secret-scanner
description: > 
  当任务需要检查代码中是否泄露了 API 密钥、Token、密码、数据库连接串等敏感信息时，使用此技能。
  适用于代码完成后的安全检查、提交前检查、排查个人信息泄露风险。
---

## 扫描规则

使用 `Select-String`（PowerShell 内置）或 `rg`（ripgrep）搜索以下模式。  
Windows 下推荐 `Select-String`，Linux/macOS 推荐 `rg`。

```powershell
# Windows
Select-String -Path "src/**/*.*" -Pattern "..."

# Linux/macOS
rg -n "..." src/
```

### 🚨 高危模式（必须报告）

| 模式 | 示例 |
|------|------|
| Cloudflare API Token | `cfat_`、`cfapi_` 开头 |
| AWS Access Key | `AKIA`、`AKI-` 开头 |
| GitHub Token / 个人访问令牌 | `ghp_`、`gho_`、`ghu_`、`ghs_` 开头 |
| 通用 API Key | `api[_-]?key`、`api[_-]?secret`、`apikey`、`apisecret` 赋值 |
| 密码硬编码 | `password\s*[:=]\s*["'][^"']+["']` |
| JWT Secret | `jwt[_-]?secret` 赋值 |
| 私钥 | `-----BEGIN.*PRIVATE KEY-----` |
| 数据库连接串 | `mongodb\+(srv)?:\/\/[^@]+@`、`mysql:\/\/[^@]+@`、`postgres:\/\/[^@]+@`、`redis:\/\/:[^@]+@` |
| 连接字符串 | `connection[_-]?string` 赋值 |
| 认证令牌 | `token\s*[:=]\s*["'][a-zA-Z0-9_-]{20,}["']` |
| 授权头硬编码 | `Authorization:\s*(Bearer|Basic)\s+` |

### ⚠️ 中危模式（需确认）

| 模式 | 说明 |
|------|------|
| `.env` 文件未在 `.gitignore` 中 | 环境变量文件可能被提交 |
| `*.key`、`*.pem`、`*.p12` 未在 `.gitignore` 中 | 密钥文件可能被提交 |
| 注释掉的凭据 | 代码注释中出现的疑似凭据 |
| 硬编码 URL 含密码 | 如 `http://user:pass@host` |
| 环境变量回退到默认值 | `process.env.XXX \|\| 'default_value'` 中 default 是真实值 |

### 🔍 检查项

1. **扫描代码文件** — 对工作目录中所有源文件运行正则匹配
2. **检查 `.gitignore`** — 确认 `.env`、`*.key`、`*.pem`、`credentials*` 等模式被忽略
3. **检查 Git 历史** — 如果有 `.git` 目录，检查最近提交中是否有敏感文件
4. **检查部署文件** — 如果项目有构建输出目录，检查其中是否包含凭据

## 输出格式

以 Markdown 表格报告结果：

```markdown
## 安全检查报告

### ❌ 发现的问题
| 文件 | 行号 | 类型 | 内容 |
|------|------|------|------|
| `src/config.js` | 15 | API Key | 疑似 `sk-xxx...` |

### ✅ 已通过
- `.gitignore` 包含 `.env`
- 无私钥文件
- ...
```

如果未发现问题，仅输出一行：
```
✅ 安全检查通过，未发现敏感信息泄露。
```

## 使用方式

在任务即将完成时主动询问用户是否需要运行检查，或在用户明确要求时执行。
