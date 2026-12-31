# The Skill That Sends My Articles to the WeChat Draft Box

Zuliang Zhao · 2026-05-31 · en

[Canonical article](https://doubixie.com/essays/the-skill-that-sends-my-wechat-drafts/) · [中文版](https://doubixie.com/zh/essays/the-skill-that-sends-my-wechat-drafts/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484278&idx=1&sn=5943c22a25d336a7a218df686eae167c)
· [Topic guide](https://doubixie.com/topics/working-with-agents/)

Five small fixes turned the mechanical part of publishing into a request I can make in one sentence.

---

A piece on designing agent skills made me take another look at my own library. I discovered I'd accumulated about 200 skills. An agent helped me consolidate them, remove ones I no longer needed, and rewrite their descriptions. The clearest example of a skill worth keeping was the one that sends an article to my WeChat draft box.

## The part of writing I used to put off

An article takes me about two hours to think through, structure, and revise. Then I used to open the WeChat dashboard, paste in the Markdown, repair the layout, make a cover, check its size, write a summary, save the draft, preview it on my phone, and come back to revise the layout again.

That took about fifteen minutes. The time was a small part of the cost. I wanted to step away feeling that I'd finished something, and the mechanical work took that feeling out of it. Some evenings I'd postpone posting until the next day, then open the draft and start rewriting it again.

Now I say, “Send this article to my WeChat draft box. Use this title and that paragraph as the summary.” The agent runs the skill. It generates the cover, uploads the files, and calls the WeChat API. I can usually see a draft in under a minute. I read it in the dashboard, make editorial changes, and send it myself.

## How the skill grew

I first found an open-source tool on GitHub that could call the WeChat API. WeChat required a fixed allowlisted IP address, my Mac's address was dynamic, the tool expected a cover to be supplied, and I found the default layout too dark. Each fix came from actually using it.

1. I manually connected to a server, uploaded the files, and ran the script. There were too many steps to remember.
2. I wrapped the upload and execution in a command that I could run locally. I still had to prepare a cover.
3. I added cover generation from the title and stopped the workflow if that step failed.
4. After seeing two pieces in the dashboard, I changed the theme from dark blue to light blue.
5. I added an explicit summary, two layouts, and a check for the kinds of AI phrasing I had taken out of my own published drafts.

The resulting command looked like this:

```sh
publish-to-wechat.sh article.md "Title" "Summary" main
```

None of the five iterations started as a speculative feature. Each started with a snag I'd hit while posting. A prompt tells the agent something in the moment. A skill can carry the procedure and the things you've learned about its failures into the next job.

## What I'd make into a skill

I wouldn't standardize the work of choosing an angle or deciding which sentence to cut. My back-and-forth with the agent is part of the value, and the right answer changes with the article. Preparing a draft has a predictable sequence. A skill is well suited to generating the cover, uploading the material, calling the API, and returning the result.

I want the trigger to sound like the request I actually make: “send this to the WeChat draft box.” A description that only says “generates a cover and calls an API” describes its internals, which may be hard for an agent to match to my intent. The description helps it find the skill. The body tells it how to carry out the work.

When I had only a script, I still had to remember which command to run. Now the agent recognizes the request and takes the draft as far as the point where I can make a judgment. I keep the final read and the decision to publish. I get to keep my enthusiasm for the next piece too.

[Alibaba Cloud Developers, “Agent Skill Specifications, Construction, and Design Patterns,” May 12, 2026](https://mp.weixin.qq.com/s?__biz=MzIzOTU0NTQ0MA==&mid=2247559942&idx=1&sn=08953bb9fff5a3594e80a381157c5c11)

---

## Related reading

- [What Does Agent Memory Actually Remember?](https://doubixie.com/essays/what-does-agent-memory-remember/) · [Markdown](https://doubixie.com/essays/what-does-agent-memory-remember/index.md)
- [Are You Using Agents to Extend Yourself or Avoid Yourself?](https://doubixie.com/essays/are-agents-expanding-your-judgment/) · [Markdown](https://doubixie.com/essays/are-agents-expanding-your-judgment/index.md)
- [One Year of OpenClaw](https://doubixie.com/notes/one-year-of-openclaw/) · [Markdown](https://doubixie.com/notes/one-year-of-openclaw/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/working-with-agents/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fthe-skill-that-sends-my-wechat-drafts%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
