# secret-scanner

An OpenCode skill that scans your codebase for leaked secrets, API keys, tokens, passwords, and other sensitive information.

## Installation

Add to your `opencode.json` or `opencode.jsonc`:

```json
{
  "skills": ["secret-scanner@git+https://github.com/1singleone/secret-scanner.git"]
}
```

Then restart OpenCode.

## Usage

The skill automatically triggers when work completes. You can also manually ask:

- "检查有没有泄露"
- "帮我扫描一下代码里的敏感信息"
- "run a security scan"

## What it detects

| Pattern | Examples |
|---------|----------|
| Cloudflare API Tokens | `cfat_`, `cfapi_` |
| AWS Access Keys | `AKIA...` |
| GitHub Tokens | `ghp_`, `gho_`, `ghu_`, `ghs_` |
| Private Keys | `-----BEGIN PRIVATE KEY-----` |
| Hardcoded passwords | `password = "..."` |
| Database connection strings | MongoDB, MySQL, PostgreSQL, Redis |
| API Keys / Secrets | `api_key`, `api_secret`, `jwt_secret` |
| .env not in `.gitignore` | Files that shouldn't be committed |
| Certificate/key files | `.key`, `.pem`, `.p12` |

## License

MIT
