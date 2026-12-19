---
title: "The Embodied Musicking Dataset: questionable data, transformative music (2020–2024)"
date: 2026-12-19
period: "2020"
order: 600
published: false   # set to true once Craig approves
threads: [T0 lineage and practice, T4 dataset v2]
corpus_sources: ["Vear et al. 2024, Building an Embodied Musicking Dataset for co-creative music-making (EvoMUSART)", P-23, Q-05]
---

In the first COVID lockdown of 2020, ten professional jazz pianists, five in the UK and five around New Haven, Connecticut, each improvised on the same tune while sensors recorded their bodies. The result was the **Embodied Musicking Dataset**. Every Solaris AI musician since has been trained on it. *(from a paper: Vear et al. 2024)*

## What was recorded

The aim was to capture "the multi-dimensional inter-relationships of Embodied Musicking", not the notes. To keep ten different players comparable, the team fixed everything else. *(from a paper: Vear et al. 2024)*

- **One instrument and one tune.** Upright piano, playing Irving Berlin's "How Deep is the Ocean", chosen with pianists because it is well known and rich enough to improvise on again and again.
- **One backing.** A bassist recorded two versions as if in a piano–bass duet: five choruses, head, three choruses of improvisation, head again. This track was the clock that bound every recording together.
- **Three layers of data.** The music (piano audio, backing track, video of the hands). The body (four-channel EEG from a BrainBit headband, skin conductance from a BITalino board, twelve skeleton points from an Intel RealSense camera). And flow: after each take the pianist listened back and marked, on a slider, how deep in the flow they had been. That rating was the label.
- **One app.** A custom Python program, *Blue Haze*, logged everything at ten readings a second into a database.

Each pianist recorded three to five takes and chose their best for the dataset. So, as the paper notes, it holds no data of a poor or lacklustre performance. The data are held by the University of Nottingham's research data repository.

## Two tests, two verdicts

The 2024 paper tested the dataset in two ways and got opposite answers. *(from a paper: Vear et al. 2024)*

1. **Data science** found "very little evidence of correlation or causation". There were hints that flow shows in the body, but no clear patterns. The authors "would even admit that, from this perspective, it is questionable". They name the reasons: EEG at ten readings a second shows little, skin conductance was not standardised, and the musicians labelled their own takes.
2. **Practice** was the opposite. Trained on the dataset, the AI in the inclusive-music project Jess+ "transformed musicianship and creativity because the humans trusted, recognised and enjoyed the sensation of the AI".

The paper ends with a question rather than a result: "what is really going on here?" One of its guesses is that "the AI-stack operated as a poetic random-number generator".

## What carries forward

*(argued: a reading by the T5 thread, for Craig to confirm or correct)*

- **"A poetic random-number generator"** is now a position in the corpus: perhaps what the networks give Solaris is not knowledge of jazz but a stream with a human body's shape. Whether that is a weakness or the point is still open.
- **The data-science verdict is a design brief.** A second dataset is being designed with every one of the named weaknesses in mind: faster sensors, a shared clock across all streams, labelling by more than the player, and duets and trios instead of soloists, so that the relationships themselves are recorded.
- **Musicking first.** The test that counted was the one inside the music. Solaris has kept that order of evidence ever since.

---
*Source: C. Vear, F. Poltronieri, B. DiDonato, Y. Zhang, J. Benerradi et al. (2024), "Building an Embodied Musicking Dataset for co-creative music-making", EvoMUSART 2024.*
