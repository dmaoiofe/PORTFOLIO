# AI 开发说明文档

> 项目：个人技术与项目展示网站 (Portfolio)
> 日期：2026-07-23
> 使用工具：SOLO (Trae AI)

---

## 一、使用的 AI 工具

| 工具 | 用途 |
|------|------|
| **SOLO (Trae AI)** | 全部代码生成、设计决策、技术选型 |

---

## 二、AI 协助的工作

### 2.1 架构设计（100% AI 辅助）
- 页面模块：Hero → Skills → Projects（Tab 切换）→ Contact → Footer
- 极简架构：单 HTML 文件 + Tailwind CSS CDN，零构建依赖

### 2.2 内容整合（100% AI 辅助）
- 4 大项目结构化呈现，含功能概述、亮点数据、技术栈标签、终端风格演示面板
- 模拟 Dashboard 内容（风险等级、合规评分、报价计算器、SVG 雷达图、战术对话）

### 2.3 视觉效果（100% AI 辅助）
- Canvas 粒子背景 + 鼠标交互连线
- 毛玻璃卡片 + 渐变发光边框
- 滚动触发动画：卡片淡入、技能条动画、数字递增
- Tab 切换动画、导航栏滚动效果、自定义滚动条

### 2.4 响应式适配（100% AI 辅助）
- Desktop-first 设计，Tailwind 断点适配移动端
- 移动端汉堡菜单 + 下拉玻璃面板

---

## 三、手动修改

| 内容 | 说明 |
|------|------|
| 邮箱 | 已替换为 `2646356294@qq.com` |
| GitHub | 已替换为 `https://github.com/dmaoiofe` |
| 项目截图 | 当前为模拟数据，建议后续替换为真实截图 |
| 博客链接 | 掘金/CSDN/知乎需替换为真实地址 |

---

## 四、遇到的问题及解决

| 问题 | 解决方案 |
|------|----------|
| CDN 依赖加载不稳定 | 使用 Tailwind CSS CDN + Google Fonts 双冗余 |
| 移动端毛玻璃性能 | 移动端禁用 blob 背景，减少 GPU 负担 |
| 项目 Tab 切换体验 | CSS display:none + animation:fadeInUp 平滑过渡 |
| 技能条按时触发 | IntersectionObserver，threshold: 0.15 |
| 粒子系统性能 | 限制 80 个粒子，连接距离 100px，透明度递减 |
| SVG 雷达图兼容性 | 内联 SVG 而非外部图片 |

---

## 五、技术栈

```
前端：   纯 HTML5 + Tailwind CSS (CDN) + Vanilla JavaScript
动画：   CSS Keyframes + Intersection Observer + Canvas API
字体：   Inter + JetBrains Mono (Google Fonts)
部署：   单文件，零构建工具
兼容：   Chrome / Edge / Safari / Firefox 最新版
```
