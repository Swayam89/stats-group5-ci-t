# Group 5: CI for a Mean, σ Unknown (t)

**The question:** 12 customers have an average monthly spend of ₹1,500 with s = ₹300. Build a 95% CI. Explain why t is needed and what would go wrong if you used z.

**Answer:** 95% CI = **(₹1,309.39, ₹1,690.61)**

## How to run it

Open `Group5_CI_t_Presentation.html` in Chrome (no internet needed) and press **F** for fullscreen.

| Key | What it does |
|---|---|
| **P** | Auto-play: the deck animates and reads the script aloud by itself |
| **→ / Space** | Next animation step (when you present it yourself) |
| **←** | Go back one step |
| **C** | Show or hide the "SAY" caption bar (your script, on screen) |
| **V** | Voice on or off |
| **Q** | Q&A practice cards (likely teacher questions with answers) |
| **1 / 2 / 3** | Jump to a slide |

Interactive parts:
- **Slide 1:** drag the **n slider** under the curve. t* shrinks toward 1.96 as n grows.
- **Slide 2:** the **WHAT IF?** button (top right) changes n, s or confidence (90/95/99%) and recalculates every step live. Use it if the teacher asks "what if n were bigger?" Press *Reset to our question* afterwards.
- **Slide 3:** the **Run 100 / Run 1,000** buttons rerun the simulation.

For submission, use `Group5_CI_t_Slides.pdf` (the same 3 slides, fully built).

## Who says what (suggested split, about 5 minutes)

### Slide 1: Concept (Swayam)
1. We want the average monthly spend of all customers (μ), but we can't ask everyone.
2. We sample 12 customers: x̄ = ₹1,500, s = ₹300. σ for the whole population is **unknown**.
3. Estimating spread from only 12 people adds uncertainty, so we use **t**, which has fatter tails than z, giving a wider, honest interval.
4. Formula: **x̄ ± t(α/2, n−1) × s/√n**. x̄ is the centre, s/√n is the standard error, t* is the safety multiplier.
5. As n grows, t* shrinks toward z: n = 3 gives 4.303, n = 12 gives 2.201, n = 100 gives 1.984.
6. Use t when σ is unknown, the sample is random, and the population is roughly normal (or n is large).

### Slide 2: Worked example (Vritee)
1. df = n − 1 = **11**
2. t* = t(0.025, 11) = **2.201**. Excel: `=T.INV.2T(0.05,11)`
3. SE = 300/√12 = **86.60**
4. ME = 2.201 × 86.60 = **190.61**. Excel: `=CONFIDENCE.T(0.05,300,12)`
5. CI = 1,500 ± 190.61 = **(₹1,309.39, ₹1,690.61)**
6. With z by mistake: 1,500 ± 1.96 × 86.60 = (₹1,330.26, ₹1,669.74). That's too narrow: real confidence is only **92.4%**, not 95%.
7. **Business conclusion:** We are 95% confident the average customer spends ₹1,309 to ₹1,691 a month, so plan prices, stock and offers around ₹1,500, not ₹1,700+.

### Slide 3: Exam tip (Lakshya)
1. Common mistake: seeing "95%" and writing 1.96 automatically. 1.96 is z, valid only when σ is known.
2. Ask first: **Do I know σ?** Yes means z. No means t with df = n − 1.
3. Traps: df = n − 1 (not n); SE = s/√n (not s/n).
4. Simulation: across 1,000 samples, t intervals catch μ **95.0%** of the time and z intervals only **92.3%**. That is what goes wrong with z.

## Likely teacher questions (5 marks)

| Question | Answer |
|---|---|
| Why t, not z? | σ is unknown; s from 12 people adds uncertainty; t's fatter tails cover it. |
| Why df = n − 1? | One degree of freedom is used up estimating x̄ before computing s. 12 − 1 = 11. |
| What goes wrong with z? | (₹1,330, ₹1,670) is too narrow. Real confidence is ~92.4%, so we would be over-confident. |
| What happens as n increases? | t* → 1.96 (z). With large n, s estimates σ well. |
| Interpret the CI | If we repeated sampling many times, 95% of intervals built this way would contain μ. We are 95% confident μ is between ₹1,309 and ₹1,691. |
| Is it "95% chance μ is in the interval"? | Not exactly. μ is fixed; the 95% describes the method, not this one interval. |
| Assumptions? | Random, independent sample; population roughly normal (since n = 12 < 30); σ unknown. |
| 99% CI? | t* = 3.106, ME = 268.97, giving (₹1,231.03, ₹1,768.97). Wider. |
| 90% CI? | t* = 1.796, ME = 155.53, giving (₹1,344.47, ₹1,655.53). Narrower. |
| How to make it narrower? | Bigger n (costs money), lower confidence (more risk), less variability. |
