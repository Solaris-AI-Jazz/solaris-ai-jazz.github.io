---
title: "Embodied Musicking Robots: coping, experiential learning and belief (2018–2021)"
date: 2026-12-19
period: "2018–2021"
order: 700
published: false   # set to true once Craig approves
threads: [T0 lineage and practice, T3 artificial sentience]
corpus_sources: ["Vear 2021, Creative AI and Musicking Robots, Frontiers in Robotics and AI 8:631752", "github.com/craigvear/EMR", "github.com/craigvear/EMRv3"]
---

From 2018 Craig Vear ran a project called **Embodied Musicking Robots** (EMR). Its first full account, "Creative AI and Musicking Robots", was published in *Frontiers in Robotics and AI* in November 2021. It asks the question that still drives Solaris: *(from a paper: Vear 2021)*

> If we want robots to join us inside the creative acts of music, then how do we design and develop robot systems that prioritize the relationships that bind musicians inside the flow of music-making?

## EMRv1: three ideas

The paper's case study, EMRv1, was a small robot that improvised with Craig on table-top electric guitar. It rested on three ideas. *(from a paper: Vear 2021)*

1. **Coping.** After Rodney Brooks, whose robots led to the Roomba vacuum cleaner: a robot needs no model of its world, only goals and strategies for whatever the world throws at it. Craig's four rules: EMR must cope musically and in good time with shifts in the music; stay robust to small changes in the flow; keep several goals and seize creative chances; and "have some purpose in being".
2. **Experiential learning.** A Kinect camera tracked the x, y and z positions of the musician's hands, body and head, paired with the pitch and loudness of the sound. This kept "the meta-level DNA of musicking without the specifics or a representation of the music or the human". Four small neural networks, one per body part, learned to link movement to loudness. Every session with the robot added new data, so the human and the robot learned together, "in-the-loop and in-the-groove".
3. **Belief.** Not religious faith, but "an acceptance that something is true", in the sense used by the AI textbook of Russell and Norvig. The robot had to believe in its own view of the music, "even with glitches and bugs in the system".

The paper is careful about claims: "I am not suggesting that EMR is sentient or has perception of the world." Its conclusion is modest too. The approach "can be felt to be cooperative", but needs testing with "another unbiased collaborator", which the pandemic had made difficult. *(from a paper: Vear 2021)*

## The code

The public repositories show the move from Max/MSP to Python. *(tested in code)*

- **[EMR](https://github.com/craigvear/EMR)** (October–November 2020): a Python robot with separate modules for the dataset engine, neural-network predictions, an affect module and the robot's movement and sound, run as parallel streams.
- **[EMRv3](https://github.com/craigvear/EMRv3)** (November 2020): a client that listens to the microphone and sends its level to an AI engine, with a recurrent neural network trained in the same month. It is dedicated to Fabrizio Poltronieri.

By the time the paper was published, EMR was at version 4, "migrated to Python" with "a hive of neural networks" trained on the Embodied Musicking Dataset. *(from a paper: Vear 2021)*

## What carries forward

*(argued: a reading by the T5 thread, for Craig to confirm or correct)*

- **The hive of networks** becomes Solaris's AI factory; the affect module becomes its gesture manager; belief becomes its belief system, the layer that chooses the notes.
- **The 2021 line on sentience is worth keeping in view.** In 2021 Craig did not claim that EMR perceived anything. Later papers go further, some of the claims being his co-author's. In December 2026 Craig's own position is that Solaris may already have Robert Kirk's "basic package" for perceptual experience by its architecture, while consciousness stays out of scope. *(Craig's view)*
- **"One real robot is worth a thousand simulated robots."** Craig quotes Brooks on this in 2022. Every claim in the project is tested by playing.

---
*Sources: C. Vear (2021), "Creative AI and Musicking Robots", Frontiers in Robotics and AI 8:631752, [doi:10.3389/frobt.2021.631752](https://doi.org/10.3389/frobt.2021.631752); github.com/craigvear/EMR and EMRv3.*
