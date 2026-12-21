# Airporal.github.io

博客地址：[airporal.github.io](https://airporal.github.io/)

## 快速管理

这个仓库是公开的。提交到 `main` 后，GitHub Pages 会自动构建并发布；请不要上传不想公开的内容。

### 新增文章

在仓库首页选择 **Add file → Create new file**。文件名填 `_posts/2026-12-21-my-post.md`：日期改为发表日期，`my-post` 改为英文短名，日期不要晚于当前日期。

将下面的模板复制到编辑器，修改标题和正文，保留两行 `---`：

```markdown
---
layout: post
title: "文章标题"
---

在这里写文章正文。
```

点击 **Commit changes**，选择直接提交到 `main` 并确认。文章会自动出现在首页和“文章”页，无需手动修改列表。

### 修改文件

在仓库中打开文件，点击右上角铅笔图标编辑；可用 **Preview** 预览，再点击 **Commit changes** 提交。文件页的 **History** 可查看之前的版本。

首页内容在 [index.md](index.md)；项目页在 [projects.md](projects.md)；关于页在 [about.md](about.md)；文章列表在 [articles.md](articles.md)。样式在 [assets/main.scss](assets/main.scss)。

### 上传图片或其他文件

打开 `assets/uploads` 文件夹，选择 **Add file → Upload files**，拖入文件或选择本地文件，然后提交到 `main`。文件名尽量使用英文、数字和连字符。

上传后，在 Markdown 中用 `![图片说明](/assets/uploads/example.png)` 插入图片，或用 `[下载文件](/assets/uploads/example.pdf)` 链接文件；将路径改成实际文件名，注意大小写。

### 检查发布

提交后打开仓库的 **Actions**，等待最新的 Pages 构建和部署成功，再刷新博客。若内容未更新，先查看该次运行的日志；发布可能需要一点时间。
