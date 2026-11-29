# ECDL subexponential speedup

Submit a **classical algorithm**, with a proof, that solves the elliptic-curve
discrete-logarithm problem (ECDL) on a **b-bit prime-order prime-field curve**
faster than the published baseline. The score is the **whole declared
running-time exponent**; lower is faster. The record to beat is the
subexponential-ECDL paper's `2^O(b/(log b)^(1/4))`.

## Problem and model

Fix a family, parametrized by the bit-length `b`:

- A prime `p` with `|p| = b` bits, and an elliptic curve `E/F_p` in short
  Weierstrass form `y^2 = x^3 + a x + b_6` whose group of points has **prime
  order** `r` (a fixed cofactor, as in the paper's extension, is allowed).
- A generator `P` of the group and a target `Q = [xi] P`.

The task is to recover the scalar `xi`, as a function of `b`. Everything is
measured **asymptotically in `b`**; this challenge is about how the running time
*scales*, not about any single curve.

**Classical only.** Algorithms may use only classical computation. Quantum
algorithms are out of scope: Shor's algorithm already solves ECDL in polynomial
time on a quantum computer, so a quantum submission is both trivial and
meaningless here. A submission that uses any quantum step — period finding,
hidden-subgroup, amplitude amplification as the source of its speedup — is
invalid.

**What a solver submits** is an *algorithm and a proof*, not a runnable attack
and not a break of any specific curve. Nothing is executed against a concrete
instance; this is an asymptotic result, exactly like the paper.

## The baseline (the record to beat)

The baseline is the result of *A Subexponential Time Algorithm for Elliptic
Curve Discrete Logarithm* (Bochum / MPI-SP; `bochum-crypto/subexponential-ecdl`,
v0.2, 2026-10-29): a classical index-calculus algorithm using randomly **hashed
factor bases** and a **Boolean-tensor-contraction** solver, with expected
running time

```
    T0(b) = 2^O( b / (log b)^(1/4) ).
```

As an exponent this is `E0(b) = b / (log2 b)^(1/4)` — shape `p = 1`, `q = -1/4`.
It is *conditional* on an unverified external claim (that the exponential-time
hypothesis is false, via a subexponential Boolean-tensor-contraction algorithm),
and its hidden constant is unspecified. Both facts shape the rules below.

## What a submission declares

A submission declares its running time as an exact expression in `runtime.json`:

```
    T(b) = 2^E(b),   E(b) = c * b^p * (log2 b)^q * (log2 log2 b)^r
```

with exact reduced rationals `c > 0`, `p >= 0`, and `q, r` (which **may be
negative**), each as a `{"numerator": "...", "denominator": "..."}` pair. All
logarithms are base 2 and the expression is read only for sufficiently large
`b`. This is the same grammar CircuitBreaker uses for bounds, read here as a
running-time *upper* bound to be minimized.

Examples, for orientation (exponents only):

| `E(b)` | `p` | `q` | meaning |
|---|---:|---:|---|
| `b/2` | 1 | 0 | generic / Pollard rho `2^(b/2)` — **not** a speedup |
| `b/(log2 b)^(1/4)` | 1 | -1/4 | **the baseline** (the paper) |
| `b/log2 b` | 1 | -1 | improves the whole log factor |
| `b^(1-e)` | 1-e | 0 | polynomially below `b/polylog` |
| `b^(1/3)(log2 b)^(2/3)` | 1/3 | 2/3 | an index-calculus / NFS-like shape |
| `polylog(b)` | 0 | — | essentially a full break |

Anything asymptotically below the baseline is in scope: a smaller power of `b`, a
more negative power of `log b`, a different and smaller shape entirely. You are
**not** restricted to improving one parameter.

## Score — ranked by asymptotics, not by any fixed b

Algorithms are ordered by the **asymptotic growth of the exponent** `E(b)` as
`b -> infinity`. No value of `b` is ever substituted. For this grammar the
asymptotic order is the **lexicographic order of the growth key** `(p, q, r, c)`,
compared as **exact rationals**:

1. a **smaller power of `b`** (`p`) is faster, and dominates everything else;
2. at equal `p`, a **smaller power of `log2 b`** (`q`) is faster (the paper's
   `q = -1/4` beats `q = 0`);
3. at equal `p, q`, a **smaller power of `log2 log2 b`** (`r`);
4. at equal `p, q, r`, a **smaller coefficient** `c`.

So `2^(b/2)` (`p=1, q=0`) is slower than the paper (`p=1, q=-1/4`), which is
slower than `2^(b/log2 b)` (`p=1, q=-1`), which is slower than `2^O(b^(1/2))`
(`p=1/2`), and so on down toward polynomial time. **A bound that happens to be
numerically smaller at some particular `b` but whose growth order is larger — a
larger power of `b`, or the same power of `b` but a larger power of `log b` —
does not beat anything; eligibility and "beats the record" are decided by the
exact growth-order comparison, never at a finite `b`.**

**The single displayed number** is `runtime_growth_index` (**lower is faster**),
a monotone rendering of that order:

```
    g = p + 1e-3*u(q) + 1e-6*u(r) + 1e-9*u(log c),    u(x) = 1/2 + atan(x)/pi
```

so `g` is essentially the b-power `p`, refined by the sub-leading terms: the paper
sits at `g ~= 1.0004`, a `q`-improvement at `p=1` sits just below it, and any
`p < 1` breakthrough drops `g` toward `p`. The index is only a rendering; the
**exact rational key `(p, q, r, c)` is the authority**, and it — not the index —
decides eligibility and whether a submission beats the record (so any ties the
index rounds together are broken by the exact comparison).

The coefficient `c` is a **normalization / final tie-break**, **not a claimed
tight leading constant**. The claim you must establish is the growth shape
`T(b) = 2^O( b^p (log2 b)^q (log2 log2 b)^r )` under your stated assumptions;
declare `c = 1` if you prove only the shape. You *may* additionally prove an
explicit tight constant, and then declare it. Because the paper's hidden constant
is unspecified, a result with the same shape as a prior record that only lowers
the constant is not, by itself, an improvement; it counts only if it is
unconditional (or otherwise genuinely stronger), at the organizers' discretion.

## What does not count

- A **quantum** algorithm, or any speedup whose source is a quantum subroutine.
- A **concrete** attack on one named curve (P-256, secp256k1, …) with no
  asymptotic analysis — that is a different challenge (see Curve Smash). Here the
  deliverable is the scaling in `b`.
- A declared exponent the proof does not attain; a submission is **not** rescored
  down to what it proves. Declare the exponent you can prove.
- A result whose success probability is not proved (a heuristic with no analysis),
  or which is wrong on a non-negligible fraction of instances.
- A result that is **not faster than the baseline** `b/(log2 b)^(1/4)`.
- An **undisclosed or ill-defined assumption**. Assumptions are allowed, but every
  one must be stated; the analysis is then checked *given* the assumptions.
- A result for composite order, a non-prime field, a different group (GT, a
  pairing target), or a powers-assisted setting — this track is plain ECDL on a
  prime-order prime-field curve.

## Submission and review

Edit only files under `submission/`:

- `runtime.json`: the declared exponent `(c, p, q, r)` and the `runtime_gate`
  inputs.
- `submission.json`: the claim, the `runtime_gate` check carrying the declared
  exponent, and any declared experiments.
- `proof.md`: the algorithm; a proof that it is classical, correct, and succeeds
  with the stated probability; the running-time analysis establishing `E(b)`;
  and an explicit statement of every assumption used.

Limits: 128 files, 262,144 bytes per file, 1,048,576 bytes total. Run
`llm-verifier check --root .` before submitting.

Review has three stages. First, the protected checker `runtime_gate` validates the
declared exponent's grammar and that it is no slower than the baseline at the
reference scale, and binds the score to it. Second, an LLM reviewer applies
**exploratory acceptance** (`exploratory-v1`, the same standard as Curve Smash):
`valid` means *plausible, not refuted* — a concrete classical algorithm with
relevant supporting analysis for the declared running time and success probability,
with every stated assumption assessed in its claimed regime — **not** a formal
proof certificate. Well-supported conditional results and heuristics can qualify;
an unsupported heuristic or an underspecified claim does not. Third,
**promotion is by hand** — that is the rigorous gate:
the hosted evaluator cannot run code and cannot verify an external unproven claim
(such as the tensor-contraction manuscript), so it checks the reduction and
analysis *given the assumptions*; the organizers run the full check before a result
is promoted. The reviewer's judgment is an assessment of the submitted argument,
not an independent confirmation of any cited external result.
