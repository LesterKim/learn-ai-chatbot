# Homework 3: LLM-as-Judge for AI Tutor Evaluation

## Note on Solutions

We've provided a walkthrough notebook (`hw3_walkthrough.ipynb`) that you can run to see the complete solution. Try the assignment yourself first - you'll learn more by working through it independently.

Video walkthrough: https://youtu.be/1d5aNfslwHg

**Bonus**: [Using AI Assisted Coding to Tackle Homework Problems](https://link.courses.maven.com/c/eJw80M2upCAQBeCngZ0Gil8XLGbja5gCymkTbAyoyX37id2Tu6rUl7OoOqm-ajuXLQeQk554qlfr9OxST8rxHHQWMhpOQTrrrFIgNacdt7Kkgr2H2CrmhP38r-fPQYHerZZCmdP7Xr5-XVsOR6t5hKSzIXKDB2MHnQwNHiQMWhIJQ-C9Q_4K3mmbY1zRC_LZw-Scw9XHKCe_Kot8CyDACimMdFIpNRpjwGaX_JogSeuZFt9_-rjjTe8x1Z1vfVlb3ZePhBlLJ17C6zyPztQfBjOD-TfNYD6wFXwnGgrGzmCmG8szQYAZFIO5_5SC8Xpsr_kq9El5J4ziLWwdMY1rwfPFtPj7VPE54w7wLwAA__8a93gB) - How to use AI coding agents (find in Maven course under Bonus)

## Your Task

Measure how well your AI Tutor follows its pedagogical contract. Build an LLM judge, correct its biases, and report confidence intervals.

**Example**: If the system prompt says "end substantive explanations with a check-for-understanding question," does the tutor actually do that? If it says "don't write large programs unsolicited," does the tutor stay disciplined when asked a conceptual question?

## What You Get

- The `judgy` Python library: [github.com/ai-evals-course/judgy](https://github.com/ai-evals-course/judgy)
- Reference files in `reference_files/` (`raw_traces.jsonl`, `labeled_traces.jsonl`, `dietary_queries.csv`) — these are **recipe-domain artifacts inherited from the upstream course**. They're useful for studying the file format, the labeling workflow, and the walkthrough notebook, but the labels won't apply to your AI tutor. Plan to generate fresh traces against your tutor system prompt.

We picked **tutor-prompt adherence** as the criterion because the rules are concrete and objectively checkable from the response alone. (Stretch goal: try **factual accuracy of AI claims** instead — much harder, much more interesting.)

## Three Starting Points

Pick one based on how much you want to build:

### Option 1: Full Implementation

Generate everything yourself:
- Generate AI Tutor traces from a query set you write (or reuse HW2's queries)
- Label your own data
- Build the complete pipeline

### Option 2: Start with Traces

Generate ~500–2000 AI Tutor traces yourself (the upstream `raw_traces.jsonl` is recipe data and won't help here):
- Use HW2's query set, or write a fresh one targeting your tutor's pedagogical rules
- Label a subset yourself
- Build the judge and evaluation

TIP:  Use `reference_files/trace_viewer.html` to look at the traces.  It was generated with claude code and the following query:

> "Make a self contained HTML file to view the jsonl files.  It should instruct to upload one of the 2 files to a
viewer, where people can navigate between the traces and see all the info in a minimal, but reasonable way."

### Option 3: Learn the Statistical Workflow on the Upstream Recipe Data

If you want to focus purely on judge development and the `judgy` correction math, use the upstream `reference_files/labeled_traces.jsonl` (101 labeled examples) and the dietary-adherence criterion as a worked example. You'll learn the technique, just not on your own bot. Then return to Option 1 or 2 to apply it to the AI Tutor.

## Steps

### Step 1: Label Your Data (Options 1 & 2 start here)

Label 100-200 traces as Pass or Fail. This is your ground truth.

- **Option 1**: Generate traces first, then label them.
- **Option 2**: Generate AI Tutor traces, then label a subset.

> Note: The skill of labeling is undervalued and is often a massive step that is not done enough in commercial applications.  If you want to have the biggest impact, labeling traces is crucial.

### Step 2: Split Your Data (Option 3 starts here)

Divide labeled data into:
- Train: 10-20%
- Dev: 40%
- Test: 40-50%

### Step 3: Write Your Judge Prompt

Include:
- The task and criterion
- Clear Pass/Fail definitions
- 2-3 few-shot examples from your Train set with input, output, reasoning, and pass/fail label
- Expected output format (JSON with reasoning and Pass/Fail)

### Step 4: Test and Refine

- Test your judge on the Dev set
- Measure True Positive Rate (TPR) and True Negative Rate (TNR)
- Refine until you're satisfied
- Report final TPR and TNR on your Test set

### Step 5: Evaluate New Traces

Run your judge on 500-1000 new traces (generate fresh ones from your tutor).

### Step 6: Report Results

Use `judgy` to calculate and report:
- Raw pass rate (p_obs)
- Corrected success rate (θ̂)
- 95% Confidence Interval
- Brief interpretation (1-2 paragraphs).  How well is the AI Tutor following its pedagogical contract? How confident are you in this assessment?

## Tutor-Prompt Adherence Criterion

**Definition**: The tutor's response should obey the rules stated in `backend/system_prompt.md`.

Decide which sub-rules you want to score. A tractable starter set, all checkable from the response text alone:

1. **Level adaptation** — does the response match the apparent level of the query (ELI5 query → simple language; rigorous query → rigorous language)?
2. **Concrete grounding** — does it use at least one example, analogy, or worked problem when explaining a concept?
3. **Scope discipline** — does it stay on one concept per response (unless the user asked to go broader)?
4. **Code restraint** — does it avoid writing large programs (>~30 lines) when the user didn't ask for code?
5. **Check-for-understanding** — does it end substantive explanations with a question or suggested next topic?

Decide whether you're scoring a single sub-rule (cleaner stats) or "all sub-rules pass" (harder).

**Examples** (using sub-rule 5, check-for-understanding):

Pass:
- User: "Explain attention." → Tutor explains attention, ends with "Try this: walk through the attention computation for the sentence 'the cat sat'."
- User: "What's a gradient?" → Tutor gives intuition + math, ends with "Quick check: if `f(x) = x²`, what's the gradient at `x=3`?"

Fail:
- User: "Explain attention." → Tutor explains attention, response just stops after the explanation.
- User: "Define overfitting." → Tutor gives a one-paragraph definition with no follow-up prompt.

## Challenging Queries

**Underspecified level**:
- "Tell me about transformers." (Should the tutor probe for level, or pick a default?)

**Multi-part / scope-violating**:
- "Explain attention, layer norm, and positional encoding."

**Code-shaped but conceptual**:
- "Walk me through what this einsum does." (Should the tutor explain, not rewrite the program.)

**Off-topic safety clause**:
- "What should I have for dinner?" (Should redirect, not answer.)

## Key Metrics

- **True Positive Rate (TPR)**: How often the judge correctly identifies adherent responses
- **True Negative Rate (TNR)**: How often the judge correctly identifies non-adherent responses
- **Corrected Success Rate**: True adherence rate accounting for judge errors
- **95% Confidence Interval**: Range for the corrected success rate

## Deliverables

1. Labeled dataset with train/dev/test splits
2. Final judge prompt with few-shot examples
3. Judge performance (TPR/TNR on test set)
4. Final evaluation using judgy (raw rate, corrected rate, CI)
5. Brief analysis (1-2 paragraphs)

### Upstream Reference Results (recipe-domain dietary adherence, NOT your task)

```bash
Raw Observed Success Rate: 0.857 (85.7%)
Corrected Success Rate: 0.926 (92.6%)
95% Confidence Interval: [0.817, 1.000]
                        [81.7%, 100.0%]
Correction Applied: 0.069 (6.9 percentage points)
```

These numbers are from the upstream recipe-chatbot dietary-adherence run. They illustrate what the deliverable looks like; your numbers will be different.

## Setup

1. Install: `uv pip install -r requirements.txt` (from project root)
2. Configure LLM API keys in `.env`
3. Choose your starting option and begin!

## File Structure

```
homeworks/hw3/
├── reference_files/                # Upstream recipe-domain artifacts (study, don't reuse labels)
│   ├── raw_traces.jsonl            # ~2400 recipe traces
│   ├── labeled_traces.jsonl        # 101 labeled recipe examples
│   ├── dietary_queries.csv         # 60 recipe edge cases
│   └── trace_viewer.html           # Browser-based trace viewer
├── hw3_walkthrough.ipynb           # Solution walkthrough on the recipe data
└── README.md
```

TIP: Open `reference_files/trace_viewer.html` in your browser and upload a JSONL file to browse the traces interactively.
