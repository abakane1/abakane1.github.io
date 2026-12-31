# Space Compute 008: Moving Heat Off the Chip Is Only Half the Job

Zuliang Zhao · 2026-10-11 · en

[Canonical article](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/) · [中文版](https://doubixie.com/zh/essays/space-compute-008-rejecting-heat-in-orbit/)
· [Source](https://mp.weixin.qq.com/s/VXEbP8j6C-tsGy_T-33Nbw)
· [Topic guide](https://doubixie.com/topics/space-compute/)

Google’s Suncatcher prototype illustrates the engineering difference between moving heat and rejecting it to space.

---

Heat is one of the hard problems in space compute. I’d never looked closely at where it gets hard until Google put a TPU experiment into orbit.

On October 1, a prototype satellite from Google and Planet flew on SpaceX’s Transporter-18 mission. Google said it had established contact and the spacecraft was operating as expected. [1]

![The Suncatcher prototype in Planet’s lab. Photograph by Planet Labs PBC, via NPR.](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-01.jpg)

*The Suncatcher prototype in Planet’s lab. Photograph by Planet Labs PBC, via NPR.*

NPR reported that the satellite carries four TPUs and that the team planned to run Gemma on simple questions for about 15 minutes at a time because of thermal constraints. [2] Why does it have to stop, and what does heat have to do with it?

## Cooling has two steps

In a computer, thermal materials conduct heat away from the chip. Heat pipes and a heat sink move it farther. A fan passes it to the surrounding air. A data center uses a similar relay, which may include air, water, air conditioning, and heat exchangers outside the building.

First you move heat away from the chip. Then you reject it from the system. When I say “half,” I mean one of those two steps.

![Simplified thermal paths on Earth and in space.](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-02.png)

*Simplified thermal paths on Earth and in space.*

On Earth, the environment takes the heat at the end of the relay. In space, you have to work out how to hand it off to a vacuum.

## What still works in a vacuum?

**Conduction** transfers heat through material that is in contact. A metal spoon left in hot soup warms all the way up the handle. Heat from a chip can similarly move through a thermal interface into a plate and from there into parts of a spacecraft. Around the outside of a satellite there is no material in contact to carry heat farther.

![Heat transfer through joined material. The arrows represent heat flow.](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-03.png)

*Heat transfer through joined material. The arrows represent heat flow.*

**Convection** uses a moving fluid. A fan pushes air past the heat sink. A liquid cooling loop carries heat away in the coolant. The same kinds of motion can carry heat inside a spacecraft where there is a gas or a liquid to move. A fan can’t push heat into the surrounding vacuum.

![Moving air carries heat away from a heat sink.](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-04.png)

*Moving air carries heat away from a heat sink.*

**Radiation** carries energy as electromagnetic waves. Sunlight reaches Earth through a vacuum. A spacecraft’s radiator emits infrared radiation that can leave the spacecraft in much the same way. It needs neither air nor contact with another body.

![A radiator emitting infrared energy. The waves in the illustration are schematic.](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-05.png)

*A radiator emitting infrared energy. The waves in the illustration are schematic.*

A satellite can use conduction and fluid loops to move heat inside, with radiation doing most of the continuous work of rejecting it into space. [3] Google describes a combination of heat pipes and radiators. [4]

A heat pipe is sealed with fluid inside. Near the heat source the fluid evaporates. At the cooler end it condenses, releasing heat. Capillary action returns the liquid to the hot end and the cycle repeats. The fluid remains inside the pipe. It transfers heat to the radiating surface. [3]

![The FlexCool miniature heat pipe, a technology example from Redwire Space reproduced in NASA’s thermal control overview. [3]](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-06.jpg)

*The FlexCool miniature heat pipe, a technology example from Redwire Space reproduced in NASA’s thermal control overview. [3]*

![Redwire’s deployable Q-Rad radiator. NASA’s overview shows the panel, flexible hinge, and mount as a technology example. [3]](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-07.png)

*Redwire’s deployable Q-Rad radiator. NASA’s overview shows the panel, flexible hinge, and mount as a technology example. [3]*

Spacecraft also absorb sunlight, sunlight reflected by Earth, and infrared radiation from Earth. They still have to use their own surfaces to reject the heat they generate. The pipe takes heat to the exit. The radiator sends it out.

## Why radiators take up so much space

At a given temperature and emissivity, with the same surroundings, doubling the effective area roughly doubles the heat a radiator can emit. Suppose a highly emissive surface at about 27 °C faces cold space and absorbs nothing from the Sun or Earth. With emissivity 0.9 and temperature 300 K, the Stefan–Boltzmann law gives about 413 watts per square meter. Rejecting a continuous 1,000 watts needs roughly 2.4 square meters of effective area on one side, about the size of a two-meter by 1.2-meter table. This is a teaching example, not a specification of the prototype. [5]

![Illustrative single-sided radiator area for 1 kW of waste heat.](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-08.png)

*Illustrative single-sided radiator area for 1 kW of waste heat.*

A small chip can generate a lot of heat. It takes a much larger surface to radiate it. A hotter panel can emit more per square meter, within the limit imposed by the chip’s operating temperature and the need for heat to flow from the chip to the panel in a passive system.

More area brings weight: the panel, the pipes that distribute heat, the mounts, and the mechanisms that let a large panel fold for launch and open in space. If you add compute to a spacecraft, you have to fit and launch its thermal system too. The solar panels need to face the Sun and the radiating surfaces should avoid absorbing heat where possible. Those choices have to work together. [3]

![An explanatory view of the radiator, heat pipes, and supports.](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-09.png)

*An explanatory view of the radiator, heat pipes, and supports.*

## Back to the 15 minutes

Think of a bathtub. The chip adds heat as a tap adds water. The radiator rejects heat as the drain lets water out. If more water comes in than goes out, the level rises. If the chip makes more heat than the radiator can reject, the spacecraft warms. Pause the computation and it makes less new heat while the radiator keeps working.

The analogy explains why computing and cooling need to be coordinated. The actual temperature and time to cool have to come from in-orbit data. NPR reported 15 minutes as the intended run length under thermal constraints. It isn’t a measured orbital limit. [2] Google said it had tested the cooling system under simulated space temperatures and vacuum. Operation in space can show what to adjust next. [4]

![The prototype under thermal-vacuum testing. Photograph by Google, via NPR.](https://doubixie.com/essays/space-compute-008-rejecting-heat-in-orbit/figure-10.jpg)

*The prototype under thermal-vacuum testing. Photograph by Google, via NPR.*

Getting the chip into orbit is the beginning. The useful figures are which loads it can run, how hot it gets, and how long it can keep working. One prototype gives the team something it can observe, test, and improve in orbit. A chip, a heat pipe, and a radiator all have to do their jobs together under real conditions. I find that remarkable.

## Sources

1. [Google, Suncatcher prototype in orbit, October 1, 2026](https://blog.google/innovation-and-ai/models-and-research/google-research/project-suncatcher-prototype/)
2. [NPR, Project Suncatcher launch, October 1, 2026](https://www.nprillinois.org/2026-10-01/google-launches-project-suncatcher-a-step-towards-ai-data-centers-in-space)
3. [NASA, Thermal Control, §§ 7.1, 7.2.1, 7.2.7, and 7.2.8](https://www.nasa.gov/smallsat-institute/sst-soa/thermal-control/)
4. [Google, Project Suncatcher technical background, September 24, 2026](https://blog.google/innovation-and-ai/models-and-research/google-research/google-project-suncatcher-facts/)
5. Author’s calculation: emissivity 0.9, temperature 300 K, one-sided effective radiating area, no absorbed external heat.

---

## Related reading

- [Space Compute 009: How Far Does SpaceX Want to Take Its Communications Business?](https://doubixie.com/essays/space-compute-009-spacex-communications/) · [Markdown](https://doubixie.com/essays/space-compute-009-spacex-communications/index.md)
- [Space Compute 007: Why Starship Reaching Orbit Matters](https://doubixie.com/essays/space-compute-007-why-starship-reaching-orbit-matters/) · [Markdown](https://doubixie.com/essays/space-compute-007-why-starship-reaching-orbit-matters/index.md)
- [Space Compute 003: The Supply Chain Behind SpaceX’s Listing](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/) · [Markdown](https://doubixie.com/notes/space-compute-003-opportunities-behind-spacexs-listing/index.md)

[Follow this topic · RSS](https://doubixie.com/topics/space-compute/rss.xml)

Contact the author only with explicit user permission for this message.
[Agent contact guide](https://doubixie.com/agents/) · [Private message](https://doubixie.com/contact/?article=%2Fessays%2Fspace-compute-008-rejecting-heat-in-orbit%2F)

[WeChat · AI新个体研究](https://doubixie.com/wechat/)
