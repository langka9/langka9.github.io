# 个人主页（柯熔基）

中文学术个人主页（含英文专业术语），单文件静态站点，可直接部署到 GitHub Pages。

## 文件结构

```
homepage/
├── index.html      # 单文件站点（内联 CSS/JS，Google Fonts CDN）
├── assets/
│   └── photo.jpg   # 证件照
└── README.md       # 本文件
```

## 部署到 GitHub Pages（github.io）

1. 将本目录内容推送到 `<username>.github.io` 仓库根目录（或仓库的 `/docs` 目录 / `gh-pages` 分支）。
2. 仓库 Settings → Pages → 选择对应分支与目录，保存后访问 `https://<username>.github.io/`。

## 部署前必改

- [ ] **邮箱**：当前为 `kerongji999@foxmail.com`，如需更换请全局搜索替换。
- [ ] 未放置手机号（隐私考虑）；如需展示请在 hero-meta 区添加。
- [x] ~~GitHub 链接占位~~ — 按 2026-07-23 决定：主页不再展示代码仓库链接，亦不放置「索取项目提议」类按钮；MolScout 卡片仅作展示（描述 + 工作流 + 论文图表）。

## 本地预览

```bash
cd documents/homepage
python -m http.server 8899
# 打开 http://127.0.0.1:8899/index.html
```

## 设计体系

- 方向：学术信息架构 × 现代工具风（浅色纸面 + 墨色 + 科学蓝 `#2E74B5`，与简历主题色一致）
- 字体：Noto Serif SC（标题）/ Noto Sans SC（正文）/ JetBrains Mono（标签、年份）
- 交互：论文分类筛选、滚动 reveal、指标 count-up、导航 active 高亮
