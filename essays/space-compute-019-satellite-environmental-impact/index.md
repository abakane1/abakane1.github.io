# Space Compute 019: Do Satellites Need Environmental Impact Assessments?

Zuliang Zhao · 2026-11-28 · en

[Canonical article](https://doubixie.com/essays/space-compute-019-satellite-environmental-impact/) · [中文版](https://doubixie.com/zh/essays/space-compute-019-satellite-environmental-impact/)
· [Source](https://mp.weixin.qq.com/s/Kg283GPd0y31lUCfHkkm6Q)
· [Topic guide](https://doubixie.com/topics/space-compute/)

When the FCC conditionally approved SpaceX's one-million-satellite Starmind orbital data center, the real fight turned on environmental review—and the 600 km atmospheric drag line separating natural decay from century-long debris.

---

On November 25, 2026, the U.S. Federal Communications Commission (FCC) conditionally authorized SpaceX's **Starmind** orbital data center system—capped at up to one million satellites.[^1]

Most headlines fixated on the "one million" number. Plenty of commentary has already covered that angle. Here is what caught my eye instead.

After SpaceX filed the application in January, the public comment docket drew more than 1,500 submissions.[^2] Scientific and dark-sky groups—including the American Astronomical Society (AAS), DarkSky International, and the Secure World Foundation—alongside competitors such as Amazon and Viasat filed oppositions asking the FCC to deny the request, or at minimum conduct a full environmental impact assessment first.[^1]

So in its November 25 order, the FCC devoted a dedicated section to answering a deceptively simple question: **when you launch compute satellites into space, do they require an environmental review?**[^1]

Everyone understands why factories, highways, and terrestrial data centers go through environmental impact assessments. Hundreds of kilometers above Earth, what exactly is there to assess?

## 01 · What Environmental Review in Orbit Actually Covers

Astronomers and atmospheric scientists are not worrying about deep space itself. They are worrying about how satellites affect Earth across three stages of their lifecycle: launch, on-orbit operations, and end-of-life disposal.

**First, launch emissions.** As rockets climb, propellant combustion deposits exhaust directly into the upper atmosphere. A June 2025 atmospheric modeling study estimated that if global rocket launches climb to roughly 1,000–2,000 per year by 2030, chlorine from solid propellants and black carbon across multiple fuel types could reduce total column ozone across mid- and low-latitudes by an estimated 0.17% to 0.29%.[^3]

![Global annual rocket launches through 2024 and two 2030 modeled growth scenarios](https://doubixie.com/essays/space-compute-019-satellite-environmental-impact/revell-2025-launch-scenarios.png)
*Global annual orbital launches through 2024 alongside two 2030 modeled scenarios (conservative weekly growth vs. ambitious 2,040 launches/year). Source: L. E. Revell et al., npj Climate and Atmospheric Science, June 9, 2025. Dashed lines represent modeled scenarios, not historical launch counts.*[^3]

**Second, on-orbit interference.** In May 2019, while Lowell Observatory was imaging the NGC 5353/4 galaxy group, a newly launched train of Starlink satellites crossed the field of view, slashing long-exposure frames with bright diagonal streaks.[^4] That was visible-light interference. With orbital data centers, the AAS raised a fresh concern in its November 25 statement: could large constellations of continuously running compute nodes radiating waste heat brighten the infrared night sky and degrade infrared astronomy?[^5]

![Starlink satellite trails captured by Lowell Observatory in May 2019](https://doubixie.com/essays/space-compute-019-satellite-environmental-impact/lowell-starlink-trails.jpg)
*Starlink satellite trails crossing Lowell Observatory's exposure of galaxy group NGC 5353/4 on May 25, 2019. Photo: Victoria Girgis / Lowell Observatory (showing Starlink satellites, not the undeployed Starmind system).*[^4]

**Third, atmospheric reentry.** The standard end-of-life disposal method for low-Earth-orbit satellites is burning up on reentry. A 2024 study estimated that a 250 kg satellite made roughly 30% of aluminum generates around 30 kg of aluminum oxide nanoparticles upon ablation; with mega-constellations cycling through disposal, total annual aluminum oxide deposition in the upper atmosphere could exceed 360 metric tons.[^6] High-altitude NOAA research aircraft have already detected metals traced to satellite and rocket-stage reentry inside stratospheric aerosols.[^7]

## 02 · Why the FCC Declined Further Environmental Review

With that much opposition on the docket, why did the FCC decline to require a full environmental review?

Under the U.S. National Environmental Policy Act (NEPA), federal agencies generally assess major federal actions for environmental impacts before approval. Historically, however, the FCC applied a categorical exclusion dating back to 1986 to satellite constellations—meaning no detailed review unless "extraordinary circumstances" warranted one.[^8]

In late September 2026, the FCC rewrote that rule altogether. Its rationale was blunt: satellites operate outside Earth's territory, and the FCC only licenses radio spectrum rather than controlling how companies manufacture or launch spacecraft—therefore NEPA environmental review does not apply to satellite licensing.[^9]

One neat legal wrinkle: that new rule does not take formal effect until December 17, 2026.[^9] Because the November 25 Starmind order landed three weeks early, the FCC explicitly added that *even under the outgoing rule*, no extra environmental assessment was required.[^1]

The Commission gave two concrete reasons why Starmind did not trigger "extraordinary circumstances": first, commercial rocket launches are separately licensed by the Federal Aviation Administration (FAA), which already reviews launch environmental impacts (including prior SpaceX launches); second, objectors had not presented sufficient evidence on reentry impacts to warrant an additional FCC review.[^1]

The order drew equally clean lines around the remaining objections: for optical astronomy, it accepted SpaceX's commitment to coordinate with the National Science Foundation without adding binding conditions; infrared waste heat was deemed outside the scope of the RF licensing proceeding. Petitions to deny from Amazon, Viasat, and the AAS were rejected.[^1]

Notably, the FAA is moving in a similar direction: in July 2026 it opened rulemaking to exempt certain commercial rocket launches from several regulatory constraints including NEPA, though that proposal is not yet final and current pre-launch environmental reviews still apply.[^10][^11]

## 03 · How Europe and China Split Ground vs. Orbit

Curious how other major jurisdictions handle the same question, I checked Europe and China.

**Europe** has been drafting the *EU Space Act*. The initial June 2025 Commission proposal was ambitious: space operators would have to calculate full lifecycle "environmental footprints"—from manufacturing and launch through end-of-life—submit formal environmental declarations, and carry eco-labels.[^12]

Then came industrial pushback. In the 2026 Council negotiations, worried about compliance burdens on European aerospace firms, negotiators stripped out the standalone environmental declarations and eco-labels.[^13] The current clean text keeps a baseline requirement for a lifecycle assessment study during certification, while making unified methodologies and centralized reporting voluntary for now.[^14] The bill remains in trilogue-style negotiations between the European Parliament and Council and is not yet finalized.[^15][^16]

**China** draws a sharp boundary between ground infrastructure and orbital operations.

On the ground, launch sites and rocket assembly plants undergo strict project environmental impact assessments under China's *Ecological and Environmental Code*, which took effect in August 2026.[^17] Two public cases illustrate how granular this is: in August 2026, Haiyang in Shandong published an EIA approval notice for a solid-rocket assembly plant rated at 10 rockets per year—detailing exhaust from airframe solvent wiping, boundary noise limits, and hazardous waste alcohol-drum disposal.[^18] Likewise, the specialty propellant and gas support facility for the Hainan Commercial Spacecraft Launch Site received formal provincial EIA approval in July 2024.[^19]

![Aerial view of Launch Pads 1 and 2 at the Hainan Commercial Spacecraft Launch Site](https://doubixie.com/essays/space-compute-019-satellite-environmental-impact/hainan-commercial-launch-site.jpg)
*Aerial view of Launch Pads 1 and 2 and connecting roads at the Hainan Commercial Spacecraft Launch Site (photographed June 30, 2024; published on gov.cn December 3, 2024). Source: Xinhua. Shown to illustrate ground launch-site infrastructure, not a close-up of the separate Jovo Energy specialty gas facility.*[^19]

Once hardware reaches launch and orbit, China's regulatory emphasis shifts away from "atmospheric EIA" toward **orbital debris and traffic safety**. Under the China National Space Administration's 2025–2027 commercial space action plan, priorities center on a national space law, debris mitigation, launch licensing, and space traffic management.[^20] Six national space-debris standards took effect in 2025,[^21] codifying everything from pre-launch debris-mitigation reviews (`GB/T 45737-2025`) to on-orbit collision warning (`GB/T 45740-2025`).[^22][^23]

## 04 · The Real Fault Line in SpaceX's Order: 600 Kilometers

After comparing all three frameworks, one boundary inside SpaceX's FCC order jumps off the page: **600 kilometers**.

SpaceX's conditionally approved Starmind shells span altitudes from 500 km to 1,002 km across six orbital layers—and four of those six layers sit **above 600 km**.[^1]

Why does 600 km matter so much? Atmospheric drag. Below 600 km, even though the upper atmosphere is tenuous, residual drag pulls a dead or unresponsive satellite back down within a few years—making it realistic to comply with the FCC's five-year post-mission deorbit rule.

Above 600 km, air density drops sharply. A satellite that fails at 700, 800, or 1,000 km can take decades—or over a century—to decay naturally, turning into long-lived orbital debris.[^24]

Precisely because spacecraft above 600 km neither decay quickly on their own nor come down cheaply under active propulsion, SpaceX requested a waiver to push end-of-life satellites above 600 km into higher graveyard orbits or out of Earth orbit altogether.[^1] Here, the FCC did *not* wave them through: citing insufficient technical evidence to demonstrate compliance, it placed that disposal waiver on hold.[^1]

---

Until recently, conversations about orbital compute revolved around Starship lift capacity, radiation-hardened silicon, solar power, and thermal radiators. Reading the Starmind order alongside U.S., EU, and Chinese rules shows that environmental review and end-of-life disposal have officially arrived at the approval table.

Still, humans instinctively draft rules for space by copying habits from Earth. **In a frontier where almost nobody operates yet, rules rarely get finalized before anyone builds—whoever deploys first ends up defining the baseline.**

There is an old Chinese saying about fishing in muddy waters. If you have read this far, you can probably guess what comes next.

---

### Sources

[^1]: FCC Space Bureau, *SpaceX Orbital Data Center System (Starmind) Authorization Order* (DA 26-1273, November 25, 2026).
[^2]: Quartz, *The FCC gave SpaceX approval for up to 1 million AI data centers in space* (November 25, 2026).
[^3]: L. E. Revell et al., *Near-future rocket launches could slow ozone recovery*, npj Climate and Atmospheric Science (June 9, 2025).
[^4]: Victoria Girgis / Lowell Observatory, Starlink satellite transit across NGC 5353/4 field of view (May 25, 2019).
[^5]: American Astronomical Society (AAS), Statement on FCC authorization of SpaceX Starmind (November 25, 2026).
[^6]: J. P. Ferreira et al., *Potential Ozone Depletion From Satellite Demise During Atmospheric Reentry*, Geophysical Research Letters (2024).
[^7]: D. M. Murphy et al. (NOAA), *Metals from spacecraft reentry in stratospheric aerosol particles*, PNAS (PMC10614211).
[^8]: U.S. Government Accountability Office (GAO), GAO-23-105005 (November 2, 2022).
[^9]: U.S. Federal Register, 91 FR 74024 (FCC 26-64, November 17, 2026).
[^10]: U.S. Federal Register, 91 FR 47997 (FAA-2026-8614, July 30, 2026).
[^11]: U.S. Code of Federal Regulations, 14 CFR § 450.47 (current text).
[^12]: European Commission, *EU Space Act* proposal COM(2025)335 (June 25, 2025).
[^13]: Council of the EU Cyprus Presidency Progress Report ST-8861-2026-INIT (May 8, 2026).
[^14]: Council of the EU Irish Presidency clean text 15118/26 (October 29, 2026).
[^15]: European Parliament Legislative Observatory file 2025/0335(COD) (November 25, 2026).
[^16]: Council of the EU Progress Report 15547/1/26 REV 1 (November 23, 2026).
[^17]: *Ecological and Environmental Code of the PRC* (Ministry of Ecology and Environment text, effective August 15, 2026).
[^18]: Yantai Ecology and Environment Bureau, Haiyang Branch, EIA pre-approval notice for solid-rocket final assembly & testing plant (August 2026).
[^19]: Jovo Energy Announcement 2024-083 (August 31, 2024); aerial photograph via Xinhua / gov.cn (December 3, 2024).
[^20]: China National Space Administration (CNSA), *Action Plan for High-Quality and Safe Development of Commercial Space (2025–2027)* (November 2025).
[^21]: UN COPUOS Scientific and Technical Subcommittee, 1039th Meeting Record (statement by the Chinese delegation).
[^22]: National Standard GB/T 45737-2025, *Pre-launch Space Debris Mitigation Review Requirements*.
[^23]: National Standard GB/T 45740-2025, *Technical Requirements for Space Debris Collision Warning*.
[^24]: Orbital Radar, *25-Year Rule: Satellite Deorbit Deadline Explained* (October 8, 2026).

---

## Related reading

- [Space Compute 020: Why Decode a Video Aboard a Satellite?](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/) · [Markdown](https://doubixie.com/essays/space-compute-020-decoding-video-in-orbit/index.md)
- [Space Compute 018: Who Will Match Customers With Computing in Orbit?](https://doubixie.com/essays/space-compute-018-orbital-compute-marketplaces/) · [Markdown](https://doubixie.com/essays/space-compute-018-orbital-compute-marketplaces/index.md)
- [Space Compute 003: The Supply Chain Behind SpaceX’s Listing](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-019-satellite-environmental-impact%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
