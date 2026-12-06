# Verified bounded result: universal comparison cardinality for entire functions

**Recorded:** 2026-12-06 (UTC date; this is a retrospective evidence record, not a scheduled hourly attempt).  
**Status:** SOLVED — INDEPENDENTLY VERIFIED (the explicitly defined cardinal extension only). Historical priority and journal review pending.

## Exact target

For each transcendental entire \(f:\mathbb C\to\mathbb C\), define
\(M_f(r)=\max_{|z|=r}|f(z)|\). A family \(\mathcal F\) of divergent
real-valued comparisons is universal when for each \(f\) some member
\(\Phi\in\mathcal F\) and some continuous escaping path \(\gamma\) give

\[
|f(\gamma(t))|/\Phi(M_f(|\gamma(t)|))\longrightarrow+\infty.
\]

The exact minimum size of such a family equals the dominating number
\(\mathfrak d\). This is a bounded mathematical result related to
Erdős 514(iii), not a claim that the historical question was newly solved.
The historical negative answer follows from Hayman's 1960 work.

## Verified results

- An entire algebraically transcendental function can realize an arbitrary eventual discrete radial envelope, have maximum modulus tending to infinity, and have finite-order growth on every escaping path on which its modulus diverges.
- The minimum universal comparison cardinal equals \(\mathfrak d\).
- For each family of size strictly below \(\mathfrak d\), a single entire transcendental function defeats every member on every continuous escaping path, with literal filter lower limit zero.
- \(\aleph_0<\mathfrak d\le2^{\aleph_0}\), hence the same bounds for the minimum.

## Proof mechanism and research history

A classical escaping path permits an adaptive slow comparison. A dominating family of natural-number sequences produces a fixed menu of step comparisons which eventually lie below a constant multiple of such an adaptive comparison.

Conversely, for a menu smaller than \(\mathfrak d\), encode each comparison by the integer thresholds at which it reaches \(\exp(n^n)\). Non-domination yields one sequence exceeding every member's thresholds infinitely often. Construct an entire function whose radial envelope exceeds that sequence but whose asymptotic paths to infinity have finite-order growth. Crossing good radii yields arbitrarily small ratios. Eventual positivity of the denominator yields lower limit zero.

The original proof development used Hayman's existence property as an explicit hypothesis. A direct Laplace-integral construction then removed it: choose finite-order entire spikes with arbitrarily large peaks in disjoint narrow sectors and summably small exterior and compact-disk errors. The globally entire sum has the desired envelope and path confinement. No analytic existence axiom remains. The underlying special function is a classical Fox–Wright specialization, not a newly invented function.

A prior independent replay failed because the exported challenge and solution statement did not match, despite successful Lean compilation. PR #12 uses common proof-free proposition definitions, includes those definitions among the comparison targets, and successfully replays the four public declarations. This failure and correction are part of the evidence record; a source-only scan or ordinary successful build was not treated as independent replay.

## Reproduce

Canonical verified source:
[b59c5840beb744b0e6587c689b7c4b2c4638c13aa602e6aea2fbf1043672fa72](https://github.com/Svyable/erdos-514/tree/b59c5840beb744b0e6587c689b7c4b2c4638c13aa602e6aea2fbf1043672fa72).
Use its pinned Lean/Mathlib toolchain and follow its README for Comparator prerequisites.

    git clone https://github.com/Svyable/erdos-514.git
    cd erdos-514
    git checkout b59c5840beb744b0e6587c689b7c4b2c4638c13aa602e6aea2fbf1043672fa72
    lake exe cache get
    lake build Erdos514.SmallMenu CardinalSolution
    lake env lean research/LaplaceAudit.lean
    lake env lean research/SmallMenuAudit.lean
    lake env lean research/CardinalPublicationAudit.lean
    bash scripts/verify-comparator.sh comparator-cardinal.json

These commands reproduce the external repository checks; they were not rerun in this archive.

Evidence:
- [PR #11](https://github.com/Svyable/erdos-514/pull/11) merged the unconditional analytic construction and Claude's SmallMenu strengthening.
- [PR #12](https://github.com/Svyable/erdos-514/pull/12) passed all nine workflows and merged.
- [Cardinal independent replay](https://github.com/Svyable/erdos-514/actions/runs/47647820285): con-ron, NanoDa, Lean default kernel accepted.
- [Public axiom audit](https://github.com/Svyable/erdos-514/actions/runs/47647820349): propext, Classical.choice, Quot.sound only.
- [Earlier failed replay](https://github.com/Svyable/erdos-514/actions/runs/47646822864): statement mismatch; superseded by successful replay.

## Priority, sources and limitations

- [Erdős 514](https://www.erdosproblems.com/514).
- W. K. Hayman (1960), *On the growth of integral functions on asymptotic paths*, [publisher record](https://www.informaticsjournals.co.in/index.php/jims/article/view/16910); [Hayman–Lingham Problem 2.6](https://arxiv.org/abs/1809.07200).
- [Yuta Oriike's revised note](https://github.com/yuta0x89/ErdosProblems/blob/main/notes/514/erdos_514_third_question_forum_note_revised.tex), including the Hayman priority correction.
- [Blass, Combinatorial Cardinal Characteristics of the Continuum](https://doi.org/10.1007/978-1-4020-5764-9_7).
- [Dated AI-assisted priority and referee review](https://github.com/Svyable/erdos-514/blob/9d8041c292b9c78a4f7c99fdd237676ef04edcc8b7801b16c57151b5e4443cf7/research/PriorityRefereeReview.md).

A targeted search did not locate the exact cardinal classification, but it did locate the classical analytic antecedents. The original Hayman paper was not directly accessible; exhaustive MathSciNet/zbMATH searches and independent human review remain necessary. The project credits imported part-(i) proof work by HongJin HE, and AI collaboration with ChatGPT and Claude. No registry acceptance, institutional endorsement or priority claim is made. The path-length part (ii) is outside this result.

**Next steps:** prepare a short cardinal-first paper citing the classical theorems, retain the direct formal construction as an alternative proof, and solicit independent specialist review of both priority and presentation. Do not reopen the already verified equality merely because its novelty has not been established.
