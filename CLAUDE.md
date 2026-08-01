# personal-site — 陈阳个人主页

## 项目简介

纯静态单页个人主页，展示产品设计师生涯、项目作品、博客和联系方式。暖色系设计语言，零依赖，双击即可预览。

## 技术栈

- **架构**: 纯静态 HTML（CSS + JS 内嵌，无外部依赖）
- **部署**: 任意静态托管（GitHub Pages、Vercel、Netlify 等）
- **设计**: 天空蓝 + 暖阳橙暖色系，毛玻璃导航，CSS 自定义属性

## 项目结构

```
personal-site/
└── index.html    # 单文件包含全部 HTML/CSS/JS
```

## 预览方式

直接双击 `index.html` 在浏览器中打开，或使用任意静态服务器：

```bash
npx serve .
```

## 待改进项

- [ ] 替换示例邮箱 `chenyang@example.com` 为真实联系方式
- [ ] 项目卡片和博客文章链接补全（当前为 `#` 占位）
- [ ] 头像 emoji 替换为真实照片
- [ ] 添加 Google Analytics / 百度统计（若公开部署）
- [ ] 拆分 CSS/JS 为独立文件，便于维护和缓存
