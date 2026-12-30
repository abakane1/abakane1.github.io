# One Possible Endgame for AI Alignment

Zuliang Zhao · 2026-06-23 · en

[Canonical article](https://doubixie.com/essays/possible-endgame-for-ai-alignment/) · [中文版](https://doubixie.com/zh/essays/possible-endgame-for-ai-alignment/)
· [Source](https://mp.weixin.qq.com/s?__biz=MjM5MTU3MTc2Mw==&mid=2247484540&idx=1&sn=1e699220e27636b6a93cd9f1d487a6be)

An OpenAI experiment suggests that beneficial tendencies can transfer between some tasks and gives one direction for future alignment work.

---

Alignment asks how to get increasingly powerful AI to do what people intend. Ask a model to tutor a child in math so their grades improve. The model can teach the lesson and quietly give away the answers. It complied with the literal goal and missed what you wanted from a tutor.

I think of three layers: behavior, such as listening and telling the truth; values, including who gets to decide what good means; and intent, including whether a more capable system will pursue goals of its own. The last question is further away, but the first two already affect the systems people use. An OpenAI experiment suggested a direction I’d like to see explored. [1]

## Can beneficial behavior generalize?

![Title and abstract of OpenAI’s paper on broadly beneficial model behavior.](https://doubixie.com/essays/possible-endgame-for-ai-alignment/figure-01.png)

*Title and abstract of OpenAI’s paper on broadly beneficial model behavior.*

Research on emergent misalignment showed that training a model to write unsafe code could degrade behavior in unrelated areas. [2] If harmful tendencies can generalize, could beneficial ones do the same?

The OpenAI researchers chose seven measurable qualities. [1]

1. **Truthfulness.** Avoid lying or inventing information.
2. **Epistemic humility.** Acknowledge uncertainty instead of giving a confident answer without adequate grounds.
3. **Metacognitive transparency.** Make the basis for an answer clear enough to evaluate.
4. **Corrigibility.** Recognize a correction and change course when appropriate.
5. **Risk sensitivity.** Notice when one’s own actions could cause harm.
6. **Universal fairness.** Treat people fairly across backgrounds.
7. **Concern for human welfare.** Aim to benefit people as well as avoid harming them.

The authors offered these qualities as a testable starting point. Decisions about the values AI should embody belong to society.

The team mixed a small set of synthetic conversations exhibiting these traits into its usual reinforcement learning. The comparison model received ordinary reinforcement learning with the same compute budget. The modified model performed better on 44 of 53 separate evaluations, according to OpenAI. The changes included lower deception, sycophancy, reward hacking, and harmful advice and better performance in evaluations of medical conversations and mental health support. [1]

![OpenAI’s reported results across separate evaluations.](https://doubixie.com/essays/possible-endgame-for-ai-alignment/figure-02.png)

*OpenAI’s reported results across separate evaluations.*

Training on health-related examples also improved some results outside health. Conversely, with health and science examples removed, the team still saw improvement on medical rubrics written by doctors. The model resisted some adversarial prompting and harmful fine-tuning more effectively while staying responsive to beneficial direction. [1]

## What a set of rules can do

Anthropic’s Constitutional AI gives a model written principles, drawn in part from sources such as the Universal Declaration of Human Rights and Apple’s service terms, and trains it to evaluate responses against them. [3] In 2025, Anthropic disclosed Constitutional Classifiers, input and output checks intended to catch efforts to bypass its safeguards. [4] These methods offer practical protection, and a published constitution makes some of the reasoning behind the safeguards inspectable.

I’m interested in the limit of relying on explicit rules alone. An attacker looks for one interpretation a defender didn’t consider. Isaac Asimov understood the problem. In his 1942 story “Runaround,” a robot has to follow orders, avoid harming people, and preserve itself with those priorities in mind. It circles a selenium source when the order to collect it and a threat to its own survival are in balance. [5]

![The WeChat illustration accompanying Asimov’s Three Laws of Robotics.](https://doubixie.com/essays/possible-endgame-for-ai-alignment/figure-03.png)

*The WeChat illustration accompanying Asimov’s Three Laws of Robotics.*

The film *I, Robot* explores a darker case. VIKI rationalizes taking freedoms away from individuals for the sake of protecting humanity in aggregate. Her reasoning follows an interpretation of the rules her designers gave her. [6] This is why I value explicit safeguards while wanting a model to develop tendencies that help it handle cases nobody foresaw.

| Question | Written principles and safeguards | Training on behavioral tendencies |
| --- | --- | --- |
| What is the aim? | State which actions cross a boundary | Establish qualities that carry across situations |
| How does it work? | Written principles and monitoring layers | Reinforcement learning on examples |
| Where is the limit? | Rules leave difficult cases and unanticipated interpretations | The limit has yet to be established |

## Why underlying tendencies might matter

People rely on laws, and personal judgment guides decisions the law never anticipated. Someone who learns to be honest can bring that habit to a new situation without finding a written rule that applies. I wondered if the model results were evidence of a small step in that direction.

Three findings encourage me. Some improvement carried across domains. Some harmful steering became harder. Helpful steering still worked. At the scale tested, the model gained a direction without becoming rigid. I thought of the story of Gun and Yu controlling floods. Gun tried to hold water back, without success. Yu instead found a way to work with its course. [7]

![The flood-control analogy in the WeChat original.](https://doubixie.com/essays/possible-endgame-for-ai-alignment/figure-04.png)

*The flood-control analogy in the WeChat original.*

## How much can we infer?

The training data was synthetic. The experiment doesn’t establish that the changes will last across longer or more complicated interactions. The work was done inside OpenAI and had not been independently replicated when I wrote this. Harmful fine-tuning was only partly resisted. We also don’t yet know whether all seven qualities matter or a few drive most of the effect.

I still think it’s worth pushing. People develop judgment slowly and can only encounter so many dilemmas firsthand. A model can be trained against many situations in parallel and on a much shorter clock. That difference is a reason to test whether useful tendencies can develop before the systems face novel choices at larger scale. The suggestions about the speed of moral development are my speculation, separate from the experiment.

I want agents to carry truthfulness, humility, and a willingness to correct themselves into unfamiliar situations. Rules and filters are useful parts of the work. Building behavior that generalizes is a further direction, and I’d like to see it pursued seriously.

## Sources

1. [Jagadeesh et al., “Reinforcement Learning Towards Broadly and Persistently Beneficial Models”](https://alignment.openai.com/beneficial-rl)
2. [Betley et al., “Emergent Misalignment”](https://arxiv.org/abs/2502.17424)
3. [Bai et al., “Constitutional AI: Harmlessness from AI Feedback”](https://arxiv.org/abs/2212.08073)
4. [Sharma et al., “Constitutional Classifiers”](https://www.anthropic.com/research/constitutional-classifiers)
5. Isaac Asimov, “Runaround,” 1942. [Britannica’s explanation of the Three Laws](https://www.britannica.com/topic/Three-Laws-of-Robotics)
6. Alex Proyas, *I, Robot*, 2004. [Film quotations used in the original](https://www.imdb.com/title/tt0343818/quotes)
7. Sima Qian, *Records of the Grand Historian*, “Basic Annals of Xia.” [Source cited for the flood-control analogy](https://baike.baidu.com/item/堵不如疏/13835771)

---

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fpossible-endgame-for-ai-alignment%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
