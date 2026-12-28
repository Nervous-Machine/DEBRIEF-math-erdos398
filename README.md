# DEBRIEF-math-erdos398

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed solutions of Erdős Problem #398 (the Brocard–Ramanujan problem: factorials one less than a square)**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 4. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

Are n = 4, 5 and 7 the only positive whole numbers for which n! + 1 is a perfect square? The three known cases are 25, 121 and 5041. Overholt showed in 1993 that a weak form of the abc conjecture gives finitely many solutions.

Source: https://www.erdosproblems.com/398 (posed: Brocard (1876) and Ramanujan (1913); listed by Erdős and Graham).

A third-party formalization of the problem statement exists: `FormalConjectures/ErdosProblems/398.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `6f7b94c7b22f95c9eade2123d2682c7cd32caf91`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claims

**Florent Tariolle**, using not stated in the repository's front page; the key inequality is from an unnamed OpenAI model, submitted 2026-12-18 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-18-000178.

For a solution with n at least 15 the two halves of the square root's neighbours multiply to n!/4. The argument applies OpenAI's spectral height inequality in two orientations and adds the bounds, which forces n below one million. Every remaining n from 8 up is then excluded by a certificate: a prime congruent to 3 modulo 4 for which n! + 1 is minus a square, checked inside Lean. The repository records a rebuild and statement comparison by a third-party site, described there as an AI-assisted review, and a registration with the Palomar registry. An earlier version relied on native_decide; the current one is reported not to.

Artifacts, pinned:

- an arXiv preprint: arXiv:2612.26449 "A Lean Proof of the Brocard–Ramanujan Conjecture" (published 2026-12, last revised 2026-12)
- a public repository: github.com/Tariolle/brocard-ramanujan at commit 6522ae7557925a0ee732793bb2fca1a327e5e451 (2026-12-22); no licence file; 13 Lean files; no lakefile at the root

**Alex Berish (Azerite Labs)**, using not stated in the part of the repository this register read, submitted 2026-12-18 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-18-000163.

An independent Lean development of the same answer, stated both as the set of n and as the list of pairs. By Tariolle's account it also applies the inequality in both orientations and uses a weight of period twelve to handle primes of small multiplicity.

Artifacts, pinned:

- a public repository: github.com/alex-berish/maths at commit 514b4ccfcf7a3cea4a4215e80eda21f92a1e76de (2026-12-27); no licence file; 907 Lean files; no lakefile at the root

Status on the problem page as of 2026-12-28: listed as falsifiable, with a Lean formalisation recorded; not marked accepted by the site.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.
4. **The claim depends on an unrefereed height inequality from OpenAI's December 2026 release** (EG4): a named reading of the height inequality and its Lean statement, or a standing reached on the abc record that covers it

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/erdos398.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
