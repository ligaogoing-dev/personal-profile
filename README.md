# 个人博客网站

一个现代化、有质感的个人博客网站，展示你的头像、简介、生活照片和社交媒体账号。

## 功能特点

- 🎨 现代化设计风格，具有质感和美感
- 📱 完全响应式设计，支持各种设备
- 🖼️ 精美的照片展示画廊
- 🔗 社交媒体链接集成
- ✨ 流畅的动画和交互效果
- 🌙 深色主题设计

## 文件结构

```
personal-profile/
├── index.html      # 主 HTML 文件
├── styles.css      # 样式文件
├── script.js       # JavaScript 交互逻辑
└── README.md       # 说明文档
```

## 使用方法

### 1. 修改个人信息

#### 修改头像
在 `index.html` 中找到以下代码，替换头像图片 URL：
```html
<img src="https://via.placeholder.com/200" alt="头像" class="avatar" id="avatar">
```

#### 修改名字和标题
在 `index.html` 中找到：
```html
<h1 class="hero-title">你好，我是 <span class="gradient-text">你的名字</span></h1>
<p class="hero-subtitle">欢迎来到我的个人空间</p>
```

#### 修改个人简介
在 `index.html` 中找到 `intro-text` 元素，修改其中的文本内容。

### 2. 添加生活照片

在 `script.js` 文件中找到 `photos` 数组，修改或添加你的照片：

```javascript
const photos = [
    {
        url: '你的照片URL',
        alt: '照片描述'
    },
    // 添加更多照片...
];
```

### 3. 配置社交媒体链接

在 `script.js` 文件中找到 `socialLinks` 数组，修改你的社交媒体链接：

```javascript
const socialLinks = [
    {
        name: 'GitHub',
        url: 'https://github.com/你的用户名',
        icon: `...`,
        class: 'github'
    },
    // 修改或删除不需要的社交媒体...
];
```

### 4. 本地预览

直接在浏览器中打开 `index.html` 文件即可预览网站。

### 5. 部署到 GitHub Pages

1. 将代码推送到 GitHub 仓库
2. 在仓库设置中启用 GitHub Pages
3. 选择主分支作为源
4. 访问 `https://你的用户名.github.io/仓库名` 查看网站

## 自定义样式

### 修改颜色主题

在 `styles.css` 文件的 `:root` 部分修改 CSS 变量：

```css
:root {
    --primary-color: #6366f1;      /* 主色调 */
    --secondary-color: #8b5cf6;    /* 次要色调 */
    --accent-color: #ec4899;       /* 强调色 */
    --bg-dark: #0f172a;            /* 深色背景 */
    --bg-light: #1e293b;           /* 浅色背景 */
    /* ... */
}
```

### 修改渐变效果

在 `styles.css` 中修改渐变变量：

```css
--gradient-1: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

## 浏览器支持

- Chrome (最新版本)
- Firefox (最新版本)
- Safari (最新版本)
- Edge (最新版本)

## 技术栈

- HTML5
- CSS3 (使用 CSS Grid、Flexbox、渐变、动画)
- JavaScript (原生 ES6+)
- Google Fonts (Inter 字体)

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request！

