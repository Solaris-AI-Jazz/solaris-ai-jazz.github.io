---
permalink: /history/
title: "A history of Solaris"
published: false   # set to true once Craig approves
sources: interview Q7; T0 STATE; timeline/CHRONOLOGY.md; S-20261219-T5-1; solarisjazz.bandcamp.com
---

# A history of Solaris

Solaris is Craig Vear's long-term programme of human–AI musicking: a jazz ensemble in which AI musicians improvise live with a human, who plays drums. It is built in stages. Each stage is a new codebase, a new album and a new set of questions. Each takes its name from the list of formations that the Solarist Giese catalogued in Stanisław Lem's novel *Solaris*, the ocean that may or may not be thinking. *(Craig's view)*

The number of stages is open. Nominally there are ten: "if it happens to be 20 albums … similarly … only 4, that is fine." *(Craig, interview)*

> **How to read this page.** Each claim carries a marker: *Craig's view*, *from a paper* (with its authors named), *observed in a recording* or *tested in code*. Where a date is approximate, it says so. [DRAFT NOTE: dates marked "?" wait for Craig.]

## Before Solaris

- **1978 onwards.** Craig starts on drums and a ZX Spectrum at the age of eight. *(Craig's view)*
- **2004.** He is composer-in-residence in Antarctica and makes *Singing Ringing Buoy*. Real-time and generative work follows from there. *(Craig's view)*
- **2016.** Craig and Fabrizio Poltronieri begin working together on creative AI. *(from a paper: Poltronieri & Vear, 2025)*
- **2018 onwards.** The Embodied Musicking Robots project, whose approach (AI that takes part in music-making through the body, not through notation) is the root of Solaris. *(from a paper: Vear, 2021, Frontiers in Robotics and AI)*
- **?** Proto-experiments. [DRAFT NOTE: Craig is adding these to the library.]

## 'Patabots (2019)

The project's first recordings were made under the name 'Patabots: *The Voight-Kampff Test* and *Seven Pleasures of Pris* (both 2019, on Bandcamp). *(Craig's view; observed in recordings)* Both titles point to Philip K. Dick's androids. The test that tells a machine from a human, and an android who wants to live, open a project that would ask whether a machine can take part in music as a partner. [DRAFT NOTE: this reading of the titles is mine; confirm or cut.]

## Stage 1: *Tree Mountains*

A trio of AI piano, AI bass and AI drums/TR-909, with Craig as "a single human-in-the-loop on drums". *(Bandcamp)* The AI musicians were trained on the Embodied Musicking Dataset, recorded with professional musicians during the first 2020 COVID lockdown. It captured how players move and respond, not only the notes they play. *(from a paper: Vear, Poltronieri et al., EvoMUSART)* [DRAFT NOTE: confirm which dataset trained stage 1. *Crafting Artificial Musicians* mentions jazz pianists recorded over two years.] The ensemble has been performing "since 2019 in various guises". *(from a paper: Vear & Poltronieri, Crafting Artificial Musicians)*

Recordings on Bandcamp include the studio album *Tree Mountains*, demos (2024), and live sets at AIMC in Oxford (September 2024), Stallet in Stockholm (December 2024), Monash Music and SensiLab in Victoria, Australia, Oxford University, and The Bell in Beeston, Nottingham. Codebase: `AI_jazz_trio`. [DRAFT NOTE: studio album date?]

## Stage 2: *Extensors*

A departure into machine jazz. It was not punk rock, but it applied the essence of punk: breaking rules. The AI quartet played guitar, bass and piano, and the drums and 909 were engineered as an extension of the human drummer. *(Craig's view)* Codebase: `solaris2`, with the graphics applications `backstage_sdl2` and `dune-main`. The *Ambleside_demos* on Bandcamp come from its development phase. The album *Extensors* has been recorded and is waiting to be mixed. *(Craig's view)*

A 2025 paper describes this stage as a creative-AI ensemble with a digital score, perceived by human musicians as "a competent improviser". Its first author, Fabrizio Poltronieri, argues that it is close to a sentient system. That claim is the co-author's. Craig is less convinced, and the project treats it as a question to test, not a result. *(from a paper: Poltronieri & Vear, 2025; Craig's view)* [DRAFT NOTE: recording dates?]

## Stage 3: in development (from November 2026)

Craig's statement of stage 3: it "brings an AI closer to being a listener than has previously been possible, so enhancing the AI's perceptual experience is the focus for both engineering and philosophy." *(Craig's view)* The networks will also drive sound synthesis, moving beyond static samples, and the strict rhythmic loop will loosen.

- **November 2026.** An interview with an AI host about musicking and AI experience proposes a "listener" for Solaris. The `solaris2` code is cloned to `solaris3`. A graphic score, **Giese**, is designed to make the AI's moment-to-moment activity visible to the human players. *(tested in code)*
- **December 2026.** Listening modules are built, including an attending listener that forecasts what it will hear and registers its own surprise. Giese learns to draw it. The listener is declared a prototype for understanding, not a part of Solaris (18 December). *(tested in code; Craig's view)*
- **14 December 2026.** The **L Matrix corpus** is founded: a longitudinal record of the thinking between Craig and AI collaborators, so that no session starts from zero. The posts on this site are drawn from it.

## Credits

Craig Vear: concept, engineering, drums. Fabrizio Poltronieri: co-author of the Solaris papers. Jonathan Eato: producer. The musicians of the Embodied Musicking Dataset. AI collaborators including Claude, ChatGPT and the interview host. [DRAFT NOTE: full credits per album?]
