# Space Compute 020: Why Decode a Video Aboard a Satellite?

Zuliang Zhao · 2026-12-09 · en

[Canonical article](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/) · [中文版](https://doubixie.com/zh/essays/space-compute-020-decoding-video-in-orbit/)
· [Source](https://mp.weixin.qq.com/s/WR181P66RA3LCmj2vEBjcD3UFFG1ny5zBCQ93fsAxd7wNCgT3OvBZ0FVQ7LeFPR8ss8pACfH86l)
· [Topic guide](https://doubixie.com/topics/space-compute/)

ADA Space and China Telecom AI demonstrated generative video decoding in orbit. Moving decoding onto the satellite lets ordinary field receivers play live footage from disaster zones.

---

Picture a mountain valley right after a heavy rainstorm. A patrol worker walking a remote route finds a section of road washed out ahead. He pulls out his phone, records a short clip, and tries to send it to colleagues outside the valley so they can see how bad the collapse is.

He taps send. The progress bar barely moves—cellular coverage in the mountains is too weak. The crew brought a portable satellite terminal, finds an open clearing, and locks onto a satellite. Still, uplinks are slow: a few lines of text get through, while a fresh video clip is too heavy to push up.

Sending a plain text message saying "the road collapsed" doesn't tell anyone outside whether vehicles can still pass. Is there a way to transmit far less data up to the satellite and still let people on the ground see the footage?

![Emergency communications rescue crew in Suichuan, Jiangxi, September 2026](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/figure-01.jpg)

*Figure 1: Emergency communications field restoration in Suichuan, Jiangxi, September 2026. Photo courtesy of China Telecom Jiangxi via CNR.*

On December 2, 2026, Adaspace Technology Co., Ltd. (ADA Space) and China Telecom's Institute of Artificial Intelligence disclosed an in-orbit trial tackling exactly that problem: getting video out of weak-signal sites. They first compressed the video heavily before uplinking it, then had a satellite decode and reconstruct the footage in orbit before broadcasting it back down. Beyond mountain areas, ADA Space highlighted maritime operations, disaster relief, and remote industrial sites as target scenarios. [1, 2]

---

Back on the mountain road, the patrol worker passes the clip to a local field device. Using an AI encoder, the device compresses the video into a compact string of numbers—keeping key frames and recording how the scene evolves in far fewer bits so the video can be rebuilt downstream. That compressed representation is called a "token stream." [3]

Why send a token stream instead of video? Because field-to-satellite uplink bandwidth is narrow; sending fewer bits over the same link means finishing sooner. According to ADA Space, the trial achieved roughly a 40× compression ratio on 1080p video. The field device does the encoding pass first and uplinks only the compact token stream. [1]

![Generative video compression pipeline encoding input video into compressed tokens and decoding them back into video](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/figure-02.png)

*Figure 2: Video encoded into compressed tokens and reconstructed by a generative decoder. Excerpted from Figure 1 (lower panel) of the China Telecom AI Institute paper.*

---

In a conventional setup, the satellite simply relays that token stream to a ground station, where a command center decodes and watches the video on site. At that point, the clip has reached headquarters.

![NASA White Sands ground station antennas illustrating fixed ground receiving infrastructure](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/figure-03.jpg)

*Figure 3: NASA White Sands ground station antennas, illustrating fixed ground receiving facilities. Photo: NASA.*

So why run the decoder *on the satellite* instead? One line in the announcement explains the motivation: delivering the video to more ground receiving points that lack this specialized decoding stack.

Suppose several other rescue outposts also need to see the washout. They can receive satellite signals and their screens can play standard video, yet they cannot decode the custom token stream. Headquarters sees the scene; the forward outposts still cannot. [1, 2]

Playing a video file and reconstructing video from a neural token stream are two very different tasks.

The latter requires the matching AI model plus hardware fast enough to run it in time. In benchmarks by the China Telecom team on the same GPU for the same short HD clip, decoding took far longer than encoding. A temporary field command post may lack that kind of compute on hand. [3]

In the trial, the satellite ran the decoding model on its onboard compute payload, turning the token stream back into standard video before transmitting it over the relatively roomier downlink. Any receiving site with ordinary playback gear could then view the footage directly and make decisions. [1]

![In-orbit decoding link diagram from ADA Space Hong Kong Stock Exchange announcement](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/figure-04.png)

*Figure 4: The onboard satellite decoding link disclosed by ADA Space (HKEX Chinese announcement, page 1).*

![Comparison of ground-station decoding versus onboard satellite decoding](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/figure-05.png)

*Figure 5: Comparing decoding placement and downlink content across both architectures. Left: ground-station decoding; right: onboard decoding drawn from ADA Space's disclosure.*

The opening photo comes from flood rescue work in Suichuan, Jiangxi, where technicians hiked a portable satellite terminal into a village so reporters could transmit live footage. Ocean-going law enforcement vessels in Jiangsu have tested a similar workflow, compressing engine-room and deck video before sending it via satellite to shore command. [4, 5]

In emergencies, nobody knows ahead of time where terrestrial networks will fail—or which ad-hoc outpost will suddenly need eyes on the ground. Equipped ground stations can decode locally. When a command post is stood up on the fly with nothing more than standard video receivers, having the satellite decode first opens one more channel for seeing the scene.

In the worst moments, when roads are severed and terrestrial telecom goes dark, space may be the only path left open.

Remote-sensing satellites sweeping overhead show where floods hit and where roads broke. Communications satellites carry footage captured by people on the ground. If a satellite also carries compute to decode that video in orbit, even one temporary command post seeing the scene in time can make the difference for a rescue. [6]

Seeing orbital compute used here feels like a return to basics.

That one remaining link overhead can be a lifeline.

## Sources

1. ADA Space (Guoxing Aerospace), Voluntary Announcement on In-Orbit Space Compute Invocation for AI Flow, December 2, 2026. https://www1.hkexnews.hk/listedco/listconews/sehk/2026/1202/2026120202176_c.pdf
2. ADA Space, "ADA Space and China Telecom Complete AI Flow Orbital Compute Verification," ACN Newswire via TradingView, December 3, 2026. https://tw.tradingview.com/news/reuters.com,2026-12-03:newsml_ACN112035:0/
3. China Telecom Institute of Artificial Intelligence, *Generative Video Compression: Towards 0.01% Compression Rate for Video Transmission*, v2, Section 2.1 and Table 3. https://arxiv.org/html/2512.24300v2
4. CNR (China National Radio), "China Telecom Urgently Restores Communications Lifeline in Suichuan Disaster Area," September 6, 2026. https://jx.cnr.cn/dslb/20260906/t20260906_527806179.shtml
5. Sina Tech, "AI Flow Empowers Video Networks for HD Video Transmission in Weak-Signal Air-Space-Ground-Sea Scenarios," May 8, 2026. https://finance.sina.com.cn/tech/roll/2026-05-08/doc-inhxefhp4231873.shtml
6. China National Space Administration (CNSA), "Gaofen Satellites Support Longnan Mudslide Emergency Rescue." https://www.cnsa.gov.cn/n6758823/n6758838/c6810077/content.html

---

## Related reading

- [Space Compute 019: Do Satellites Need Environmental Impact Assessments?](https://doubixie.com/essays/space-compute-019-satellite-environmental-impact/) · [Markdown](https://doubixie.com/essays/space-compute-019-satellite-environmental-impact/index.md)
- [Space Compute 018: Who Will Match Customers With Computing in Orbit?](https://doubixie.com/essays/space-compute-018-orbital-compute-marketplaces/) · [Markdown](https://doubixie.com/essays/space-compute-018-orbital-compute-marketplaces/index.md)
- [Space Compute 003: The Supply Chain Behind SpaceX’s Listing](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-020-decoding-video-in-orbit%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
