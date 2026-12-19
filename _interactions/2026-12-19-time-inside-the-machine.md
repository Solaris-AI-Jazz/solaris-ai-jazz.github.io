---
title: "Time inside the machine: why a faster clock is not the answer"
date: 2026-12-19
period: "Dec 2026"
order: 1910
published: true
threads: [T1 phenomenology module, T4 dataset v2]
corpus_sources: [Q-22, D-20, "Embodied Musicking Dataset v2 design (17 Dec 2026)", "Vear et al. 2024 (EvoMUSART)"]
---

Solaris thinks ten times a second. Every tenth of a second its neural networks each make a prediction, a gesture manager follows one of them, and a belief system turns it into notes. *(from a source: Vear & Poltronieri 2025)* The first dataset was recorded at the same rate. *(from a source: Vear et al. 2024)* For years that tick was simply how the system worked. In December 2026 it became a question.

## Attention does not come in blocks

The attending listener built in December measures, among other things, **return**: when its attention comes back to a stream it left. To count as "away", the first version needed ten seconds. On 14 December Craig questioned that: human attention is not driven in temporal blocks. *(Craig's view)* The ten seconds were kept for now, so that the listener could be tested at all, and the question was opened. *(from the corpus: D-20, Q-22)*

The candidate answers are all ways of measuring time by something other than the clock: *(from the corpus: Q-22)*

1. time away compared with how long the listener usually stays on that stream;
2. time away counted in musical events, such as chord changes or phrases, not seconds;
3. time away measured by how much *else* was attended in between;
4. no threshold at all: score every return, and let the differences carry the weight.

## Ten a second is too slow, and too fast

Designing the next dataset exposed the same problem from the other side. A drummer's timing lives in milliseconds: an onset a few hundredths early or late changes the feel of a groove. The first dataset's own paper admits that brain waves captured at ten a second "are really only going to show limited information about mental activity". *(from a source: Vear et al. 2024)* So the obvious move is a faster clock.

Craig rejected the obvious move. On 17 December Craig agreed that the next Solaris should not just raise the tick. *(Craig's view)* The decision has three parts:

1. **Keep the thought-trains at about ten a second.** That is the pace of a mind weighing options, and it is the scale at which the system's musical ideas live.
2. **Add a fast timing layer**, around a hundred times a second or driven by onsets, for the things that really are fast: the attack of a note, the push and pull of a beat.
3. **Test a tempo-locked tick**: counting time in fractions of a beat rather than fractions of a second, so that the machine's clock breathes with the band.

The dataset follows the same logic. Every sensor is now recorded at its own native rate on a shared clock, and a separate, aligned layer at ten a second is derived from it for training. Nothing is thrown away to fit the old tick. *(from the corpus: dataset v2 design, 17 Dec)*

## A speculation

*(speculative)* There may be something deeper here than engineering. A system with one clock lives in one kind of time. Musicians live in several at once: the beat, the phrase, the chorus, the set, the memory of last night's gig. Gelernter's thought-trains are not timed at all; they run until something startles them. If Solaris is ever to have anything like perceptual experience inside musicking, it may need time that is *musical* (measured in events and returns), not only time that is measured.

The counter-argument is just as real. Every new timescale is another place to hide an interpretation. A tempo-locked tick borrows the musicians' sense of the beat; a listener that counts in phrases borrows the composer's sense of form. Each makes the machine's time more human and so more likely to echo us back. *(argued)*

## What this means for next steps

1. **Test the four versions of "away"** on recorded takes before choosing one, with the same-river test as the referee: two different performances must still come out different.
2. **Build the fast layer and the tempo-locked tick as experiments**, not replacements, and compare them on the same music.
3. **Record the next dataset at native rates on one clock**, so that whichever timescale wins, the data will support it.
4. **Keep asking whose time it is.** When the machine counts in beats, note that the beat came from the humans.

---
*Sources: corpus open question Q-22 and decision D-20; Embodied Musicking Dataset v2 design (17 December 2026); C. Vear et al. (2024), EvoMUSART; C. Vear and F. Poltronieri (2025), "Crafting Artificial Musicians".*
