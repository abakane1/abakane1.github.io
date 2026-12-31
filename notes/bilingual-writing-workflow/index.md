# Notes on a Zero-Friction Static Site Setup (Astro + Pagefind + GitHub Pages)

Zuliang Zhao · 2026-11-29 · en

[Canonical article](https://doubixie.com/notes/bilingual-writing-workflow/) · [中文版](https://doubixie.com/zh/notes/bilingual-writing-workflow/)

Architecture choices behind this rebuild: conditional KaTeX, language-scoped Pagefind search, and private-source to public-artifact publishing.

---

When reviving a personal blog, the biggest risk is not choosing the wrong framework—it is creating maintenance overhead that makes you stop publishing.

## Key Engineering Decisions

- **Zero external runtime CDNs**: Fonts use a crisp system editorial stack and KaTeX stylesheets are vendored locally, avoiding the broken third-party CDN problem that hit the 2019 Hexo build.
- **Opt-in math rendering**: Only posts with `math: true` activate inline/display LaTeX parsing (for example, $E = mc^2$ or $\sum_{i=1}^{n} x_i$), so shell snippets containing `$HOME` or `$1` in legacy posts are never mangled.
- **Scoped search**: Pagefind indexes the main English catalog (`Essays` and `Notes`) separately from the 2013–2019 `Archive`, preventing 70+ historical Chinese posts from drowning out new English essays.
- **Private source, public output**: Drafts and editorial workflows stay in a private source repository; only audited static build artifacts are published to the public Pages branch.

```bash
# Create a new draft essay
pnpm run new essay "your-post-slug"

# Build static site + Pagefind index and run privacy/route checks
pnpm run build && pnpm run verify
```

---

## Related reading

- [Why You Still Need to Organize Your Knowledge Base in the AI Era](https://doubixie.com/notes/why-organize-your-knowledge-base-in-the-ai-era/) · [Markdown](https://doubixie.com/notes/why-organize-your-knowledge-base-in-the-ai-era/index.md)
- [Choosing AI Models to Suit the Task](https://doubixie.com/notes/choosing-ai-models-to-suit-the-task/) · [Markdown](https://doubixie.com/notes/choosing-ai-models-to-suit-the-task/index.md)
- [Four Ways to Choose an AI Agent](https://doubixie.com/essays/four-ways-to-choose-an-agent/) · [Markdown](https://doubixie.com/essays/four-ways-to-choose-an-agent/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fnotes%2Fbilingual-writing-workflow%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
