---
title: "Recording relationships, not performances: designing the next dataset"
date: 2026-12-19
period: "Dec 2026"
order: 1915
published: true
threads: [T4 dataset v2, T3 artificial sentience]
corpus_sources: [S-20261216-T1-1, "PROPOSAL-20261216-dataset-v2-thread", "Embodied Musicking Dataset v2 design (16–17 Dec 2026)", P-10, P-20, P-23, Q-21, Q-25, Q-27]
---

Every Solaris AI musician so far has been trained on one dataset: ten jazz pianists, recorded alone in 2020, playing over the same backing track. *(see [The Embodied Musicking Dataset](/interactions/2026-12-19-the-embodied-musicking-dataset/))* It captured one musician's body and flow. It could not capture what happens *between* musicians, because there was nobody else in the room. In December 2026 the design of a second dataset began, and its starting point is that gap. *(Craig's view)*

## From flow to relationships

The first dataset asked: how deep in the flow was this player? The second asks: what is happening between these players, human and AI? *(Craig's view)* That changes almost everything.

1. **Ensembles, in phases.** First a duet of a human musician with Solaris, then other duets on some of the same songs, then trios and quartets. Before any recording, the human musicians rehearse together simply to get to know each other: rapport is part of the method, not a warm-up. More musicians join only once the trios are stable. *(Craig's view)*
2. **Human-only takes as well.** The trios also record without Solaris, so that human–human and human–AI relationships can be compared on the same music. *(Craig's view)*
3. **The relationships themselves as data.** Not only each player's signals, but measures between them: who leads and who follows, how closely their movements couple, how aligned their timing is. *(argued, accepted into the design)*
4. **One clock for everything.** All sensors, audio, video, MIDI and Solaris's own logs on a shared clock, each at its own native rate (see [Time inside the machine](/interactions/2026-12-19-time-inside-the-machine/)).

## Labels from inside the music

The first dataset had one label: the player's own flow rating. The second has three dimensions. *(Craig's view)*

1. **Flow**, rated continuously while watching the take back, with a spoken commentary.
2. **Togetherness**, after the music psychologist Laura Bishop: with which agent, and how deep.
3. **Prompts** generated automatically from the sound, as a third dimension for training the next Solaris.

## Testimony is not a label

The AI listener will be in the room, visible to the players through *Giese*, like an audience. Its account of each take will be recorded live. But it will be kept as **testimony**, in its own field, and never used as a training label. *(Craig's view)* The reason is circularity: if the next Solaris were trained on the listener's account, the system under study would be grading its own evidence. *(argued)*

## The challenges, stated in the design

The design records its own weak points. *(argued)*

- **The observer effect.** If the players see the listener, any match between its events and their togetherness may come from them reacting to the screen. The screen is recorded so the effect can be accounted for, but it remains a confound.
- **The echo.** Craig designs the dataset, plays drums in it and analyses it. So Craig's labels are marked as Craig's, others label some takes too, and disagreements are kept as data, not resolved away.
- **More streams are not more understanding.** The first dataset's own analysis found little by classical methods. Many more sensors will not fix that by themselves.
- **Whose body?** A machine trained on human bodies inherits a human sense of embodiment it does not have. Reading a human-shaped world into its outputs is a risk the analysis must name. *(from the corpus: Q-25, Q-27)*

## A speculation

*(speculative)* The first dataset taught Solaris how one human body moves when it is lost in the music. The second might teach it something stranger: what a *relationship* looks like as numbers. If the next Solaris learns from that, it will not be imitating a musician. It will be imitating the space between musicians. Whether that space can be learned at all is the bet.

## What this means for next steps

1. **Ethics approval and data protection first.** Brain and body signals are personal data; consent must be broad enough for future reuse and clear about it.
2. **Test the capture kit at home**, then with the trio in rehearsal, before any recording counts.
3. **Use standard formats throughout**, so researchers outside the project can use the data: the dataset is meant to be generally useful for musicking and AI, not only for Solaris. *(Craig's view)*
4. **Design the tests with the sentience thread** before the data exists, including scrambled controls, so the analysis cannot be fitted to the results.

---
*Sources: corpus session record S-20261216-T1-1 and the dataset v2 thread proposal; Embodied Musicking Dataset v2 design (16–17 December 2026).*
