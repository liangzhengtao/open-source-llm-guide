# Security Policy

## Reporting Security Vulnerabilities

If you discover a security vulnerability in this project, please report it responsibly.

### How to Report

1. **Do NOT open a public GitHub issue** for security vulnerabilities
2. Email security concerns to: [INSERT EMAIL]
3. Include the following information:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)

### What to Expect

- Acknowledgment within 48 hours
- Assessment within 1 week
- Fix timeline depends on severity

## Scope

This is a **documentation-only** repository. It contains:
- Markdown guide files
- GitHub workflow configurations
- Community files (LICENSE, CONTRIBUTING, etc.)

There is no executable application code, so traditional software vulnerabilities (SQL injection, XSS, etc.) do not apply.

### In-Scope Security Concerns

- **Malicious instructions** in guide content (e.g., commands that delete files or expose credentials)
- **Compromised download links** pointing to malware
- **GitHub Actions workflow vulnerabilities** (e.g., injection via PR titles)
- **Exposure of sensitive data** (API keys, tokens) in examples

### Out of Scope

- Security issues in third-party tools referenced in guides (Ollama, vLLM, etc.)
- Security of models downloaded from Hugging Face or other sources
- Issues in user's local environment

## Security Proven Patterns for Users

When following these guides:

1. **Never expose local LLM servers to the public internet** without authentication
2. **Use environment variables** for API keys, not hardcoded values
3. **Verify download checksums** when downloading models or tools
4. **Run inference in isolated environments** (Docker, VM) when testing untrusted models
5. **Review Modelfiles and LoRA adapters** from untrusted sources before running them

## Supported Versions

| Version | Supported |
|---------|-----------|
| Latest (main branch) | Yes |
| Older commits | Best effort |

## 中文版本

### 报告安全漏洞

如果您发现安全漏洞，请负责任地报告：

1. **不要**在公开的 GitHub Issue 中报告
2. 发送邮件至：[INSERT EMAIL]
3. 包含漏洞描述、复现步骤和潜在影响

### 安全建议

使用本指南时请注意：
1. 不要将本地 LLM 服务器暴露到公网
2. 使用环境变量管理 API 密钥
3. 验证下载文件的校验和
4. 在隔离环境中运行不受信任的模型
