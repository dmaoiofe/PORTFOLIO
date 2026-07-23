# 🚀 个人 Portfolio 网站 — 部署指南

## 📦 项目结构

```
portfolio/
└── index.html          ← 核心文件（单文件，包含所有 HTML / CSS / JS）
```

单文件架构，无需 `npm install`、无需构建工具、无需打包。

---

## 🌐 方案一：Vercel 一键部署（推荐 ⭐）

### 步骤

1. **注册 Vercel**  
   访问 [vercel.com](https://vercel.com)，用 GitHub 注册。

2. **上传项目（GitHub 方式）**
   ```bash
   git init
   git add index.html README.md README-AI-DEV.md
   git commit -m "Initial commit: portfolio"
   git branch -M main
   git remote add origin https://github.com/dmaoiofe/portfolio.git
   git push -u origin main
   ```
   然后在 Vercel → New Project → Import → 选择仓库 → Deploy。

   **或直接拖拽（更快）**：Vercel 控制台 → Deployments → 拖拽文件夹即可。

3. 部署成功后会生成 `https://xxx.vercel.app` 线上地址。

---

## 🌐 方案二：Netlify

1. 注册 [netlify.com](https://netlify.com)
2. Sites → 拖拽整个文件夹到部署区域
3. 部署完成即获得线上链接

---

## 🌐 方案三：GitHub Pages

1. 创建仓库 `dmaoiofe.github.io`
2. 推送 `index.html` 等文件到 `main` 分支
3. Settings → Pages → Source 选 `main` → Save
4. 访问 `https://dmaoiofe.github.io`

---

## 🖥️ 本地运行

双击 `index.html` 即可，或用：

```bash
python -m http.server 8080
# 访问 http://localhost:8080
```

---

## 🔄 更新网站

| 平台 | 方式 |
|------|------|
| Vercel | `git push` 自动部署 |
| Netlify | 拖拽覆盖 |
| GitHub Pages | `git push` 自动部署 |

---

> 三个平台均提供免费 HTTPS + CDN。
