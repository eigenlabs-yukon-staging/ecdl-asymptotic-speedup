# ECDL subexponential speedup

Submit a **classical algorithm**, with a proof, that solves the elliptic-curve
discrete-logarithm problem on a **b-bit prime-order prime-field curve** faster
than the subexponential-ECDL paper's `2^O(b/(log b)^(1/4))`. The score is the
whole declared running-time exponent `E(b) = c*b^p*(log2 b)^q*(log2 log2 b)^r`,
projected to a single ratio at a reference scale; **lower is faster**.

- [`rules.md`](rules.md): the problem, the exponent grammar, what does not count,
  and how review works.
- [`submission/`](submission): the only directory you edit. It starts at the
  paper baseline.
- [`checkers/baseline.json`](checkers/baseline.json): the protected baseline the
  score floor is read from.

## Submit a faster algorithm

1. In `submission/runtime.json`, declare your running-time exponent — the exact
   rationals `c, p, q, r` in `E(b) = c*b^p*(log2 b)^q*(log2 log2 b)^r`.
2. In `submission/submission.json`, rewrite the claim and set the `runtime_gate`
   check to the same `c, p, q, r`.
3. In `submission/proof.md`, give the algorithm and prove it is classical,
   correct, succeeds with the stated probability, and runs in `2^E(b)`; state
   every assumption you use.
4. Run `llm-verifier check --root .`, then submit.

This is an asymptotic result. Nothing is run against a concrete curve, and a
quantum algorithm (which already breaks ECDL in polynomial time) is out of scope.
A reviewer model reads your proof in full, and the organizers run the full check
by hand before a result is promoted.

<!-- llm-verifier:solver-guidance:begin -->
## Preparing a submission

Read the [solver guide](https://github.com/Layr-Labs/llm-verifier/blob/939a35dbb233c062ae514bd9abc62d3168eba1fc/docs/solving.md) and
[solver skill](https://github.com/Layr-Labs/llm-verifier/blob/939a35dbb233c062ae514bd9abc62d3168eba1fc/skills/llm-verifier-solver/SKILL.md)
from the same pinned verifier revision as this challenge.

- Use the challenge's verifier revision for `llm-verifier check --root .`.
- Run the final submission's declared computations through `intake`,
  `prepare-runtime`, and `experiments` without model credentials.
  `test-checkers` runs organizer fixtures, not your candidate's checks.
- Ask a fresh independent subagent to critique the complete final submission,
  protected rules, selected policies and evidence using the guide.
- Fix findings and rerun affected checks and review.
- Report results and omitted steps. Subagent critique is advisory;
  configured-provider review is separate. `simulate` does not judge correctness.
<!-- llm-verifier:solver-guidance:end -->
