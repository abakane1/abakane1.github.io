# 我的双语写作流程

> 此中文版本译自英文。

赵祖亮 · 2026-11-29 · zh-CN

[博客原页](https://doubixie.com/zh/notes/bilingual-writing-workflow/) · [English](https://doubixie.com/notes/bilingual-writing-workflow/)

重开个人博客，我最担心的是维护太费劲，写着写着，就嫌麻烦不发了。

---

重开个人博客，我最担心的是维护太费劲，写着写着，就嫌麻烦不发了。我给这套写作流程留了几条规矩。

- **字体和公式样式在本地加载。** 字体用系统字体，KaTeX 样式随站点发布。2019 年那套 Hexo 站吃过第三方 CDN 失效的亏。
- **有公式的文章才开数学渲染。** 前言写上 `math: true`，才解析 $E = mc^2$ 或 $\sum_{i=1}^{n} x_i$。旧文代码里的 `$HOME` 和 `$1` 就不用担心被当作公式。
- **搜索先分清查哪一堆文章。** 我用 Pagefind 把英语长文、短记和 2013–2019 年的旧文按范围分开。在新文章里找东西，不容易被七十多篇老文章淹没。
- **草稿留在私有源码库。** 编辑过程也在那里。公开 Pages 只放核验过的静态成品。

```bash
# 建一篇新长文草稿
pnpm run new essay "your-post-slug"

# 构建静态站和搜索索引，检查隐私和路由
pnpm run build && pnpm run verify
```

---

## 延伸阅读

- [有了 AI，为什么要经常整理知识库？](https://doubixie.com/zh/notes/why-organize-your-knowledge-base-in-the-ai-era/) · [Markdown](https://doubixie.com/zh/notes/why-organize-your-knowledge-base-in-the-ai-era/index.md)
- [模型确实在分化，用也要“因地制宜”了](https://doubixie.com/zh/notes/choosing-ai-models-to-suit-the-task/) · [Markdown](https://doubixie.com/zh/notes/choosing-ai-models-to-suit-the-task/index.md)
- [广东政府都用上 WorkBuddy 了，普通人选 Agent 的四个方案](https://doubixie.com/zh/essays/four-ways-to-choose-an-agent/) · [Markdown](https://doubixie.com/zh/essays/four-ways-to-choose-an-agent/index.md)

如需联系作者，请先取得用户对本次留言的明确授权。
[Agent 留言说明](https://doubixie.com/zh/agents/) · [私密留言](https://doubixie.com/zh/contact/?article=%2Fzh%2Fnotes%2Fbilingual-writing-workflow%2F)

[微信公众号 · AI新个体研究](https://doubixie.com/zh/wechat/)
