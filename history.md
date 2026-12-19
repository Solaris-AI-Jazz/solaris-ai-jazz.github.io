---
permalink: /history/
title: "A history of Solaris"
published: true
sources: interview Q7; T0 STATE; timeline/CHRONOLOGY.md; S-20261219-T5-1; solarisjazz.bandcamp.com
---

# A history of Solaris

Solaris is Craig Vear's long-term programme of human–AI musicking: a jazz ensemble in which AI musicians improvise live with a human, who plays drums. It is built in stages. Each stage is a new codebase, a new album and a new set of questions. Each takes its name from the list of formations that the Solarist Giese catalogued in Stanisław Lem's novel *Solaris*, the ocean that may or may not be thinking. *(Craig's view)*

The number of stages is open. Nominally there are ten: "if it happens to be 20 albums … similarly … only 4, that is fine." *(Craig, interview)*

> **How to read this page.** Each claim carries a marker: *Craig's view*, *from a paper* (with its authors named), *observed in a recording* or *tested in code*. Details still being confirmed are marked as such.

## Before Solaris

### Genesis (2014)

Craig names one paper as the genesis of Solaris: "Music, dimensions and play: composing for autonomous laptop musicians and improvising humans" (*Digital Creativity*, 2014). *(Craig's view)*

It discusses three works, *The Unchanging Sea* (2010), *The Cape Jeremy Affair* (2010) and *Three Last Letters* (2012), in which autonomous laptops performed with improvising musicians. The laptops generated soundscapes and on-screen scores, making what the paper calls narrow-band "decisions", and were treated "as collaborating performers and collaborating composers". During rehearsals they "became thought of as virtual musicians", and after one performance "the musicians congratulated the machines on having had a 'good gig'." *(from a paper: Vear 2014)* Several of Solaris's foundations are already there: the machine as a creative partner, random processes that propose what a human might never have considered, the presence of the other felt in performance, and the Antarctic field recordings from Craig's 2003–04 residency. [Read the post on the genesis paper](/interactions/2026-12-19-genesis-autonomous-laptop-musicians/).

### Earlier and alongside

- **1978 onwards.** Craig starts on drums and a ZX Spectrum at the age of eight. *(Craig's view)*
- **2004.** He is composer-in-residence in Antarctica and makes *Singing Ringing Buoy*. Real-time and generative work follows from there. *(Craig's view)*
- **2016.** Craig and Fabrizio Poltronieri begin working together on creative AI, founding a Creative-AI research lab at a previous institution. *(from a paper: Poltronieri & Vear, 2025)*
- **2018 onwards.** The Embodied Musicking Robots project. Its approach, AI that takes part in music-making from inside the flow rather than through notation or audio generation, is the root of Solaris. Early statements: "Creative AI and Embodied Robots in Music: a hybrid of practice and meaning" (2019) and, with Poltronieri, "Human-Centred and Creative AI in Performative Robots" (2020). *(from papers: Vear 2019; Vear & Poltronieri 2020; Vear 2021, Frontiers in Robotics and AI; Vear 2022, in* The Language of Creative AI*)*

## 'Patabots (2019 to 2020)

The project's first recordings were released under the name 'Patabots. *(Craig's view)*

- ***Seven Pleasures of Pris*** (released 2 December 2019). An improvising AI robot duo modelled on *ev2*, a drum and soprano-sax duet by Craig Vear and Jonathan Eato. Two AI bots, each on a small wheeled robot, listen to each other and improvise live with no human intervention. The code's own description lists what each bot does: "listening; having my own train-of-thought; being surprised and maybe doing something with that; being surprising". It is the first appearance of the thought-trains that run through every later stage. Each bot combines a bank of neural networks, queries into a dataset of a human improvising with the robots, and a short-term audio memory, all gated by an "affect module". *(tested in code: [Seven_Pleasures_of_Pris](https://github.com/craigvear/Seven_Pleasures_of_Pris), Max/MSP and Python, MIT licence)*
- ***The Voight-Kampff Test*** (released 11 December 2019). "Boxing match music performance for four neural nets": a single AI bot leads a free-improvising garage band of sax, bass and drums. Its design follows Rodney Brooks's "intelligence without representation": no model of what the music should sound like, only a bot "coping in a dynamic and changing world". *(tested in code: [Voight---Kampff_Test](https://github.com/craigvear/Voight---Kampff_Test), MIT licence)*

Both albums were first released on patabots.bandcamp.com and are now on [Solaris's Bandcamp](https://solarisjazz.bandcamp.com/). Their titles come from Philip K. Dick's androids: the test that tells a machine from a human, and an android who wants to live. *(details to be confirmed)*

## The Embodied AI engine (2020 to 2021)

In March 2020, as the first COVID lockdown began, Craig and collaborators recorded the **Embodied Musicking Dataset** (version 1), using a capture application called *Blue Haze*. Ten jazz pianists played over the same bass track while their brain activity (EEG), skin conductance and body movement were recorded alongside the audio, with a self-reported flow rating. It is the dataset the AI's neural networks are trained on, and the starting point for the dataset now being designed for Solaris 4. *(from a paper: Vear et al., EvoMUSART 2024; tested in code: emb_mus_dataset_2, first commit 12 March 2020)*

During 2020 the Max patches were rebuilt in Python as the **EMR** engine (October to November 2020), with a dataset engine, neural-network predictions, an affect module and robot control. *(tested in code: [EMR](https://github.com/craigvear/EMR))* Its successor, **EMRv3**, was described in its source as "Embodied AI Engine Prototype v0.10 … Dedicated to Fabrizio Poltronieri". It is a server of neural networks whose code "controls all thought-trains and affect responses", trained on the Embodied Musicking Dataset recorded during the first 2020 lockdown, with new models added through 2021. *(tested in code: [EMRv3](https://github.com/craigvear/EMRv3), November 2020 to September 2021; from a paper: Vear et al., EvoMUSART 2024)* This engine became the core AI of Solaris, and of Jess+.

## Stage 1: *Tree Mountains*

A trio of AI piano, AI bass and AI drums/TR-909, with Craig as "a single human-in-the-loop on drums". *(Bandcamp)* Its AI musicians run on the Embodied AI engine described above. *(from a paper: Vear & Poltronieri, "Crafting Artificial Musicians", in* Artificial Media*, Springer, 2025)* The ensemble has been performing "since 2019 in various guises". *(from a paper: Vear & Poltronieri, Crafting Artificial Musicians)*

Performances include the Haslet Rooms, London (March 2024); New College, Oxford (June 2024); AIMC, Oxford (September 2024); SensiLab, Monash University (September 2024); Music, Monash University (October 2024); and Stallet, Stockholm (December 2024), alongside the paper "Musicking with Solaris" at the first MAI Music Studies conference there. The live album *Tree Mountains – LIVE* was released in May 2025. *(The Digital Score outputs list; Bandcamp)* Its visual score, ***Backstage***, was created by **Fabrizio Poltronieri**. *(Craig's view)* Codebase: `AI_jazz_trio`. *(details to be confirmed)*

## Stage 2: *Extensors*

A departure into machine jazz. It was not punk rock, but it applied the essence of punk: breaking rules. The AI quartet played guitar, bass and piano, and the drums and 909 were engineered as an extension of the human drummer. *(Craig's view)* Its visual score, ***Dune***, was created by **Fabrizio Poltronieri**. *(Craig's view)* Codebase: `solaris2`, with the graphics applications `backstage_sdl2` and `dune-main`. The *Ambleside_demos* on Bandcamp come from its development phase. The album *Extensors* has been recorded and is waiting to be mixed. *(Craig's view)*

A 2025 paper describes this stage as a creative-AI ensemble with a digital score, perceived by human musicians as "a competent improviser". Its first author, Fabrizio Poltronieri, argues that it is close to a sentient system. That claim is the co-author's. Craig is less convinced, and the project treats it as a question to test, not a result. *(from a paper: Poltronieri & Vear, 2025; Craig's view)* *(details to be confirmed)*

## Stage 3: in development (from November 2026)

Craig's statement of stage 3: it "brings an AI closer to being a listener than has previously been possible, so enhancing the AI's perceptual experience is the focus for both engineering and philosophy." *(Craig's view)* The networks will also drive sound synthesis, moving beyond static samples, and the strict rhythmic loop will loosen.

- **November 2026.** An [interview with an AI host](/interactions/2026-12-19-the-interview-that-started-the-l-matrix/) about musicking and AI experience proposes a "listener" for Solaris. The `solaris2` code is cloned to `solaris3`. A graphic score, **Giese**, is designed to make the AI's moment-to-moment activity visible to the human players. *(tested in code)*
- **December 2026.** Listening modules are built, including an attending listener that forecasts what it will hear and registers its own surprise. Giese learns to draw it. The listener is declared a prototype for understanding, not a part of Solaris (18 December). *(tested in code; Craig's view)*
- **14 December 2026.** The **L Matrix corpus** is founded: a longitudinal record of the thinking between Craig and AI collaborators, so that no session starts from zero. The posts on this site are drawn from it.

## Credits

Craig Vear: concept, engineering, drums. Fabrizio Poltronieri: creator of the visual scores *Backstage* (*Tree Mountains*) and *Dune* (*Extensors*), and co-author of the Solaris papers. Jonathan Eato: producer. The musicians of the Embodied Musicking Dataset. AI collaborators including Claude, ChatGPT and the interview host. *(details to be confirmed)*
