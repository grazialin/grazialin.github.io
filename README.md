# 志怪者说

浩气阁主的作品网站。[阅读首页](https://grazialin.github.io/)

## 取名的由来

我给自己取名「浩气阁主」，取的是孟子那句「我善养吾浩然之气」。[《孟子·公孙丑上》](https://zh.wikisource.org/zh-hans/%E5%AD%9F%E5%AD%90/%E5%85%AC%E5%AD%AB%E4%B8%91%E4%B8%8A)

## 站点维护

站点由 GitHub Pages 从 `main` 分支根目录发布。页面使用 HTML 和 CSS，无需安装依赖或执行构建。

- `index.html` 是作品目录。
- [《从千年虫到比特币：AI 时代的密码学危机》英文版](https://grazialin.github.io/en/articles/from-y2k-to-bitcoin/)收录于 `en/articles/from-y2k-to-bitcoin/`。
- `articles/tree-and-a-gram-of-gold/index.html` 是《宇宙里的一棵树和一克黄金》的中文版。
- `en/articles/tree-and-a-gram-of-gold/index.html` 是同一篇文章的英文版。
- `images/` 收录公开插画。

维护文章译本时，为各语言版本设置独立的 canonical，并同步更新两页的 `hreflang` 和语言导航。页面导航和资源使用相对路径，便于本地预览。

在仓库根目录运行 `python3 -m http.server 8000` 后，可通过 `http://localhost:8000/` 预览。
