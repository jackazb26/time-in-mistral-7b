# Time in Mistral-7B: Reading, Locating and Steering Temporal Representation

*Cognitive Cartography, Phase 0 — Temporal Register*

**Manuel Alexander Rodriguez · Obscuria AI**
*Working paper, December 2026. Collaborated with Claude Code.*

---

## What this is

A working paper on how the open model **Mistral-7B** represents time. Using a frozen,
blind-reviewed anchor set, it asks three questions and answers each with a pre-registered
rule written down before the run:

- **Reading.** Can you read, from the model's internal state, whether a sentence's main
  event is past, present or future relative to a stated date? A linear probe does so at
  ~0.94 accuracy, and still reads ~0.87–0.90 on sentences with no explicit time words.
- **Locating.** Where does that signal live? It is a distributed population code: 177 single
  MLP neuron poles select a time class, no single neuron carries it, and "now" shows up
  mostly as the *absence* of past and future signal rather than a dedicated detector.
- **Steering.** Can you change the model's behavior by pushing on it? Pushing the past
  direction changes what the model *writes*; pushing the future direction (as read from
  labeled inputs) changes what the model *thinks it is reading* but not what it says —
  until the push is concentrated at the moment a tense is chosen, which recovers a working
  future lever on fresh passages.

Every headline number was verified against files on disk, several of the authors' own
predictions failed under the pre-registered rules, and those failures are reported.

## Reading it

- **`cart_temporal_main.pdf`** — the paper (17 pages).
- LaTeX source: `cart_temporal_main.tex` plus the section files
  (`cart_temporal_section*.tex`) and `cart_temporal_appendix_repro.tex`.
- `cart_temporal_references.bib` — bibliography.

## Method and reproducibility

The model is Mistral-7B v0.1 in 4-bit (nf4), run on one consumer GPU. Probes use
scikit-learn. The temporal anchor set is frozen and hashed (v1: 2026-11-19; v1.1:
2026-11-20), was labeled under blind review by one human and one AI reviewer, and both
versions are reported throughout. Scripts, the frozen anchor set, and the judged sheets
are available from the author on request and will accompany the public release.

## Collaboration note

This work was directed by the author, with AI coding agents (Claude Code and others) used
as drafters, reviewers, and blind judges under the author's direction and verification.
The research question, design, and conclusions are the author's.

## Contact

Manuel Alexander Rodriguez · Obscuria AI · [github.com/jackazb26](https://github.com/jackazb26)
