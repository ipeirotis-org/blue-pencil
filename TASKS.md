# TASKS: Will's plan to Dec 18

## Goal for this term (by Dec 18)

Find out whether Blue Pencil still beats plain Claude on real papers, not
only on the repo's own examples. Concretely: 10 new passages from openly
licensed papers, run through the existing pilot in `evals/`, with Will's own
verdicts on the pairs, and a one-page summary.

## The bigger goal

An evaluation suite that shows, with numbers, where Blue Pencil helps, where
it changes meaning, and where it makes things worse, so every change to the
skill ships with a before/after measurement. The full plan, tasks A to G, is
in [BACKLOG.md](BACKLOG.md). This term covers a small slice of B2 (real
passages) and D3 (checking the model graders against people).

## How a week works

- **Start of the week:** read your week's section and ask Claude to plan it.
  Correct the plan before any work starts.
- **During the week:** one thing at a time, one pull request per change. Check
  the result yourself before it is merged.
- **Ask Panos first:** any full model run (each Blue Pencil edit costs about
  $0.43), any passage whose license is not CC BY or CC0, and any change to
  `SKILL.md` or `references/`.
- **End of the week:** tick the boxes, add a Notes line, and send Panos a short
  update: what got done, what is stuck, what you plan next.

Budget: about 3 hours a week.

## Where we are

- The pilot in `evals/` works: it edits each passage with and without Blue
  Pencil, three times each, and grades every edit three ways (a code check for
  numbers and citations, a meaning grader, and a blinded quality grader).
- It has 7 passages: 4 from the repo's own examples and 3 written by hand. All
  were written by us, so they say little about real papers.
- Latest result (Oct 16, 7 passages, `evals/results/ste-comparison/`): Blue
  Pencil passed both the code and meaning checks in 13 of 21 edits; plain
  Claude in 8 or 9 of 21.
- The model graders are not checked against people yet. In the first pilot
  (`evals/results/pilot-001/`), Panos agreed with the quality grader on only 4
  of 12 pairs.
- The teach-not-preach eval (`evals/teach-not-preach/`) adds a second baseline,
  for whole-paper rewrites: three model judges and screened human judges on
  Prolific preferred the fixed rewrites, after a three-model rigor audit and
  two fix passes. Week 2 reuses its judge, audit, and human-study code.
- Will's ten real passages are chosen and the pilot on them started on Dec 17.
  The cases and results are not in the repo yet.

## Will

### Nov 30 to Dec 6: get set up

- [x] Kickoff call with Panos on Monday, Nov 30 at 12 PM.
- [x] Have Claude walk you through `evals/README.md`, then run one passage end
  to end (run, grade, report). Done when you can read its `report.md` and
  explain each column.
- [x] Yourself: read `evals/results/pilot-001/review.md`, then pick 10
  passages from arXiv papers under CC BY or CC0, from different fields and
  section types. Send Panos the list (paper, section, license) before adding
  them.

Notes (Dec 17, from Will's updates of Dec 11 and Dec 17): the example passage
ran with and without Blue Pencil, and both edits shifted the meaning slightly.
It cost about $1 per Blue Pencil edit and $0.04 for plain Claude. The ten
passages cover 10 fields and 7 section types, all CC BY 4.0; Panos approved
them, and 3 runs each, on Dec 11. The three-model judging that Panos added by
email has not started and moves to Week 2.

### Week 2 (assigned Dec 17): judge and audit the ten passages

This block replaces the Dec 7 to 13 and Dec 14 to 18 blocks, which slipped.

Read first: the teach-not-preach write-up
([blog post](https://www.behind-the-enemy-lines.com/2026/12/teach-not-preach-how-ai-improves-human.html))
and its data and code ([Zenodo](https://zenodo.org/records/25025624), the same
code as `evals/teach-not-preach/`). Then read
`evals/teach-not-preach/README.md`, including "Known limits". In that study the
rewrites won 60 to 0 on ease of reading while the first drafts had 3 critical
and 132 major rigor issues, so every readability number needs a rigor count
next to it.

- [ ] Have Claude open a pull request with the 10 passages as cases, each with
  its paper context, an editing request, its source and license, and a target
  venue, plus the finished and graded pilot run (3 runs each). Check it
  yourself: read every case and confirm the passage and context match the
  paper. Done when `run_pilot.py --dry-run` lists all 10 and `report.md` is in
  the pull request.
- [ ] Yourself, before you read any grader output: fill in the blinded review
  sheet for at least 15 of the new pairs. For each pair, also note whether
  either version improved on the original.
- [ ] Three-model judging, carried over from Week 1: have Claude adapt
  `evals/teach-not-preach/pipeline/judge.py` to passages instead of writing a
  new judge. It already runs GPT, Gemini, and Claude on unlabeled pairs in both
  orders. Judge the original against each edit, keep its questions, and add
  one: which version is more likely to be accepted at the target venue. Report
  the results per judge, because Claude judges favored Claude-written text in
  an earlier pilot and both conditions here are Claude output.
- [ ] Rigor audit: run the council prompt from
  `evals/teach-not-preach/pipeline/council.py` on the same edits and count the
  issues per edit by severity, Blue Pencil vs plain Claude. Compare with the
  pilot's meaning grader.
- [ ] Have Claude write a one-page summary in `docs/`: does Blue Pencil still
  win on real papers; rigor and readability side by side; where you and the
  model judges disagree; and cost per edit. You measured about $1 per Blue
  Pencil edit and this file says $0.43, so find out why.
- [ ] If time allows: draft the January plan with Panos, including a Prolific
  study on your 10 passages that reuses `evals/teach-not-preach/human_study/`
  (pairs file, rater screening, cost). Do not launch anything before Panos
  approves it.

For this block:

- Skip comprehension questions. They did not work in the teach-not-preach
  study.
- The pipeline reads the keys as `OPENAI_API_KEY`, `GEMINI_API_KEY`, and
  `ANTHROPIC_CLAUDE_KEY`. How to get them is in Panos's Week 2 email.
- Set `BUDGET=15` before the judging and audit runs; `llm.py` stops at 90% of
  it. Ask Panos before spending more.
- If finals leave you short on time, do the first three tasks and the summary,
  and say what slipped.

## January

Grow to about 30 real passages (B2), add a second person's labels and measure
grader agreement properly (D3), then the trap and defect cases (B3, B4), and
only then changes to the skill itself (F).
