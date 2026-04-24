# 📖 Wiki 同步指南 | Wiki Sync Guide

## 🎯 目的 | Purpose

本指南教您如何更新和同步灵犀/MindSync 的 Wiki 文档，确保 GitHub 和 GitCode 上的 Wiki 内容保持一致。

---

## 🔄 同步步骤 | Sync Steps

### 第一步：准备工作
1. 确保您已安装 Git
2. 确保您对 GitHub 仓库有写入权限

### 第二步：克隆 Wiki 仓库
打开命令提示符（CMD）或 PowerShell，运行：
```bash
git clone https://github.com/liulanci/-MindSync.wiki.git
cd -MindSync.wiki
```

### 第三步：更新文档
将您的 Markdown 文档复制到这个目录中：
```bash
# Windows
Copy-Item "您的文档路径\*.md" .

# macOS/Linux
cp /path/to/your/docs/*.md .
```

### 第四步：提交并推送
```bash
git add .
git commit -m "更新 Wiki 文档"
git push origin master
```

### 第五步：等待同步
GitCode 会在 **5-10分钟内自动同步** GitHub Wiki 的内容。

---

## 🌐 访问链接

| 平台 | 链接 |
|------|------|
| GitHub Wiki | `https://github.com/liulanci/-MindSync/wiki` |
| GitCode Wiki | `https://gitcode.com/lanci888/MindSync/wiki` |

---

## 📁 文档结构

```
Wiki 文档体系
├── Home.md              # 🏠 首页导航
├── Technical-Paper.md   # 🏛️ 技术白皮书
├── Verification-Report.md # ✅ 验证报告
├── Getting-Started.md   # 🚀 快速入门
├── Installation-Guide.md # 📦 安装指南
├── User-Manual.md       # 📖 用户手册
├── API-Documentation.md # 🔌 API文档
├── Architecture-Design.md # 🏗️ 架构设计
├── Technical-Specifications.md # 📐 技术规范
├── Brand-Slogans.md     # 🎯 品牌口号
└── Wiki-Sync-Guide.md   # 🔄 同步指南
```

---

## 🚨 常见问题

| 问题 | 解决方法 |
|------|----------|
| **推送失败** | 检查网络连接和 GitHub 权限 |
| **GitCode 没更新** | 等待 5-10 分钟刷新页面 |
| **文件冲突** | 先运行 `git pull` 获取最新内容 |
| **权限不足** | 确保您是仓库的管理员或有写入权限 |

---

## 💡 提示

1. **文档格式**：所有文档使用 Markdown 格式（.md 文件）
2. **命名规范**：文件名使用英文，用连字符分隔（如 `Getting-Started.md`）
3. **双语支持**：文档支持中英双语对照
4. **同步频率**：建议定期同步，保持内容最新

---

## 📞 联系我们

如有任何问题，请联系仓库维护者。