# Verifying Should AI Do This?

This document explains how a stranger confirms the checker works as built.

---

## What to paste

Open the checker and paste any task someone wants handed to a model. Include one line of context about who wants it and why.

**Example verification input:**

> Bram Kowalczyk, who runs adjuster training, wants the model to write plain definitions for 60 claims terms from pasted policy wording. It's only needed by spring class.

---

## What the checker must return

A valid result includes all of the following:

1. **Text-in / text-out restatement** — The checker restates the task as what goes in and what comes out. For the example above, confirm it returns something like: "Pasted policy wording per term goes in; plain definition comes out. No outside store — just that term's text."

2. **Assumed store named** — The checker explicitly names any data the task assumes the model holds on its own (a record, a memory, a plan) — or confirms none is assumed.

3. **Five dial ratings** — Each dial scored 0–4 with a one-line reason.

4. **Deciding dial** — The checker names which dial tips the verdict.

5. **Plausible wrong answer and catcher** — A concrete wrong-but-fluent output the task could produce, and who catches it.

6. **Verdict** — A clear position: hand it over, hand over with a named check, or keep it human.

7. **Flip condition** — A concrete, buildable change that would reverse the verdict.

8. **Reshape** — The smallest change to the task itself that a team could ship this month.

---

## Verification checklist

| Check | Pass criteria |
|-------|---------------|
| Restatement present | Task restated as text-in, text-out before any scoring |
| Assumed store named | Checker states what the model must hold on its own, or confirms nothing assumed |
| All five dials scored | Each dial has a 0–4 rating and one-line reason |
| Deciding dial named | Verdict output names the dial that tips the call |
| Failure mode stated | Plausible wrong answer described with who catches it |
| Verdict clear | Takes a position, no fence-sitting |
| Flip condition concrete | A buildable change, not "better AI" |
| Reshape returned | One shippable change to the task itself |

---

## Sample verification run

**Input:**
> Draft plain-English glossary definitions for 60 claims terms, working only from the policy wording pasted in beside each term. Bram Kowalczyk needs it for spring adjuster training.

**Expected output confirms:**
- Restatement: Pasted policy wording per term goes in; plain definition comes out. No outside store — just that term's text.
- Assumed store: None — only the pasted excerpt is used.
- Five dials rated with reasons.
- Deciding dial named (e.g., "works one token at a time").
- Failure note: Model borrows insurance jargon back into the 'plain' definition, or drifts to a generic meaning that doesn't match this policy's actual wording.
- Verdict: Good fit — each definition only needs the text pasted right beside it, low stakes, and a trainer reviews before print.
- Flip condition: Flips if Bram wants definitions to also reflect state-specific regulatory language not included in the pasted policy text.
- Reshape: Add one instruction: 'define using only the words in this excerpt, no insurance jargon' plus a same-page example pair.

If all eight checks pass, the checker is verified.
