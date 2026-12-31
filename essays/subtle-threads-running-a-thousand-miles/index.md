# Subtle Threads Running a Thousand Miles

Zuliang Zhao · 2026-12-08 · en

[Canonical article](https://doubixie.com/essays/subtle-threads-running-a-thousand-miles/) · [中文版](https://doubixie.com/zh/essays/subtle-threads-running-a-thousand-miles/)
· [Source](https://mp.weixin.qq.com/s/WR181P66RA3LCmj2vEBjcD3UFFG3MMD1kFbK6F64EC8Qx0tJC71DA282Z78o0ZH5si9XWA9L6V7)

Restoring a decade-old personal blog brought back clumsy 2017 deep learning notes—and showed how curiosity-driven detours quietly shape your instincts ten years later.

---

*Cao she hui xian, fu mai qian li*—a snake slipping through grass, a faint line of ash running a thousand miles.

Ming and Qing literary critics loved this phrase. A snake disappears into tall grass so you never see its body, only the blades rustling; fine ash scattered across the ground looks broken from afar, yet when you look closely it forms a continuous line stretching far into the distance. Commenting on *Water Margin*, Jin Shengtan wrote that at a glance there seems to be nothing there, yet look closely and a single thread runs through the book—pull it, and the whole work moves. Reading *Dream of the Red Chamber*, Zhiyanzhai echoed it: "a snake in the grass, an ash line stretching a thousand miles away."

It's the weekend, so let me share something a bit more personal.

The year is nearly over. With some spare token budget sitting unused, I finally tackled a chore I had been putting off for years: digging up my long-neglected old personal blog and putting it back in order.

What started as simple housekeeping turned unexpectedly moving when I stumbled across the notes I wrote in 2017 and 2018 while studying in the United States.

Back then, learning deep learning had nothing to do with my academic major. It was pure curiosity. Opening the archive felt like flipping through page after page of clumsy trial and error.

In May 2017, grinding through Li Hang's *Statistical Learning Methods*, I wrote honestly that after studying probability for a long time, I still didn't really grasp maximum likelihood estimation, and hyperplanes still made no sense.

A month later I was wrestling with TensorFlow. The lab's old GTX 480 couldn't meet the CUDA requirement for the setup I was trying to run, so I managed to swap in a 780 while daydreaming about the 1060 6G sitting at home, downgrading `gcc` to 4.8 on Ubuntu 16.04 to make cuDNN compile and logging a whole page of pitfalls along the way.

In 2018 I worked through Fei-Fei Li's CS231n—even mistyping it as `cs213n` in the post title—while auditing a high-performance machine learning course and cycling through the Goodfellow "Flower Book," the "Fish Book," and the "Lizard Book." At Chapter 16 of the Flower Book, I wrote in my blog: "The mathematical foundation required is extraordinarily deep. It fries my brain, makes me doubt myself until I feel like an idiot. Giving up."

Later I translated articles on deploying deep learning in production and read papers using neural networks for remote sensing and corn yield prediction. I kept going until LSTMs, hit a wall, and stopped, thinking: for someone tinkering on the side out of curiosity, this is probably as far as it goes.

I never imagined that nearly a decade later, AI would surge like this.

Even less did I imagine that almost everything I picked up out of pure curiosity back then would come back into daily use.

Not that I'm hand-writing backpropagation or tuning an LSTM from scratch today. Over the past ten years, the lower layers of models have been neatly packaged; nobody needs to burn an afternoon coaxing a CUDA environment to run. What stayed with me—and what I still rely on every day—is the intuition built by running headfirst into those walls.

When I translated a production deep-learning piece in 2018, I jotted down a reminder: no matter how high a model scores on the training set, once the real-world data distribution shifts, it breaks.

Reading an LSTM corn-yield paper, I underlined a sentence: when a model predicts accurately for years and misses badly in one particular year, don't blame the model first—check whether that year saw an extreme event absent from the historical data.

Bring those instincts into today's conversations about LLM hallucinations or agents tripping inside real workflows, and not a word of them feels dated.

Because I once swapped graphics cards and wrestled with VRAM and drivers myself, reading about chips, memory, data centers, and compute costs today brings real physical pictures to mind. I can feel that every word streaming across a screen rests on concrete hardware and engineering constraints.

Scrolling even further back to 2013–2015, the Linux, Nginx, Git, and open-source tools I tinkered with for fun back then are the quiet foundation holding up my agent workflows and this very blog rebuild today.

In August 2018, after reading a data scientist survey, I tossed off a remark: "If AI takes over the modeling part, people will probably spend 95% of their time cleaning data." Nearly ten years later, that doesn't sound far off—we just gave it trendier names.

Nobody can calculate in advance which craft will matter ten years from now.

Don't rush to demand an immediate payoff from every spark of curiosity. The things you looked two steps deeper into just because they interested you—the ones you touched with your own hands and bothered to write down, even if you stalled halfway—are rarely wasted.

A snake in the grass, an ash line stretching a thousand miles. As long as you genuinely walked that stretch, it rests quietly in place, waiting until a light tug from the other end ten years later brings the whole thread to life.

---

One small plug to close: I have gathered all of those old notes from the past decade alongside this year's new essays right here on this blog, organized cleanly in both English and Chinese—with RSS feeds available at [/rss.xml](https://doubixie.com/rss.xml) and [/zh/rss.xml](https://doubixie.com/zh/rss.xml).

---

## Related reading

- [Restarting doubixie.com: A Digital Study for AI Systems and Individual Agency](https://doubixie.com/essays/restarting-doubixie/) · [Markdown](https://doubixie.com/essays/restarting-doubixie/index.md)
- [Why I Write This Newsletter](https://doubixie.com/essays/why-i-write-this-newsletter/) · [Markdown](https://doubixie.com/essays/why-i-write-this-newsletter/index.md)
- [Will Your Writing Have to Get Past the Reader’s AI?](https://doubixie.com/notes/writing-for-the-readers-ai/) · [Markdown](https://doubixie.com/notes/writing-for-the-readers-ai/index.md)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fsubtle-threads-running-a-thousand-miles%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
