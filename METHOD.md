# The ATLAS Framework

ATLAS is a five-dial method for deciding whether a task fits a language model. Each dial scores 0–4. The deciding dial is the one that tips the verdict.

---

## The Five Dials

### A — Fits in text
Can the task be stated entirely in the tokens you paste? If the model needs to see a spreadsheet, a diagram, or a live system state, the task doesn't fit in text.

### T — Works one token at a time
Does the task proceed left-to-right, or does it require backtracking, revision loops, or global optimization? Language models generate one token at a time; tasks that need iterative refinement score lower.

### L — Nothing to look up or remember
Does the model need access to a database, a memory of prior sessions, or facts not present in the prompt? If yes, score lower unless you pipe that data in.

### A — Someone can check the output
Is there a person or process that reviews the result before it matters? A human reviewer, a validation script, or a downstream gate raises this score.

### S — A confident wrong answer is survivable
If the model returns a fluent, plausible, but incorrect answer, what breaks? Low-stakes tasks survive; high-stakes tasks with no check do not.

---

## How to Use the Dials

1. Restate the task as text-in, text-out. Name any store the task assumes the model holds on its own.
2. Score each dial 0–4.
3. Identify the deciding dial — the one that tips your verdict.
4. Name the plausible wrong answer and who catches it.
5. State your verdict: hand it over, hand it over with a named check, or keep it human.
6. State the flip condition: what concrete change would reverse your call.
7. State the smallest reshape: one change a team could ship this month.

---

## Why ATLAS

The acronym keeps the five questions in order. Every task gets the same five reads, so verdicts are comparable and auditable. The framework appears only here — the checker itself never surfaces the letters.
