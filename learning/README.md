# 学习内容维护

## 文件位置
- 根目录 `learning.md`：学习首页的分类卡片与目标链接。
- `learning/*.md`：每个主题的目录、简介和章节内容。
- `assets/learning.css`：卡片、悬停及键盘焦点、目录和章节的样式。
- 图片等资源建议按主题放在 `assets/learning/主题名/`，在页面中引用对应路径。

## 新增一个主题
1. 选一个不重复的英文短名，例如 `sensing`。在 `learning/` 新建 `sensing.md`，可复制 `design.md` 的结构作为起点。
2. 将文件开头的 `permalink` 改为 `/learning/sensing/`，并修改标题和简介。保留 `layout: default`，两行 `---` 必须从行首开始。
3. 在 `topic-nav` 中填写目录项和简介；目录链接的 `#名称` 必须与下方章节的 `id` 完全一致且在本页唯一。也可新建章节页面并将目录链接指向其 permalink。
4. 编辑根目录 `learning.md`：在 `learning-grid` 的 `</div>` 前复制一张 `learn-card`，将 `href` 改为新主题的 permalink，修改 `strong` 标题和 `span` 简介。首页 HTML 当前在一行，可开启 Soft wrap。
5. 提交后在 Actions 查看 Pages 构建结果，再访问学习页检查卡片悬停、键盘焦点、主题链接和目录跳转；也检查手机排版。

## 修改已有内容
直接编辑对应主题文件中的简介、目录和章节；增加章节时同步更新目录。更改链接或 id 后，检查外部引用是否仍然有效。样式统一在 `assets/learning.css` 调整。


## 目录与章节视图

主题文件的正文应放在 topic-page 内的直接子 section 中，section 的唯一 id 需与目录链接的 #锚点一致。默认显示目录；点击后仅显示目标章节。保留 catalog-return 返回目录链接（href 为 #），不要把正文放在 section 之外。

部署后检查无锚点的目录、章节链接、返回目录及浏览器前进和后退。
