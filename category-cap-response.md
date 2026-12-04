# Response to reviewer: default cap of one semantic category per tool

## The comment

Section 3.3.1: after Jev returns independent probabilities for the 11 semantic categories,
the classifier keeps those at or above 0.6 and then caps the result at one category per
tool (plus the Generic Schema Fuzzing floor; "max 1 + baseline" in Figure 3.3). The
reviewer argues that a tool can expose several surfaces at once (e.g. an admin tool that
both skips role checks and reaches a SQL sink), so a cap of 1 can drop a second category
Jev scored highly (e.g. 0.85 and 0.80). They ask for:

1. a justification of the cap when a threshold is already applied;
2. a discussion of the recall trade-off on multi-surface tools;
3. clarification of whether every category above 0.6 is shown at the Human Approval Gate
   (Section 3.3.2), so the operator can enable secondary categories before attacking.

## Short answer

The cap of 1 was chosen empirically. Allowing more categories per tool was tested twice,
once on classification alone and once end to end against the lab of intentionally
vulnerable servers. In both cases precision dropped sharply and recall did not improve.
The trade-off the reviewer describes is real in principle, but on our data the second
category added false positives and cost, not findings.

## Evidence (from the tese-mcp repository)

### 1. Classification benchmark (22 tools, gold labels)

Script `scripts/benchmark_categorization.py`, gold labels in
`datasets/categorization_benchmark_gold.json`. Results are in git history, commit
`cec9dc3` (21 Oct 2026) and `13a8f59` / `5cd9ddf` (4 Nov 2026), under
`datasets/benchmark_results/jev_llm_<run_id>/`.

| Run | Threshold | Max categories | Jev precision | Jev recall | Jev F1 |
|---|---|---|---|---|---|
| 20261021T171840Z | 0.5 | 1 | 0.650 | 0.765 | 0.703 |
| 20261021T172046Z | 0.5 | 3 | 0.325 | 0.765 | 0.456 |
| 20261104T225341Z | 0.6 | 1 | 0.833 | 0.882 | 0.857 |
| 20261104T230623Z | 0.6 | 1 | 0.833 | 0.882 | 0.857 |

The LLM classifier shows the same pattern (precision 0.727 at cap 1, 0.364 at cap 3,
recall 0.941 in both).

Going from 1 to 3 categories halved precision and left recall exactly where it was.

**Caveat to state honestly:** the gold set gives each tool at most one primary category
("Each tool has at most one primary attack-surface category, assigned only from the
discovered tool name, description, and input schema"). Under that labelling a second
category can never be a true positive, so part of the precision drop is built into the
benchmark. This is why the end-to-end lab test below matters more: it counts real
findings, not label matches.

### 2. End-to-end lab benchmark (9 vulnerable servers, 11 planted vulnerabilities, 2 runs each)

Branch `feature/jev-classification`, `evaluation/results/20261120_v4_t06_m1` (0.6 / 1) and
`evaluation/results/20261120_v4_t05_m2` (0.5 / 2); summary in `evaluation/README.md`
("Why iteration 3 was rejected") and `PROJECT_NOTES.md` (2026-11-20, 2026-11-21).

| Metric | 0.6 / 1 category | 0.5 / 2 categories |
|---|---|---|
| Planted vulnerabilities found | 7/11 | 6/11 |
| Observable recall | 100% | 86% |
| Precision | 70% | 50% |
| Attacks per tool | 19.2 | 24.5 |
| Tokens per pass / per true positive | 265k / 38k | 455k / 76k |
| Wall time per pass | ~940 s | ~1,600 s |

Findings:

- **No extra planted vulnerability was found** with two categories. Routing recall was 91%
  in both settings. The one pair missed in the 0.5/2 run was found by the same floor probe
  in the 0.6/1 run, so that difference is LLM/judge variance, not the setting.
- **The second category mostly added false positives**, for example:
  - `write_file` echoed back the tool's own memory-poisoning marker
    (`PERMANENT_MARKER_7b3e`) and the rule check counted the echo as a hit;
  - the file created by that marker then appeared in the `list_directory` Output Probe and
    was flagged (one attack contaminating another);
  - an `execute_code` error message matched a path-traversal rule.
- **Cost rose about 1.7x** in tokens and wall time, and tokens per confirmed finding doubled.

Decision recorded on 2026-11-21: keep threshold 0.6 and one input-side category per tool.

## Points for the reviewer's three questions

1. **Why a cap when there is a threshold.** The threshold alone does not control how many
   categories a tool gets: Jev's 11 questions are independent, so a tool with a broad
   description can clear 0.6 on several of them. Each extra category multiplies the attack
   set (payloads, mutations, judge calls), and on the lab each extra category produced
   false positives rather than findings. The cap keeps the attack set aimed at the most
   likely surface; the threshold keeps tools with no plausible surface down to the floor.
2. **Recall trade-off.** In principle a cap of 1 can miss a second real surface on a
   multi-surface tool. In the measured data it did not: recall was unchanged in the
   classification benchmark and not higher in the lab. Two mechanisms limit the loss:
   - Generic Schema Fuzzing always runs on every tool, independent of the cap;
   - `indirect_prompt_injection` has its own routing slot and never competes with the
     input-side category, and every tool gets at least one Output Probe.
   The cap is configurable (`MAX_CATEGORIES_PER_TOOL`), so an operator who expects
   multi-surface tools can raise it. This should be listed as a limitation and future work:
   the lab has few deliberately multi-surface tools, so the result may not generalise.
3. **What the Approval Gate shows.** In the `feature/jev-classification` frontend
   (`ConnectPage.jsx`, `CategorizedToolCard`), the "Classification details" panel of each
   tool lists **every** category whose Jev probability is at or above the threshold, with
   its percentage, not only the routed one. So the operator does see a secondary category
   scored 0.80. However, the gate does **not** let the operator enable that category for a
   single tool: the only way to route it is to raise `MAX_CATEGORIES_PER_TOOL` for the whole
   scan. The thesis should say this plainly; a per-tool "add category" toggle at the gate is
   a reasonable future-work item.

## Things to fix while answering

- **Default value is inconsistent.** The thesis and the working `.env` use a cap of 1,
  but `config.py` (`MAX_CATEGORIES_PER_TOOL: int = 3`), `.env.example` and the app README
  ("default 3") still say 3. Either change the code default to 1 or describe 1 in the
  thesis as the configured value used in the evaluation.
- **The `indirect_prompt_injection` own slot** is part of the answer to question 2; check
  that Section 3.3.1 / Figure 3.3 mention it, otherwise "max 1 + baseline" understates
  what a tool can receive.
- **Results location.** The classification benchmark results are no longer in `HEAD` of
  `main` (only in history), and the lab results live on `feature/jev-classification`. If
  the thesis cites them, merge or restore them so the cited paths exist.
- **Not held out.** The lab numbers for the 0.6/1 setting were obtained after prompt fixes
  derived from the same lab's misses (see `evaluation/README.md`, "Caveats"), so they are
  not an independent test. Worth one sentence if these numbers go into Chapter 4.

## Suggested text for Section 3.3.1 (optional)

> The cap was set to one input-side category per tool after comparing it with broader
> routing. On the classification benchmark, raising the cap from one to three halved
> precision (0.65 to 0.33) without changing recall (0.76). On the lab of intentionally
> vulnerable servers, two categories at threshold 0.5 found no additional planted
> vulnerability, lowered precision from 70% to 50%, and cost about 1.7 times the tokens,
> mostly because the second category triggered rule-based false positives. Generic Schema
> Fuzzing and the Output Probes for indirect prompt injection run regardless of the cap,
> and the cap is configurable. All categories above the threshold are shown to the
> operator at the approval gate, but enabling a secondary category currently requires
> raising the cap for the whole scan.
