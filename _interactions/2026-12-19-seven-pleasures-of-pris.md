---
title: "Seven Pleasures of Pris: the first thought-trains (2019)"
date: 2026-12-19
period: "2019"
order: 500
published: false   # set to true once Craig approves
threads: [T0 lineage and practice, T1 phenomenology module]
corpus_sources: ["github.com/craigvear/Seven_Pleasures_of_Pris", "master §3.7", P-07, K-08]
---

On 2 December 2019, under the name 'Patabots, Craig Vear released *Seven Pleasures of Pris*: an album by two improvising AI robots. It is the first recording in Solaris's line, and its code is public. *(tested in code: [Seven_Pleasures_of_Pris](https://github.com/craigvear/Seven_Pleasures_of_Pris), MIT licence; Craig's view)*

## Two robots, one duet

The duo was "modelled on ev2: an improvising drum and sax duet (Craig Vear and Jonathon Eato)". Jonathan Eato, now Solaris's producer, lent recordings of his soprano saxophone as source material. On the album one bot, in the centre, plays from soprano-sax samples, and the other, in wide stereo, plays percussion. Each bot ran its own copy of the AI in Max/MSP on a laptop. That laptop sent wheel commands over OSC to a small GoPiGo robot on a Raspberry Pi, so the robots physically moved as they played. Each listened to the other: "a cross matrix will need to be constructed with the sound from one laptop becoming the input for the other, and vice versa." *(tested in code: README and patches)*

The README is direct about what they did: "Each AI-Bot is controlled by its own AI and is working without any human intervention. They are listening to each other and co-creating, and crucially doing something in the music that is beyond mimicry or behavioural response." *(tested in code: README)*

## Three kinds of learning, one affect module

Each bot combined three sources:

1. a bank of multi-layer perceptron neural networks, standing for "learnt instinctual response";
2. queries into a dataset of a human musician improvising with the robots, standing for "performance technique";
3. a short-term audio memory, standing for "thematic musical material".

The dataset's features were "ID, kinect_limb, x, y, z, audio_freq, audio_amp": body tracking of the musician's head, hands and body, paired with sound. These streams were "controlled by an affect module that responds to the dynamics of the live improvisation and manipulates a gate system that recombines these streams into a final data flow." *(tested in code: README)*

The README lists what the system is for, in the first person:

> 1) listening
> 2) having my own train-of-thought
> 3) being surprised and maybe doing something with that
> 4) being surprising

## What carries forward

*(argued: a reading by the T5 thread, for Craig to confirm or correct)*

This README is the earliest written trace of Solaris's architecture.

- **Thought-trains.** Several parallel streams (networks, dataset, memory), with a gate choosing between them, is the structure Solaris still runs at ten frames a second. The corpus's charter credits the idea to David Gelernter's *The Muse in the Machine* (1994), and the 2019 README already speaks of "my own train-of-thought". Craig first met Gelernter's ideas during his PhD (2008–2011), so the thought-train concept was already a decade old by the time it reached code here. *(Craig's view)*
- **Surprise.** "Being surprised and maybe doing something with that" is, seven years early, the question behind Solaris's attending listener and its SUSTAINED_SURPRISE measure. The charter's balance of "predictable, familiar, surprising and perplexing" starts here.
- **The body in the data.** Kinect limb positions paired with sound are the seed of the Embodied Musicking Dataset recorded a few months later, in March 2020.
- **The Turing test, refused.** "A 'Turing Test' of this approach to AI is only to be felt inside the musicking." This is Solaris's position still: the evidence that matters is inside the music.

---
*Source: [github.com/craigvear/Seven_Pleasures_of_Pris](https://github.com/craigvear/Seven_Pleasures_of_Pris), README and Max patches (2019–2020).*
