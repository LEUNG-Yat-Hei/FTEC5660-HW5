# FTEC5660 Homework 5: A Self-Improving Analyst

An equity research desk answers questions about company annual reports in its
own **house style**. For example, it may always answer "the change in revenue"
as a percentage, or "growth over three years" as an average per year. The
house style is **not written down anywhere**. New analysts learn it by being
corrected.

In this homework your LLM analyst learns the house style the same way. You
build a **self-improving loop** (Pattern 16, Learning and Adaptation; Tutorial
11, Part 3):

```
   instructions ──► answer last quarter's questions ──► compare with the desk
        ▲                                                       │
        │ keep the new version only if it scores better         ▼
   new instructions ◄────────── an optimizer LLM reads the mistakes
```

**We grade your loop, not your instructions.** Task 1 runs your `improve()`
on a different desk (also a research desk, with the same kinds of questions)
whose house style is different. Rules you copy by hand from this desk's
answers will not help there: only a loop that really learns will.

## The data

`public_desk/` is the Harbour Equity Research desk:

| File | Questions | What it is for |
| --- | --- | --- |
| `learn.json` | 80 | last quarter's questions **with the desk's answers**: find the mistakes here |
| `check.json` | 100 | more answered questions: test a new version here before you keep it |
| `test.json` | 100 | new questions, used only at the end to print your score |

Each question is about a **real** table and its notes from a company's annual
report (from the TAT-QA dataset, see below). One item looks like this (shortened):

```json
{
  "id": "L000",
  "report": "TABLE\n | 2019 | 2018\nPackaging | 110 | 102\n...\n\nTEXT\n[1] ...",
  "question": "What was the average Packaging over 2018 and 2019?",
  "answer": 106.0
}
```

`answer` is always a number: an amount in the units of the table, or a
percentage written as a number (12.5 means 12.5%). An answer is **correct** if
it is within 0.5% of the desk's number (or within 0.01). So **do not round**:
3.0 for 3.0221 is wrong. Watch for optimizer rules like "round to one decimal".

## Setup

You need **Python 3.10 or newer** (on a Mac, the built-in `python3` may be 3.9:
install a newer Python, e.g. from python.org, and use `python3.12 -m venv .venv`).

```bash
git clone <your fork's url>
cd FTEC5660-HW5
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "DEEPSEEK_API_KEY=your_key_here" > .env
python3 hw5.py --desk public_desk
```

The starter runs as it is, without learning anything. It prints the score of
`INITIAL_INSTRUCTIONS` on `test.json` and writes:

- `best_instructions.txt`: the instructions your loop kept,
- `history.csv`: one row per round of your loop,
- `results.csv`: every test question with your answer and the desk's answer.

A full run with a working loop takes about 5-15 minutes and about US$0.30-0.50
of DeepSeek credit.

## What you write

In `hw5.py`:

| Part | Must you change it? | What it is |
| --- | --- | --- |
| `improve(llm, llm_creative, learn, check, max_rounds)` | **yes** (`### YOUR CODE HERE`) | your self-improving loop; returns `(best_instructions, history)` |
| `INITIAL_INSTRUCTIONS` | optional | where the loop starts (do **not** write this desk's house style here) |
| `answer(llm, instructions, item)` | optional | how the analyst answers one question; e.g. ask for a formula and compute it with `calc()` |

`llm` (temperature 0) answers the questions. `llm_creative` (temperature 0.8)
is for your optimizer, which writes new instructions. Useful helpers, all
provided:

| Helper | What it does |
| --- | --- |
| `score(llm, instructions, items)` | answers every item, returns `(accuracy %, rows)`; each row has `id`, `question`, `report`, `model_answer`, `correct_answer`, `correct` |
| `mistake_text(row)` | one wrong row as text, ready for your optimizer prompt |
| `ask(llm, system, user)` | one model call, returns the reply text |
| `parse_json(text)`, `to_float(x)` | read the model's JSON reply / a number |
| `calc(formula)` | a safe calculator: `calc("(169.8 - 157.5) / 157.5 * 100")` |

Limits (set in `hw5.py`, the same when we grade): at most **5 rounds** and
**1,500 model calls** in `improve()`. After 1,500 calls the model returns empty
replies, so stop before that. One `score()` on `check.json` is 100 calls.

## Data source

The tables and their notes come from TAT-QA (Zhu et al., "TAT-QA: A Question
Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance",
ACL 2021, <https://github.com/NExTplusplus/TAT-QA>), licence CC BY 4.0. The
questions and the desks' answers were written for this course.

## Homework 5 solution

### Loop description

The self-improving loop is a keep-if-better hill-climbing procedure. It starts from the plain `INITIAL_INSTRUCTIONS`. In each round (at most 5):

1. Score the current best instructions on `learn.json` and collect **all** mistakes (every row with `correct == 0`).
2. Pass the full set of mistakes (report + question + analyst answer + desk answer) together with the current instructions to `llm_creative`.
3. The optimizer is instructed to rewrite the complete instructions, focusing on general house-style interpretation rules for the six question kinds (change, growth, share, by how much, average, ratio), exact arithmetic formulas, and explicitly forbidding rounding rules or company-specific details.
4. Score the proposed new instructions on `check.json`. Keep them only if the check score improves by more than 0.5 percentage points; otherwise discard the rewrite and retain the previous best.
5. Stop early if the check score reaches ≥ 98 %, if there are no remaining mistakes on the learn set, or after three consecutive rejected rewrites. A safety check also aborts if fewer than 200 calls remain under the 1 500-call limit.

The analyst answers each question with the original simple `answer()` function (one LLM call that returns a JSON number). No program-aided language or `calc()` was used.

```mermaid
flowchart TD
    A[Start with INITIAL_INSTRUCTIONS] --> B[Score on check.json<br/>record baseline]
    B --> C{Round < 5<br/>and calls left?}
    C -->|Yes| D[Score on learn.json<br/>collect ALL mistakes]
    D --> E{Any mistakes<br/>and score < 98%?}
    E -->|No| F[Stop]
    E -->|Yes| G[Send all mistakes + current<br/>instructions to llm_creative]
    G --> H[Score new instructions<br/>on check.json]
    H --> I{New score ><br/>old + 0.5?}
    I -->|Yes| J[Keep new as best]
    I -->|No| K[Discard, keep old]
    J --> C
    K --> C
    C -->|No| F
    F --> L[Return best instructions<br/>+ history]
```

### Check score per round and test score

| Round | Check score (%) | Kept | Notes |
|-------|-----------------|------|-------|
| 0     | 54.0            | Yes  | Baseline (plain instructions) |
| 1     | 73.0            | Yes  | First house-style rules (percentage change, etc.) |
| 2     | 89.0            | Yes  | Refinement of growth / share / multi-year rules |
| 3     | 97.0            | Yes  | Further tightening of remaining edge cases |
| 4     | 99.0            | Yes  | Near-perfect; minor clean-up |
| 5     | 99.0            | No   | No further improvement; stopped |

**Test score on `test.json`: 100/100 (100.0 %).**

### Analysis of final `best_instructions.txt`

The loop successfully discovered the public desk’s (Harbour Equity Research) house style. The key rules it learned and kept are:

- **Change** and **by how much** are expressed as a percentage: \((Y_2 - Y_1)/Y_1 \times 100\).
- **Growth** over multiple years is the total percentage change (not the compound or average annual rate).
- **Share** (“as a share of”) is reported as the percentage-point change in the ratio.
- **Average** is the arithmetic mean of the values across the stated years.
- **Ratio** is a direct division of the two quantities (kept as a pure number unless the question explicitly asks for a percentage).

No rounding rules were introduced. All rules are general, formula-oriented, and contain no company names or concrete table values. These instructions generalised perfectly, producing a 100 % score on the held-out `test.json`.

### One remaining mistake

None. The final instructions scored 100/100 on `test.json`. Every question kind was answered within the allowed tolerance, showing that the house-style rules learned from the learn and check sets transferred completely to the unseen test questions for this desk.

## Reflection
The best human-AI collaboration treats AI as a high-speed cognitive engine and a tireless draft-maker while keeping humans firmly in charge of intent, values, verification, and accountability. An ideal partnership is not symmetric—humans retain moral and legal responsibility—but it is complementary: machine scale and pattern recognition paired with human judgment, taste, and final ownership. The practical way to achieve this is to split work by the nature of the task rather than by ego. Volume work, synthesis, first drafts, and pattern spotting can be handed to the model, while framing the problem, setting ethical boundaries, managing relationships, and giving final sign-off stay with the human. Oversight should be matched to stakes: human-in-the-loop approval for irreversible or high-risk actions, human-on-the-loop monitoring for bounded workflows, and full delegation only inside tight permissions, logging, and audit trails. Trust must be treated as earned rather than assumed, which means pairing every material output with spot checks, source verification, and explicit statements of uncertainty, and never outsourcing accountability to the model. The feedback loop also needs to stay alive—bad assumptions should be corrected early, durable preferences saved, and the system’s direction actively steered instead of passively accepted.

At the same time, reliance on AI has to be balanced against the development of one’s own mind. The skills one still wants to own should be protected through deliberate practice; the exact reasoning one is trying to master should not be outsourced. AI works best as a sparring partner, a rubric checker, or a tutor after a rough thesis has already been formed. Friction should be demanded when it is useful: counter-arguments, blind spots, and trade-offs keep convenience from quietly flattening judgment. Working cold from time to time—without AI—confirms that one can still diagnose problems, write clearly, and catch hallucinations on sight.

For agency and freedom to expand rather than shrink, every agent’s permissions should be scoped to the smallest practical blast radius, with clear knowledge of what data it can read and what actions it can take. Open formats, clear rationales, and reversible steps are preferable to black-box lock-in so that exit ramps remain open. Success is better measured by leverage and quality of attention than by volume of output: the aim is more time for original work, real-world relationships, and higher-stakes bets, not simply shipping more mediocrity faster.

Building AI agents can itself shape the person doing the building. Designing an agent forces an uncomfortable mirror, because a process that is not actually understood cannot be usefully automated. Writing specifications, guardrails, and evaluation criteria trains clarity (one must name what “good” looks like), humility (one must anticipate edge cases and one’s own blind spots), patience (one debugs loops instead of blaming the tool), and stewardship (one decides what is safe to delegate and what must remain human craft). In that sense, building agents is less about offloading work and more about refining the human judgment that remains indispensable.