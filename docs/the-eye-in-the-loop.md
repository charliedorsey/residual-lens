# The Eye in the Loop  
## A methods vignette on human vision, machine permutation, and subtractive mathematical research

> This is the research method behind [Residual Lens](../README.md). The tool in this repository is the
> instrument described in §2 — the viewer that maps a residual field onto opponent visual channels.
> Read this first if you want to know *why* the viewer is built the way it is.
>
> Prior art for the mathematics referenced below — Lemke Oliver–Soundararajan, Hardy–Littlewood,
> Cramér–Granville, and the rest — is in [Works cited](../CITATIONS.md).

### Abstract

This note describes a research loop that emerged while studying higher-order structure in consecutive primes on residue wheels. The mathematical result is not the main subject. The method is.

The loop alternates between two very different instruments. A human eye is shown a carefully constructed residual field and asked to report geometry in ordinary language: points, bands, islands, lattices, asymmetries, boundaries, repetitions. A machine then treats those descriptions not as explanations but as prompts for a large space of algebraic predicates, symmetries, coordinate changes, and hostile counterexamples. Candidate structure is tested quantitatively, generalized across deliberately chosen settings, and—if it survives—folded back into the scaffold and subtracted. The residual is then rendered again.

The essential move is recursive:

> **see → name → permute → discriminate → derive → subtract → look again**

Two features make the loop productive. First, the human is unusually good at noticing low-description-length geometry without knowing its algebraic name. Second, the machine is unusually good at turning an imprecise visual report into many exact candidate statements and killing most of them quickly. Neither instrument is trusted alone. The eye proposes structure; computation adjudicates it. When a proposed law survives, it is not celebrated as a pattern: it is demoted into the model.

A representative closure chain from the prime-residue study was:

> **eye phenomenon → hostile wheel → local factor → quantitative cross-wheel prediction → full Hardy–Littlewood absorption**

The surprising lesson was that visualization worked best not as a presentation layer after the mathematics, but as an active component of the mathematics itself.

---

## 1. The research object was a residual, not the data

The starting object was a tensor of consecutive-prime residue transitions. At order three, a cell records an observed triple

```math
(a,b,c),
```

or, in gap coordinates,

```math
d_1=b-a,\qquad d_2=c-b.
```

A first-order Markov model predicts the third state using only the second. Subtracting that prediction produces a connected residual:

```math
R_{\mathrm{data}}
=
T_{\mathrm{data}}
-
M_1(T_{\mathrm{data}}).
```

This residual was large, stable, and highly structured. It initially looked like a new higher-order object—informally, a “gas” sitting above the lower-order grammar.

The methodological decision was to **look at the residual directly** rather than immediately summarize it by scalar statistics.

That distinction matters. A scalar can tell us that a residual is large, reproducible, or low-rank. It cannot tell us that eighteen isolated points sit on a divisibility lattice, or that a field is organized primarily by equal-total-span diagonals, or that a feature which looks like a phase boundary is merely the edge of the support.

The eye does not prove any of those things. But it is very good at telling us which questions are worth making exact.

---

## 2. The human eye was used as a feature generator

The viewer mapped a two-dimensional residual field onto opponent visual channels: light/dark, red/green, and blue/yellow. Different derived dimensions—signed value, magnitude, gradient, support—could be assigned to those channels independently.

The human task was intentionally primitive:

- “There are regularly spaced black squares.”
- “The upper-left quadrant has complicated topology.”
- “I see eighteen dark points.”
- “Magnitude has about eleven light islands.”
- “Gradient picks out exactly eighteen points.”
- “The field seems cut in half along a diagonal.”

These are not mathematical claims. They are compressed observations.

That is the point.

A person looking at a field does not need to know whether the dark points are described by a greatest common divisor, a local Euler factor, an orbit under a symmetry group, or an aliasing artifact. The eye can notice the low-complexity object before the language for it exists.

The machine’s job begins only after the report.

---

## 3. The first rule: audit the instrument before theorizing about the picture

The loop immediately produced two examples of why visualization cannot be treated as ground truth.

### 3.1 The black-square lattice

The first viewer showed regularly spaced black holes across the residual. Visually they looked like crystal-clear structure.

They were real arithmetic geometry, but they were **not residual structure**.

Every black cell was exactly a mod-3 inadmissibility:

```math
\{0,d_1,d_1+d_2\}
```

occupied all three residue classes modulo $3$, so no translation could make all three positions prime.

The display had rendered unsupported cells as black. The eye quite reasonably interpreted the resulting lattice as signal.

The correction was not to ignore the observation. It was to **move that structure into the scaffold of the instrument**. The viewer was rebuilt so impossible cells were neutral in residual layers and the admissibility mask was displayed separately.

The lesson is methodological:

> When the eye reports a pattern, first ask whether the pattern belongs to the phenomenon, the coordinate system, the support, or the renderer.

A visual artifact can still encode true mathematics. It is simply true mathematics at the wrong layer.

### 3.2 The diagonal “phase boundary”

Later, after full three-point theory had been subtracted in physical gap coordinates, the field appeared sharply divided from northeast to southwest. One half contained rich texture; the other was uniform gray.

Again, the eye was accurately reporting the image.

Again, the first interpretation would have been wrong.

The line was exactly

```math
h_1+h_2=78,
```

the boundary of the finite-span experiment. The gray half contained no observations at all.

This established a second rule:

> **Support geometry must be made explicit before visual geometry is interpreted.**

These failures were useful. They did not discredit visual reasoning; they calibrated it.

---

## 4. From “eighteen dark points” to an exact arithmetic predicate

Once the support artifacts were removed, the eye reported something much more interesting:

> There are exactly eighteen dark points, scattered through the field. Gradient isolates the same eighteen points.

The machine then searched for algebraic descriptions of those coordinates.

The successful description was exact.

For wheel $W=210$, every one of the eighteen admissible dark cells satisfied

```math
\exists\,p\nmid W
\quad\text{such that}\quad
p\mid d_1
\quad\text{and}\quad
p\mid d_2.
```

In words:

> **the two legs share a prime factor that is outside the wheel.**

Inside the displayed window, the points decomposed by outside prime:

- $p=11$: 7 ordered cells,
- $p=13$: 7,
- $p=17$: 2,
- $p=19$: 2.

Total:

```math
7+7+2+2=18.
```

Under the symmetry $d_1\leftrightarrow d_2$, those eighteen ordered cells collapse to ten unordered orbits.

This is a useful example of how the human and machine roles differ. The eye’s approximate report—“about eleven magnitude islands”—was not penalized for being off by one. Its job was to locate a discrete phenomenon. The machine then replaced the visual count with the invariant statement: **18 ordered cells, 10 swap orbits, one exact divisibility predicate**.

---

## 5. Machine permutation meant trying many meanings of the same picture

A visual motif rarely comes with a unique algebraic interpretation.

A repeated grid could mean:

- divisibility of $d_1$,
- divisibility of $d_2$,
- divisibility of $d_1+d_2$,
- divisibility of $d_1-d_2$,
- a common factor $\gcd(d_1,d_2)$,
- a residue class modulo a missing prime,
- a symmetry orbit,
- a support effect,
- or a mixture of several of these.

This is where machine assistance was most useful. The machine can rapidly permute candidate coordinates and predicates against the entire field rather than selecting one attractive explanation.

A productive human report therefore has a particular form:

> “I see repeated punctures at roughly these coordinates.”

The machine reply should not be:

> “That looks like a gcd law.”

It should be:

> “Here are the competing exact predicates that could generate such a motif; here is which one selects exactly those cells; here are the nearest counterexamples.”

The distinction is important. Pattern recognition becomes research only when the candidate explanation is forced to survive alternatives.

---

## 6. Hostile examples were more valuable than additional confirmations

A second visual phenomenon involved total span

```math
s=d_1+d_2.
```

On the primorial wheel $210=2\cdot3\cdot5\cdot7$, positive span residuals began appearing when the largest prime factor of $s$ reached the smallest prime missing from the wheel, $11$.

A second primorial wheel appeared to shift the threshold in the expected way.

That was encouraging, but methodologically weak: on a primorial wheel, several candidate explanations move together.

Two hypotheses were still indistinguishable:

1. **threshold hypothesis:** the largest prime factor of $s$ is at least the smallest missing prime;
2. **outside-wheel hypothesis:** $s$ contains some prime factor not already included in the wheel.

The wheel

```math
2730=2\cdot3\cdot5\cdot7\cdot13
```

was chosen because it tears those hypotheses apart. Its smallest missing prime is $11$, but $13$ is already inside the wheel.

The span

```math
26=2\cdot13
```

therefore makes opposite predictions:

- threshold rule: positive, because $13\ge11$;
- outside-wheel rule: negative, because both prime factors are already in the wheel.

The measured residual was negative.

The same happened at spans $52$ and $78$.

This is the basic role of a **hostile permutation**:

> Do not ask for another world in which your preferred story remains true. Construct a world in which two plausible stories disagree.

The hostile wheel converted a descriptive regularity into a mechanism candidate.

---

## 7. The mechanism then became quantitative

The outside-wheel rule explained signs, but the residual magnitudes varied systematically with which outside prime was present.

That suggested replacing a binary feature with the local singular-series factor itself.

For an unsieved prime $p\nmid W$, when $p\mid s$, the two endpoints of the three-point configuration collide modulo $p$. The relevant local enhancement is

```math
\frac{p-2}{p-3}.
```

This led to the frozen score

```math
B_W(s)
=
\sum_{\substack{p\mid s\\p\nmid W}}
\log\frac{p-2}{p-3}.
```

The logarithm simply turns the product of local factors into a sum.

The same formula then predicted measured span-residual magnitude on three different wheels:

| wheel | Pearson $r$ | affine $R^2$ |
|---|---:|---:|
| 210 | 0.934 | 0.872 |
| 2310 | 0.956 | 0.914 |
| 2730 | 0.947 | 0.896 |

The progression matters:

> **visual threshold → hostile counterexample → outside-wheel rule → local Euler factor → quantitative cross-wheel prediction**

At each step the description became less phenomenological and more structural.

---

## 8. The eye also separated “where” from “how”

Another visual transformation was to average the connected field over equal values of

```math
s=d_1+d_2.
```

In a small-gap window, this same-sum component accounted for most of the visible squared energy.

Subtracting it produced a second field: configurations with the same endpoint displacement, but different decompositions into two consecutive gaps.

Conceptually this suggested a decomposition:

```math
\boxed{
\text{where did you end up?}
\;\oplus\;
\text{how did you get there?}
}
```

The first coordinate is the endpoint span $s$.

The second is the split $(d_1,d_2)$ conditional on $s$.

The eighteen dark points belonged to the second object. They occur where an outside prime divides both legs. In local singular-series language, this changes the collision pattern among the three locations.

This was not merely a poetic decomposition. It supplied coordinates in which the residual became easier to interrogate.

The important methodological principle is:

> A useful visualization does not merely reveal a pattern. It may reveal the **coordinate system in which the pattern has a short description**.

---

## 9. Discovery was completed only when the pattern disappeared

The final step was deliberately anticlimactic.

A literal finite-span three-point Hardy–Littlewood model was built for **consecutive** primes. Unlike a simple three-prime singular-series weight, it also enforced the absence of intervening primes.

For physical total span at most $78$, the comparison used more than three billion measured consecutive-prime triples.

The coefficient-one theoretical residual matched the observed connected residual with cosine approximately

```math
0.9999645.
```

Subtracting it removed about

```math
99.993\%
```

of the squared residual energy.

The fitted scale, if one was allowed, was essentially one:

```math
1.000046.
```

The span-sign phenomenon present in both data and theory collapsed to chance-like behavior after subtraction. The previously spectacular opposite/gap-swap symmetry likewise disappeared from the remainder.

This is the closure condition of the method:

> **Once a pattern is understood, it must stop being interesting.**

The explanation is folded into the scaffold and the field is recomputed.

If the same visual feature remains, the explanation was incomplete.

If it disappears, the model has earned ownership of it.

The purpose of the loop is not to accumulate laws. It is to continually reduce the unexplained object.

---

## 10. The residual is the research agenda

This suggests a general philosophy for computational mathematics.

Suppose the current scaffold is $S_k$, the data are $D$, and the residual is

```math
R_k=D-S_k.
```

The next research cycle is not primarily “find a pattern in $D$.”

It is:

1. render $R_k$ in coordinates where structure might be visible;
2. have a human report low-description-length geometry;
3. use computation to enumerate exact candidate invariants;
4. create adversarial or hostile cases that separate those candidates;
5. demand quantitative prediction on settings not used to formulate the law;
6. derive or connect the winning predicate to known mathematics where possible;
7. define $S_{k+1}=S_k+\widehat{R}_k$;
8. inspect $R_{k+1}=D-S_{k+1}$.

The scientific object is therefore not a fixed dataset.

It is a **sequence of increasingly honest residuals**.

---

## 11. Why human and machine errors complement each other

The loop works partly because its two participants fail differently.

### Human vision is excellent at

- Gestalt grouping;
- detecting repeated motifs;
- noticing local exceptions to a regular field;
- seeing approximate symmetry;
- recognizing that a coordinate transform has “straightened” a phenomenon;
- spotting objects before knowing what to call them.

### Human vision is bad at

- counting closely spaced islands exactly;
- distinguishing support masks from signal without explicit cues;
- assessing statistical significance at extreme contrast;
- searching a large space of arithmetic predicates;
- resisting a beautiful explanation once one is available.

### Machine analysis is excellent at

- exact counts;
- trying many candidate predicates;
- checking all cells rather than memorable ones;
- computing symmetry orbits;
- constructing discriminating examples;
- fitting and comparing frozen formulas across datasets;
- rerunning subtraction after the scaffold changes.

### Machine analysis is bad at

- deciding which of thousands of possible summaries is perceptually salient;
- knowing that a bizarre little configuration is worth naming;
- choosing a fruitful coordinate system without some clue;
- distinguishing an elegant but irrelevant statistic from a geometrically meaningful one when both score well.

The loop is powerful because each instrument is assigned the work it is comparatively good at.

---

## 12. A practical protocol

The method can be written as a compact research protocol.

### Stage A — Construct an honest residual

Never visualize raw data if a known scaffold can already be removed.

Keep the subtraction explicit.

### Stage B — Separate support from value

Unsupported, impossible, masked, or unobserved cells must not masquerade as extrema.

Render support separately.

### Stage C — Let the human describe, not explain

Preferred reports:

- “eighteen isolated dark points”;
- “a repeated lattice every ~22 units”;
- “an X-shaped symmetry”;
- “the center differs from the ends of equal-sum diagonals.”

Avoid requiring the human to guess the formula.

### Stage D — Permute exact candidate descriptions

Translate the report into testable predicates.

For a point field this may include:

```math
p\mid d_1,\quad
p\mid d_2,\quad
p\mid(d_1+d_2),\quad
p\mid(d_1-d_2),\quad
p\mid\gcd(d_1,d_2),
```

along with symmetry, orbit, support, and normalization hypotheses.

### Stage E — Design a hostile case

Find the smallest intervention for which plausible explanations predict different outcomes.

A hostile test is often worth more than ten confirmations.

### Stage F — Freeze the law before the next dataset

Once the formula is stated, do not tune it to the next wheel, range, or band.

Measure sign, magnitude, and failure modes.

### Stage G — Reinsert the law into the scaffold

The candidate law is not the final artifact.

Subtract it.

### Stage H — Ask whether the new residual reproduces

A high-contrast residual is not automatically signal.

Require split-half or disjoint-band reproduction and compare against a matched noise scale.

Then return to Stage B.

---

## 13. The crucial distinction: explanation versus ownership

The eye-derived endpoint/path decomposition remains useful even after full Hardy–Littlewood theory absorbs it.

There are two different questions:

1. **What compact mechanism lets a human understand the field?**
2. **What complete mathematical model owns the field quantitatively?**

The local-factor decomposition answers the first.

The full consecutive-prime HL3 calculation answers the second.

These need not be the same representation.

A complete model may be too entangled to teach from directly. A simple visual factorization may be incomplete but explanatory.

The research loop benefits from keeping both.

---

## 14. What this method is not

It is not “look at a heatmap until you see something.”

It is not machine-generated conjecture spam.

It is not post hoc regression against a catalog of arithmetic features.

And it is not an argument that visual pattern recognition constitutes proof.

The human visual pass is used only to **allocate search effort**.

Every visual claim is subsequently exposed to exact enumeration, hostile examples, cross-setting prediction, and renewed subtraction.

Likewise, machine-generated candidate formulas are not treated as discoveries merely because they correlate with the data. They must explain why the eye saw the geometry it saw and survive outside the setting that suggested them.

---

## 15. A compact example of the full loop

The sequence can be summarized almost mechanically.

### Observation

Human:

> “There are eighteen unusually dark points.”

### Enumeration

Machine asks whether those points are characterized by:

- fixed sum,
- fixed difference,
- shared divisor,
- divisibility by a missing wheel prime,
- symmetry orbit,
- support boundary,
- or another modular predicate.

### Exact identification

All eighteen satisfy:

```math
\exists p\nmid W:\quad p\mid d_1,\;p\mid d_2.
```

No other admissible cells in the window do.

### Mechanism

Those cells correspond to a distinct local three-point collision pattern modulo $p$.

### Generalization

A related endpoint collision produces a quantitative local factor depending on unsieved primes dividing total span.

### Hostile test

Use a non-primorial wheel where “large prime factor” and “prime outside the wheel” disagree.

The outside-wheel interpretation wins.

### Frozen prediction

The local-factor score predicts roughly 87–91% of span-residual variance on multiple wheels.

### Full theory

Exact consecutive-prime HL3 reproduces essentially the whole finite-span connected residual.

### Subtraction

The former structure disappears into the scaffold.

### New question

Does anything reproducible remain after HL3, or is the remaining field at the sampling floor?

That final question is categorically better than the one we began with.

---

## 16. Conclusion

The most useful collaboration in this work was not “human intuition plus machine calculation” in the abstract.

It was a specific division of labor.

The human eye acted as a **compressor of unexplained geometry**. It could look at a residual too large and structured to summarize conveniently and return a sentence:

> “There are eighteen dark points.”

The machine acted as a **permutation engine and adversary**. It converted that sentence into many exact statements, searched for the one whose extension matched every cell, built worlds where neighboring explanations disagreed, and tested the surviving law quantitatively.

Then the machine performed the move that matters most:

it subtracted the explanation.

The loop therefore has an unusual success criterion. A good discovery makes the next picture more boring.

The ideal sequence is:

```math
\boxed{
\text{eye phenomenon}
\rightarrow
\text{machine permutations}
\rightarrow
\text{hostile discrimination}
\rightarrow
\text{algebraic mechanism}
\rightarrow
\text{out-of-setting prediction}
\rightarrow
\text{scaffold update}
\rightarrow
\text{new residual}
}
```

In the consecutive-prime case, one particularly satisfying instance was:

> **eye phenomenon → hostile wheel → local factor → quantitative cross-wheel prediction → full HL3 absorption**

The eye did not prove the mathematics.

The machine did not decide what was worth seeing.

The useful unit of research was the **loop between them**.
