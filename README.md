# FeelVoice Blog

博客由 Jekyll 构建，GitHub Pages 从 `main` 分支根目录自动发布。

## 发布文章

1. 复制 `_drafts/post-example.md` 到 `_posts/YYYY-MM-DD-slug.md`，例如 `_posts/2026-11-28-first-note.md`。日期按北京时间，建议使用英文短语作为 slug。
2. 修改标题、摘要和正文。摘要可省略，首页会自动截取正文开头。
3. 提交并推送到 `main`。首页、文章页和 Atom 订阅（`/feed.xml`）会一起更新。

文章图片可以放在 `assets/images/`，并在 Markdown 里用绝对站点路径引用，例如 `![照片说明](/assets/images/photo.jpg)`。

`_drafts/` 的文章只会在启用草稿的预览中显示。GitHub 仓库是公开的，未公开的草稿请保存在本地。

## 本地预览

使用受支持的 Ruby 和 Bundler。在仓库根目录运行：

```sh
bundle install
bundle exec jekyll serve --drafts
```

浏览器打开 `http://localhost:4000/`。
