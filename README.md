# Fibo.AI — 官方网站（单文件静态站点）

本网站是一个**自包含的单文件静态页面**：`index.html`。
创始人照片已内嵌（base64）。\n背景音乐为单独文件 `anthem.mp3`，**必须与 index.html 放在同一目录**。

## 如何发布

把 `index.html` 上传到任意静态托管服务即可，例如：

- **GitHub Pages**：新建仓库 → 上传 `index.html`（命名保持 index.html）→ Settings ▸ Pages ▸ 选择分支 → 完成。
- **Netlify / Vercel**：把本文件夹拖拽上传（或连接 Git 仓库），构建命令留空，发布目录选当前目录。
- **任意 Web 服务器 / 对象存储（OSS、S3、COS）**：直接放到根目录作为 index.html。

无需任何构建步骤。

## 运行依赖（需联网）

页面首次加载会从 CDN 拉取以下资源，请确保发布环境可访问公网：

- React 18 / ReactDOM 18 / Framer Motion 11 —— unpkg.com（UMD）
- Tailwind CSS —— cdn.tailwindcss.com
- 字体 Inter / Roboto Mono —— Google Fonts
- 背景 3D 模型视频 —— CloudFront（地址见 index.html 中的 VIDEO_URL）

> 若目标地区访问 Google Fonts / unpkg 不稳定，可把这些链接替换为国内镜像（如 jsdelivr、cdnjs、字节/七牛镜像）。

## 自定义

在 `index.html` 内可直接搜索修改：

- `VIDEO_URL` —— 背景视频地址
- `--paper / --ink / --accent …`（<style> 中）—— 浅/深色主题的 8 个配色变量
- `ANGLES` —— 各 section 对应的头部角度
- `FOUNDERS` —— 创始人信息、头像（base64）、个人网站链接

## 提示

- 这是为现场路演设计的全屏剧场式页面：鼠标滚轮 / 方向键 / 空格 / 翻页笔翻页，右上角可切换深/浅色。
- Tailwind 用的是 Play CDN（适合快速发布）；如需更强的生产级构建（去除运行时编译、体积更小），可后续接入正式的打包流程，我可以协助。
