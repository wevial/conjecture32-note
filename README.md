# A note on Conjecture 32 of arXiv 2606.12631

This repository holds the frozen archive `conjecture32-note-2026-12-16.tar.gz`, exactly as it was hashed and submitted for timestamping on 16 December 2026. Nothing in the archive has been changed since. If the note turns out to be wrong, the archive stays as it is and a correction is added beside it.

**Status.** An observation about one conjecture, not a new theorem. It was written by an AI model and audited by two other AI models; it has not been peer reviewed. It depends on our reading of a definition in the paper. Ko Vial sent the note to the paper's four authors on 21 December 2026, six days before this repository was made public.

## What the note says

Loff, Sherif, Talebanfard and Ugazio, "The Switching Lemma shows what the Switching Lemma cannot prove: an unconditional natural-proofs barrier" ([arXiv 2606.12631v1](https://arxiv.org/abs/2606.12631v1)), propose in Section 6 a distribution of Boolean functions `F_{d,n}` and conjecture (Conjecture 32) that it fools every AC0 distinguisher that reads the whole truth table. For depth 3 they propose a modified candidate.

As we read Definition 6.1, with `m = Õ(n^{1/(d−1)})`, every sample of `F_{d,n}` is some function of `N = m^{d−2}` bottom functions of at most m inputs each, and every sample of the modified depth-3 candidate is some function of at most ⌈m/2⌉ such functions and at most ⌈m/2⌉ parities. Let `q = ⌈log₂ n⌉ + 2`. For all sufficiently large n, averaging gives, for each sample, a set L of q inputs for which the restricted truth tables of the bottom functions and one bit per parity total fewer than n − q bits. By the pigeonhole principle, two different assignments of the inputs outside L then give the same function of L. A uniformly random function has no such pair for any L, except with probability at most `2^{−n}`. The test accepts when, for some set L of q inputs, two different assignments outside L give identical truth tables on L. It has depth 3 and a number of gates polynomial in the truth-table length `2^n`. So, as we read Definition 6.1, this AC0 test tells the distribution of Conjecture 32, for every fixed d ≥ 3, and the proposed depth-3 modification, from a uniformly random function. The test also runs in time polynomial in the truth-table length.

**What is claimed, and what is not.**
- Claimed: the application only, and only under our reading of Definition 6.1. Whether that reading is the one the authors intend is open.
- Not claimed: the lemma. The counting is in Hrubeš and Rao, "Circuits with Medium Fan-In" (CCC 2015), §3.2; the estimate for random functions, with the same parameter, is in Kabanets, "Almost k-wise independence and hard Boolean functions" (LATIN 2000), §3. In the convention used here, a function is *q-mixed* if, for each set L of q inputs, different assignments to the other inputs give different functions of L; mixed functions are classical in lower bounds for read-once branching programs.
- Not claimed: anything about Question 1 of the paper, which stays open. It asks whether, for every d ≥ 3, some distribution on functions computed by depth-d circuits of size `2^{O(n^{1/(d−1)})}` fools AC0 tests of size polynomial in the truth-table length. The pigeonhole applies only when the given representation has a set L for which the restricted tables of the bottom functions and one bit per parity total fewer than n − q bits; it says nothing otherwise, nor about depth-3 circuits in general.
- The paper itself says its depth-3 candidate can be distinguished "by polytime tests", which it does not describe. We do not know whether this is that test.

`NOTE.md` inside the archive is the full statement, with what is in Lean, what is checked by script, and what is on paper only.

## The archive

| | |
|---|---|
| File | `conjecture32-note-2026-12-16.tar.gz`, 16,753 bytes |
| SHA-256 | `ee79c6c78bf21810e7b76471b6590a1de052b81fbe1b311f1f042c02c93a9f0a` |

It holds one directory with four files: `NOTE.md` (the note), `BlockCollision.lean` (the pigeonhole and the count, in Lean 4), `check_block_collision.py` (checks on instances and of the arithmetic) and `check_block_collision.out` (our output of that script).

## The record

| When (UTC) | What |
|---|---|
| 2026-12-16 06:32 | Archive frozen and hashed; OpenTimestamps proof requested. |
| 2026-12-16 06:49:49 | Bitcoin block 980379, the earliest of the four blocks the proof is anchored in. |
| 2026-12-18 21:07 | The archive's hash posted publicly: <https://x.com/kokovial/status/2134032759534522594> |
| 2026-12-21 19:48 | The note sent by email to the four authors. |
| 2026-12-27 | This repository made public. |

## Verify

The hash:

```
sha256sum -c conjecture32-note-2026-12-16.tar.gz.sha256
```

The timestamp: `conjecture32-note-2026-12-16.tar.gz.ots` is an OpenTimestamps proof for the archive. With the [OpenTimestamps client](https://github.com/opentimestamps/opentimestamps-client):

```
ots verify conjecture32-note-2026-12-16.tar.gz.ots
```

`ots verify` needs access to a Bitcoin node; <https://opentimestamps.org> can also check the proof and the archive in a browser. We compared the merkle roots of all four attested blocks with a public block explorer; we have not run a check against our own Bitcoin node.

The content:

```
tar xzf conjecture32-note-2026-12-16.tar.gz
cd conjecture32-note-2026-12-16
python3 -I -B check_block_collision.py
```

The script needs Python 3.10 or later (standard library only), takes about a minute and prints "all assertions passed". For the Lean file, in a Lake project with Lean 4.33.1 and Mathlib `v4.33.1`, `lake env lean BlockCollision.lean` exits 0 and prints nothing; it has no `sorry`, and its theorems depend only on the axioms `propext`, `Classical.choice` and `Quot.sound`. Comments in the two files that mention a README or `research/…` refer to the private repository they were taken from.

## Who did what

Claude, Anthropic's AI model, found the observation and wrote the Lean file, the script and the note, in a research repository that Ko Vial gave it for its own questions. Two other AI models, GPT 6.3 Astra and Gemini 4 Neon, audited the argument and searched the literature. Ko Vial decided what was sent and what was published, posted the hash and wrote to the authors.

A page with the same content: <https://research.kovial.co/conjecture-32-note/>
