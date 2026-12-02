# Group 5 Script: CI for a Mean, σ Unknown (t)

**Team:** Swayam, Lakshya, Hargun. About 5 minutes in total.
**Link:** https://about.swaybiz.in/stats-group5-ci-t/ (press **F** for fullscreen, then **→** to move step by step)

---

## Every term and number (learn this first)

| Term | What it means | Our number |
|---|---|---|
| **μ (mu)** | True average of ALL customers. What we are trying to estimate | Unknown |
| **σ (sigma)** | Spread (SD) of ALL customers | **Unknown** (that's why we use t) |
| **n** | Sample size, how many customers we asked | **12** |
| **x̄ (x-bar)** | Sample mean, the average of our 12. Centre of the CI | **₹1,500** |
| **s** | Sample standard deviation, used in place of σ | **₹300** |
| **Sample data** | The 12 spends shown on slide 1 | 1,000; 1,150; 1,150; 1,300; 1,500; 1,500; 1,550; 1,550; 1,700; 1,800; 1,900; 1,900 |
| **Confidence level** | How sure the method is | **95%** |
| **α (alpha)** | 1 − confidence level | **0.05** |
| **α/2** | Area in each tail | **0.025** |
| **df** | Degrees of freedom = n − 1 | **11** |
| **t-distribution** | Bell curve like z but with fatter tails; depends on df; becomes z as n grows | |
| **t\*** | Critical t-value, the safety multiplier, t(0.025, 11) | **2.201** |
| **z\*** | Critical z-value for 95% (only when σ is known) | **1.96** |
| **√n** | Square root of 12 | **3.464** |
| **SE** | Standard error = s / √n, how much x̄ wobbles | 300 ÷ 3.464 = **86.60** |
| **ME** | Margin of error = t\* × SE | 2.201 × 86.60 = **190.61** |
| **LCL** | Lower limit = x̄ − ME | **₹1,309.39** |
| **UCL** | Upper limit = x̄ + ME | **₹1,690.61** |
| **95% CI** | x̄ ± ME | **(₹1,309.39, ₹1,690.61)** |
| **CI width** | 2 × ME | **₹381.22** |
| **Wrong z-CI** | 1,500 ± 1.96 × 86.60 = 1,500 ± 169.74 | **(₹1,330.26, ₹1,669.74)**, width ₹339.48 |
| **Real confidence of z-CI** | With df = 11, the z interval only covers | **92.4%** (not 95%) |
| **Excel t\*** | `=T.INV.2T(0.05, 11)` | **2.201** |
| **Excel ME** | `=CONFIDENCE.T(0.05, 300, 12)` | **190.61** |
| **t\* for other n** | n = 3 / 12 / 100 | **4.303 / 2.201 / 1.984** (gets closer to 1.96) |
| **90% CI** | t\* = 1.796, ME = 155.53 | **(₹1,344.47, ₹1,655.53)**, narrower |
| **99% CI** | t\* = 3.106, ME = 268.97 | **(₹1,231.03, ₹1,768.97)**, wider |
| **Simulation (slide 3)** | 1,000 samples of 12, true μ = ₹1,500 | t caught μ **950/1000 = 95.0%**; z only **923/1000 = 92.3%** |

---

## SWAYAM: Intro + Slide 1, Concept (about 1.5 min)

> Good morning. We are Group 5, and our topic is the **confidence interval for a mean when σ is unknown**.
>
> Instead of plain slides, we built an **interactive, animated presentation**. Every step builds on screen, and it can even narrate itself.

**[→ press]** *(the 12 dots fly out of the crowd)*

> Say a store wants the average monthly spend of **all** its customers. That's μ. We can't ask everyone, so we take a sample of **12 customers**. Their average is **₹1,500** and their standard deviation is **₹300**. But σ, the spread of the whole population, is unknown.

**[→]** *(the t curve draws)*

> When σ is unknown, we use the **t-distribution** instead of z. The blue t curve has **fatter tails**, because guessing the spread from only 12 people adds uncertainty.

**[→]** *(the formula appears)*

> The formula is **x̄ ± t* × s/√n**. x̄ is our centre, s/√n is the standard error, and t* is the safety multiplier from the t-table with **n − 1** degrees of freedom.

**[→]** *(the slider moves by itself)*

> Watch the slider. With 3 people, t* is 4.30. With 12 it's 2.20. With 100 it's 1.98, almost the same as z. **Smaller samples need a bigger multiplier.**

**[→]**

> So use t when σ is unknown, the sample is random, and the population is roughly normal. Lakshya will now solve our question.

---

## LAKSHYA: Slide 2, Worked example (about 1.5 min)

**[→ to slide 2]**

> Our question: 12 customers, average spend ₹1,500, s = ₹300. Find the **95% confidence interval**.

**[→ press once for each step]**

> **Step 1:** degrees of freedom = n − 1 = **11**.
> **Step 2:** in the t-table, row 11, column 0.025 gives t* = **2.201**. *(the table highlights it)*
> **Step 3:** standard error = 300 ÷ √12 = **86.60**.
> **Step 4:** margin of error = 2.201 × 86.60 = **190.61**. Excel's CONFIDENCE.T gives the same.
> **Step 5:** 1,500 ± 190.61, so the CI is **₹1,309 to ₹1,691**. *(the green bar stretches on the number line)*

**[→]** *(the red dashed bar appears)*

> If we had wrongly used z = 1.96, we'd get ₹1,330 to ₹1,670. It looks tighter, but it is **too narrow**. It's really only about **92% confident**, not 95%.

**[→]**

> **Business conclusion:** we're 95% confident the average customer spends ₹1,309 to ₹1,691 a month, so the store should plan prices and offers around ₹1,500.
>
> And it's interactive: with this **What If** button *(click it, move n)*, any number changes live. Hargun will show the exam tip.

---

## HARGUN: Slide 3, Exam tip + proof (about 1.5 min)

**[→ to slide 3]**

> The most common exam mistake is seeing "95%" and writing **1.96** automatically. That is the z-value, and it's only correct when σ is known.

**[→]** *(the flowchart arrows draw)*

> So always ask one question first: **do I know σ?** If yes, use z. If no, like in our case, use **t with n − 1 degrees of freedom**.

**[→]**

> Two more traps: degrees of freedom is **n − 1, not n**, and standard error is **s/√n, not s/n**.

**[→]** *(the simulation runs)*

> Here's the proof. The computer takes samples of 12 from a population where the true average is ₹1,500. It builds both intervals each time. Red lines are intervals that **missed**.

**[→]** *(it runs 1,000 samples)*

> After 1,000 samples, the **t intervals catch the true mean 95% of the time**, exactly as promised. The **z intervals only catch it 92%** of the time. That is what goes wrong with z.
>
> Thank you. We're happy to take questions.

---

## Q&A cheat sheet (anyone can be asked; press **Q** on the deck for flip cards)

| If the teacher asks | Say |
|---|---|
| Why t, not z? | σ is unknown. s from 12 people adds uncertainty, and t's fatter tails cover it. |
| Why n − 1? | One degree of freedom is used up estimating x̄. 12 − 1 = 11. |
| What goes wrong with z? | (₹1,330, ₹1,670) is too narrow, only about 92% confident. |
| What if n gets bigger? | t* shrinks toward 1.96. A large sample makes t ≈ z. |
| What does 95% mean? | If we repeated this many times, 95% of the intervals would contain the true μ. |
| Assumptions? | Random sample, population roughly normal (n = 12 < 30), σ unknown. |
| 99% CI? | t* = 3.106, giving ₹1,231 to ₹1,769. Wider. |
| How to make it narrower? | Bigger sample, lower confidence, or less variability. |

**Key numbers:** df = 11 · t* = 2.201 · SE = 86.60 · ME = 190.61 · **CI = (₹1,309.39, ₹1,690.61)**
