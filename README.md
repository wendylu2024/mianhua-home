# 棉花个人主页 V1

这是“棉花”的个人品牌主页 V1。页面使用纯 HTML + CSS + 少量 JavaScript 开发，通过 Vite 本地预览，不使用 React、Vue、Next.js 等前端框架。

## 本地开发

先安装依赖：

```powershell
npm install
```

启动本地预览：

```powershell
npm run dev
```

浏览器打开终端提示的地址，例如：

```text
http://localhost:5173/
```

构建检查：

```powershell
npm run build
```

本地预览构建结果：

```powershell
npm run preview
```

## Vercel 部署

在 Vercel 导入项目后，使用以下设置：

```text
Install Command: npm install
Build Command: npm run build
Output Directory: dist
```

部署前建议本地先运行：

```powershell
npm run build
```

如果构建成功，Vercel 通常可以直接发布。

## 如何替换个人信息和链接

主要内容集中在 `index.html`：

- 顶部导航：修改 `<nav class="nav">` 中的链接文字和锚点。
- 首页文案：修改 `#hero` 区域里的标题、副标题和介绍。
- 个人简介：修改 `#about` 区域。
- 工作经历：修改 `#experience` 下的卡片内容。
- 技能专长：修改 `#skills` 下的标签。
- 项目作品集：修改 `#projects` 下的项目卡片。
- 联系方式：修改 `#contact` 下的链接。
- 邮箱：修改 `mailto:mianhua@example.com` 和页面显示的邮箱文字。
- 社交媒体链接：把小红书、GitHub、微信视频号卡片中的 `href="#"` 替换成真实链接。

视觉样式集中在 `src/App.css`。

## 如何替换图片素材

图片统一放在：

```text
assets/images/
```

当前页面预留了这些图片路径：

- 背景图：`assets/images/background.png`
- 头像：`assets/images/avatar.png`
- 1000T 项目封面：`assets/images/project-1000t-cover.png`
- AI 内容项目封面：`assets/images/project-ai-cover.png`
- 视频项目封面：`assets/images/project-video-poster.png`
- 知识库项目封面：`assets/images/project-knowledge-cover.png`

替换方式：

1. 把图片放入 `assets/images/`。
2. 保持文件名一致，页面会自动显示。
3. 如果想改文件名，在 `index.html` 中修改对应的 `<img src="...">` 或 `<video poster="...">`。
4. 推荐项目封面比例为 `16:10`，头像可以使用正方形或竖图。

如果图片还没放进去，页面会显示占位视觉，不会影响预览。

## 如何替换视频素材

视频统一放在：

```text
assets/videos/
```

当前页面默认使用图片封面占位，不引用不存在的视频文件，避免线上部署后出现 404。

后续如果要加入项目演示视频，可以使用这个路径：

```text
assets/videos/project-demo.mp4
```

替换方式：

1. 把项目演示视频或作品视频放入 `assets/videos/`。
2. 在 `index.html` 中找到“短视频与视觉项目”的 `.project-media`。
3. 将当前的封面图片：

```html
<img src="/assets/images/project-video-poster.png" alt="短视频与视觉项目封面" />
```

替换为：

```html
<video controls muted playsinline preload="metadata" poster="/assets/images/project-video-poster.png">
  <source src="/assets/videos/project-demo.mp4" type="video/mp4" />
</video>
```

4. 如果想改视频文件名，同步修改 `<source src="...">`。
5. 推荐使用 `.mp4`，体积尽量压缩，避免本地和线上加载过慢。

## 当前 V1 包含

- 固定顶部导航
- Hero 首屏
- 原创像素霓虹背景图
- 原创像素创作者主视觉
- 个人简介
- 工作经历
- 技能专长
- 项目作品集
- 图片封面卡片
- 可扩展的视频演示卡片
- 联系方式
- 响应式布局
- 电玩风 / 像素霓虹 / 复古街机 / 游戏 HUD UI 视觉

## 后续可优化

- 替换真实头像和作品截图
- 替换真实演示视频
- 增加真实社交链接
- 加入更完整的项目详情
