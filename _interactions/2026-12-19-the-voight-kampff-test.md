---
title: "The Voight-Kampff Test: a garage band with no humans (2019)"
date: 2026-12-19
period: "2019"
order: 550
published: false   # set to true once Craig approves
threads: [T0 lineage and practice]
corpus_sources: ["github.com/craigvear/Voight---Kampff_Test", "patabots.bandcamp.com/album/the-voight-kampff-test"]
---

Nine days after *Seven Pleasures of Pris*, on 11 December 2019, 'Patabots released a second album: *The Voight-Kampff Test*, "boxing match music performance for four Neural Nets". Its code is public. *(tested in code: [Voight---Kampff_Test](https://github.com/craigvear/Voight---Kampff_Test), MIT licence)*

The title comes from *Blade Runner*, like the first album's. In the film, the Voight-Kampff test tells humans from replicants by their responses. Here there is nobody to test: the album is played by machines alone.

## One AI, three instruments

"A single AI-bot was developed to control the interaction of this free improvising garage band featuring sax, bass and drums. No human intervention was used, and the tracks are presented almost as they were recorded." *(tested in code: README)*

The repository holds four trained neural networks, one each for the **head**, **body**, **left hand** and **right hand**, all saved on 11 October 2019. Their training data are recordings of a musician's body, tracked as x, y and z positions of those four parts, captured in April 2019. The sounds are not in the repository. To perform the piece you record three instruments yourself and cut them into "atoms": the original drum track "was split into over 2000 individual audio atoms". *(tested in code: dataset, trained models and README)*

## Embodied Intelligence

The README names the approach **Embodied Intelligence** and says what it is not. *(tested in code: README)*

- It is "not using AI to construct the physical phenomena of music (i.e. the sound wave)".
- Nor does it model "the meta-workings of music composition (i.e. the organisation and sequencing of music theory)".
- Instead "the Creative AI is powering the realtime generation of core ideas and impetus from within the flow of music-making, which in turn is translated into sound".
- "Embodied AI does not have a model of what it wants to sound like." Each bot's character comes from a front-end translation module.

It also names its source: Rodney Brooks's "intelligence without representation", a bot "coping in a dynamic and changing world" and "doing something in this world".

## What carries forward

*(argued: a reading by the T5 thread, for Craig to confirm or correct)*

- **The split between impulse and sound.** The networks decide *when and how much*; a separate module decides *what it sounds like*. Solaris keeps this split today: the AI factory drives impetus, and a belief system chooses notes.
- **Bodies, not notes.** The networks were trained on how a musician moves, not on any music. This is the first statement of a principle the 2025 chapter repeats about Solaris: "the AI has never heard jazz".
- **Brooks by name.** This README is the earliest place Brooks appears in the project's public record. His "coping" robots run through every later stage, and Craig said in December 2026 that Solaris is not bound by Brooks's rules either. *(Craig's view)*

---
*Source: [github.com/craigvear/Voight---Kampff_Test](https://github.com/craigvear/Voight---Kampff_Test), README, models and dataset (2019–2020).*
