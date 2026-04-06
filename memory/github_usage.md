# GitHub 使用说明

> 本文件记录 GitHub 使用相关的信息和方法。

---

## GitHub 账号

| 项目 | 信息 |
|------|------|
| 用户名 | LennaWang |
| 邮箱 | wannywangyan@gmail.com |
| 仓库地址 | https://github.com/LennaWang |

---

## Personal Access Token

- **Token**: `ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`
- **权限**: `repo` (完全控制私有和公开仓库)
- **获取位置**: https://github.com/settings/tokens

**注意**: Token 应保密，不要泄露给他人。

---

## API 操作

### 创建仓库（PowerShell）

```powershell
Invoke-RestMethod -Uri "https://api.github.com/user/repos" -Method Post -Body (@{name="仓库名";description="描述";private=$false} | ConvertTo-Json) -ContentType "application/json" -Headers @{Authorization="token TOKEN"}
```

### 推送现有仓库

```powershell
cd "仓库本地路径"
git remote add origin https://用户名:TOKEN@github.com/用户名/仓库名.git
git push -u origin master
```

---

## 常用 Git 命令

### 初始化新仓库

```bash
cd "项目路径"
git init
git add .
git commit -m "Initial commit: ..."
git remote add origin https://github.com/用户名/仓库名.git
git push -u origin master
```

### 推送更新

```bash
cd "仓库本地路径"
git add .
git commit -m "更新说明"
git push
```

### 查看状态

```bash
git status
git log --oneline
git remote -v
```

---

## 已创建的仓库

| 仓库名 | 地址 | 说明 |
|--------|------|------|
| harness-framework | https://github.com/LennaWang/harness-framework | OpenClaw Harness 框架 |

---

## 注意事项

1. **Token 安全**: 不要将 Token 提交到代码仓库
2. **分支保护**: master 分支建议设置保护规则
3. **HTTPS vs SSH**: 使用 HTTPS 更简单，SSH 需要配置密钥

---

*记录时间: 2026-04-06 13:41 GMT+8*
*记录人: Lenna*
