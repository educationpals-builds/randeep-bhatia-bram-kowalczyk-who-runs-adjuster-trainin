# Should AI Do This?

A task-fit checker that takes any task someone wants to hand to a model and returns a structured read: text-in/text-out restatement, five dial scores, verdict with deciding dial, plausible failure mode, flip condition, and smallest reshape.

---

## How this checker was built

This checker was built by running a real task through the five-dial framework and recording every judgment. The builder's own run is embedded as the worked example, so the checker reads new tasks the way its builder reads them.

---

## Worked example: Bram Kowalczyk's glossary task

**The task, as it was actually asked for:**  
Draft plain-English glossary definitions for 60 claims terms, working only from the policy wording pasted in beside each term.

**Who wants it handed over, and what they gain:**  
Bram Kowalczyk, onboarding lead, who writes the adjuster training pack and is short two weeks of time

**What your verdict decides:**  
Whether the spring intake gets a glossary at all, or another year of hallway explanations

**When you must call it:**  
Spring intake class, week of April 6

**Restate the task as text-in, text-out:**  
Pasted policy wording per term goes in; plain definition comes out. No outside store — just that term's text.

---

### Five dial ratings

| Dial | Score (0–4) |
|------|-------------|
| Fits in text | 4 |
| Works one token at a time | 3 |
| Nothing to look up or remember | 4 |
| Someone can check the output | 4 |
| A confident wrong answer is survivable | 3 |

**Deciding dial:** Works one token at a time

---

### Plausible wrong answer and who catches it

Model borrows insurance jargon back into the 'plain' definition, or drifts to a generic meaning that doesn't match this policy's actual wording.

---

### Verdict

Good fit — each definition only needs the text pasted right beside it, low stakes, and a trainer reviews before print.

---

### What change would flip this read

Flips if Bram wants definitions to also reflect state-specific regulatory language not included in the pasted policy text.

---

### Smallest reshape

Add one instruction: 'define using only the words in this excerpt, no insurance jargon' plus a same-page example pair.

---

## One-paste rebuild block

To rebuild this checker from scratch, paste a task description plus one line of context. The checker will:

1. Restate the task as text-in, text-out (naming any assumed stores)
2. Score all five dials with a one-line reason each
3. Return the verdict with the deciding dial named
4. Name the plausible wrong answer and who catches it
5. State the flip condition
6. Offer the smallest reshape

---

## Related files

- **METHOD.md** — The five-dial framework (the only file where the framework letters appear)
- **charter.md** — Full audit of the builder's specimen task
- **VERIFY.md** — How a stranger verifies the checker works

<!-- educationpals-build-verified -->
