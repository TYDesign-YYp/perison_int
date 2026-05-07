# 个人门户网站

深色科技风个人主页，包含个人简介、教育经历、项目作品、博客和联系方式。

## 部署到 GitHub Pages

### 方式一：使用 GitHub 网页端

1. 在 GitHub 上创建一个新仓库（例如 `username/username.github.io`）
2. 将 `index.html` 上传到仓库中
3. 进入仓库 Settings → Pages
4. 在 "Source" 选择 "Deploy from a branch"
5. 选择 `main` 分支，文件夹选 `/ (root)`
6. 点击 Save，等待几分钟即可通过 `https://username.github.io` 访问

### 方式二：使用 Git 命令行

```bash
# 1. 在本地初始化仓库
git init
git add index.html
git commit -m "feat: init personal portal"

# 2. 在 GitHub 创建仓库后关联远程
git remote add origin https://github.com/你的用户名/你的仓库名.git

# 3. 推送到 GitHub
git push -u origin main

# 4. 进入 GitHub 仓库 Settings → Pages，选择 main 分支部署
```

## 自定义修改指南

| 修改内容 | 文件位置 |
|---------|---------|
| 修改名字 | 搜索 `Your Name` |
| 修改个人介绍 | `#about` 部分文字 |
| 修改教育经历 | `#education` 时间线卡片 |
| 修改项目 | `#projects` 的卡片内容 |
| 修改博客文章 | `#blog` 的卡片内容 |
| 修改社交媒体链接 | `#contact` 的 `.contact-socials` 中的 href |
| 修改邮箱 | 搜索 `yourname@example.com` |
| 修改统计数据 | `hero-stats` 中的数字 |
| 修改打字机文字 | JS 中 `phrases` 数组 |

## 特性

- 动态粒子背景
- 打字机效果标题
- 滚动渐入动画
- 响应式设计（适配手机/平板/电脑）
- 联系表单交互效果
- 导航栏滚动变色
- 移动端汉堡菜单
