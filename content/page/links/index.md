---
title: 友链
links:
  - title: GitHub
    description: GitHub 是全球最大的软件开发平台
    website: https://github.com
    image: https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png
  - title: Hugo
    description: 世界上最快的静态网站生成框架
    website: https://gohugo.io
    image: https://gohugo.io/favicon-32x32.png
slug: "links"
menu:
    main:
        weight: 5
        params:
            icon: link
comments: false
---

要使用这个功能，在 frontmatter 中添加 `links` 部分即可：

```yaml
links:
  - title: GitHub
    description: 描述文字
    website: https://github.com
    image: https://.../image.png
```

`image` 字段支持本地和外部图片。
