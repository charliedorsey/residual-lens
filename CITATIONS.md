# Works cited

References for the prime-residue material in this repository and for the method it
implements. Each entry says what it is cited *for*, so it is clear which ideas here
are prior art and which are not.

**Scope.** This list covers the wider prime-residue programme, of which this repository
publishes two pieces: the viewer itself, and [The Eye in the Loop](docs/the-eye-in-the-loop.md).
Several entries below are cited for work that programme contains but that is not
published here — the hidden-wheel sieve model, the forward filter over hidden congruence
coordinates, the predictive-darkness accounting, the deletion/Fubini calculus, and the
ordered gap-word contrast. Those citations are recorded now so that attribution is fixed
before the corresponding material appears, not because the material is in this
repository today.

---

## The phenomenon this repository visualizes

**Lemke Oliver, R. J., and Soundararajan, K.** (2016). Unexpected biases in the
distribution of consecutive primes. *Proceedings of the National Academy of Sciences*
113 (31), E4446–E4454. doi:10.1073/pnas.1605366113. arXiv:1603.03720.

> The origin of the consecutive-prime residue biases. The mod-30 transition matrix
> bundled with the viewer is a wheel-210-adjacent form of their observable. Their
> conjectural explanation, based on the Hardy–Littlewood conjectures, predicts that
> all patterns occur equally often in the limit, with slowly decaying secondary terms
> producing the observed bias. Any claim about structure in consecutive-prime residue
> sequences should be measured against this conjecture first.

**Hardy, G. H., and Littlewood, J. E.** (1923). Some problems of 'Partitio Numerorum';
III: On the expression of a number as a sum of primes. *Acta Mathematica* 44, 1–70.

> The k-tuple conjecture and the singular series 𝔖(H). Everything called "HL" in this
> repository's notes descends from here. (Some sources date this 1922; Acta Math. 44
> is standard.)

**Tao, T.** (2016). Biases between consecutive primes. *What's new* (blog), March 2016.
https://terrytao.wordpress.com/2016/03/14/biases-between-consecutive-primes/

> Accessible exposition of the LOS heuristic and its dependence on Hardy–Littlewood.

---

## The random model underlying the "hidden wheel" construction

**Granville, A.** (1995). Harald Cramér and the distribution of prime numbers.
*Scandinavian Actuarial Journal* 1995 (1), 12–28. doi:10.1080/03461238.1995.10413946.

> The refinement of Cramér's model in which integers divisible by small primes are
> discarded and the survivors retained independently with probability
> (Q/φ(Q))/log n. This is the same process as the "hidden wheel" / Bernoulli-thinned
> finite sieve used in these notes, and the fact that it reproduces Hardy–Littlewood
> tuple statistics for the sieved primes is due to Granville, not to this work.

**Cramér, H.** (1936). On the order of magnitude of the difference between consecutive
prime numbers. *Acta Arithmetica* 2, 23–46.

> The original probabilistic model of the primes.

**Banks, W., Ford, K., and Tao, T.** (2023). Large prime gaps and probabilistic models.
*Inventiones Mathematicae* 233 (3), 1471–1518. doi:10.1007/s00222-023-01199-0.
arXiv:1908.08613.

> Modern framework for sieve-based random models of the primes and their relation to
> the Hardy–Littlewood conjectures. The relevant setting for any question about
> joint x, y → ∞ limits of a growing-wheel model.

**Maier, H.** (1985). Primes in short intervals. *Michigan Mathematical Journal*
32 (2), 221–225.

> The proven obstruction: prime counts in short intervals deviate from naive random
> models. Cited whenever the limits of a Cramér/Granville-type model are at issue.

**Pintz, J.** (2007). Cramér vs. Cramér: on Cramér's probabilistic model for primes.
*Functiones et Approximatio Commentarii Mathematici* 37 (2), 361–376.

> Survey of where probabilistic prime models succeed and fail.

---

## Fluctuations, variance, and noise floors

**Montgomery, H. L., and Soundararajan, K.** (2004). Primes in short intervals.
*Communications in Mathematical Physics* 252 (1–3), 589–617.
doi:10.1007/s00220-004-1222-4.

> Conjectural variance of prime counts, which differs from what a Cramér-type model
> predicts. The correct reference point for any claim that a residual is or is not
> "just count noise."

**Gallagher, P. X.** (1976). On the distribution of primes in short intervals.
*Mathematika* 23 (1), 4–9.

> Poisson spacing of primes under a uniform form of Hardy–Littlewood; the baseline
> against which higher-moment deviations are measured.

**Rubinstein, M., and Sarnak, P.** (1994). Chebyshev's bias. *Experimental Mathematics*
3 (3), 173–197.

> The zero-driven component of prime residue biases — the part of the picture that no
> sieve-based model contains.

---

## Combinatorics appearing in the interaction constants

**Gross, O. A.** (1962). Preferential arrangements. *American Mathematical Monthly*
69 (1), 4–8.

**Comtet, L.** (1974). *Advanced Combinatorics: The Art of Finite and Infinite
Expansions*. Revised and enlarged edition. D. Reidel, Dordrecht.

> Ordered Bell (Fubini) numbers and polynomials, and the Stirling-number identities
> used in the deletion calculus.

---

## Latent-variable and information-theoretic machinery

**Rabiner, L. R.** (1989). A tutorial on hidden Markov models and selected applications
in speech recognition. *Proceedings of the IEEE* 77 (2), 257–286.

> Standard reference for the forward filter used to infer hidden congruence
> coordinates from an observed coarse residue sequence.

**Cover, T. M., and Thomas, J. A.** (2006). *Elements of Information Theory*, 2nd ed.
Wiley-Interscience, Hoboken, NJ.

> Conditional mutual information, the data-processing inequality, and KL identities
> used in the predictive-darkness accounting.

**Hinton, G. E.** (2002). Training products of experts by minimizing contrastive
divergence. *Neural Computation* 14 (8), 1771–1800.

> Product-of-experts / coefficient-one fusion of separately trained models.

**Yedidia, J. S., Freeman, W. T., and Weiss, Y.** (2005). Constructing free-energy
approximations and generalized belief propagation algorithms. *IEEE Transactions on
Information Theory* 51 (7), 2282–2312.

> Bethe approximation and its exactness conditions, used in the cross-wheel
> factorization analysis.

**Efron, B.** (1979). Bootstrap methods: another look at the jackknife.
*The Annals of Statistics* 7 (1), 1–26.

> Block-jackknife standard errors used in the replication tests.

---

## The method and the viewer

**Tukey, J. W.** (1977). *Exploratory Data Analysis*. Addison-Wesley, Reading, MA.

> The subtractive residual-inspection loop — look, fit, subtract, look again — of
> which the peel strip is a direct implementation.

**Hurvich, L. M., and Jameson, D.** (1957). An opponent-process theory of color vision.
*Psychological Review* 64 (6), 384–404.

> The three opponent channels the viewer maps data onto.

---

## Independent related work

**Murray, D. J.** (2026). *Prime-Residue Projection Tomography.* Unpublished
manuscript. <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6947578>

> Independent and, to the best of my knowledge, earlier treatment of hidden primorial
> state as an explanation for apparent memory in coarse prime-residue sequences,
> including train/test evaluation and scrambled-projection controls. Priority for that
> observation, and for the associated Markov/lumpability framing, belongs to this work.
> The ordered gap-word contrast used as an external test in the notes here was also
> selected by this analysis rather than by me.

---

## A note on attribution

The consecutive-prime residue bias is due to Lemke Oliver and Soundararajan; the
sieve-plus-thinning random model is due to Cramér and Granville; the identification of
hidden primorial state as the source of apparent memory has independent prior art in
Murray. What is not claimed as prior art — the Bayesian-filter formulation, the
per-prime factorization, the predictive-darkness accounting, the deletion/Fubini
calculus, and the viewer itself — should be read as building on the above rather than
replacing it.

Portions of the analysis and exposition in this repository were developed with the
assistance of large language models. All mathematical claims were checked
independently.
