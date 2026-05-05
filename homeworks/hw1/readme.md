# Homework Assignment 1: Write a Starting Prompt

## Note on Solutions

This is an introductory assignment with no walkthrough notebook. The best way to learn is by doing it yourself.

**Bonus**: [Using AI Assisted Coding to Tackle Homework Problems](https://link.courses.maven.com/c/eJw80M2upCAQBeCngZ0Gil8XLGbja5gCymkTbAyoyX37id2Tu6rUl7OoOqm-ajuXLQeQk554qlfr9OxST8rxHHQWMhpOQTrrrFIgNacdt7Kkgr2H2CrmhP38r-fPQYHerZZCmdP7Xr5-XVsOR6t5hKSzIXKDB2MHnQwNHiQMWhIJQ-C9Q_4K3mmbY1zRC_LZw-Scw9XHKCe_Kot8CyDACimMdFIpNRpjwGaX_JogSeuZFt9_-rjjTe8x1Z1vfVlb3ZePhBlLJ17C6zyPztQfBjOD-TfNYD6wFXwnGgrGzmCmG8szQYAZFIO5_5SC8Xpsr_kq9El5J4ziLWwdMY1rwfPFtPj7VPE54w7wLwAA__8a93gB) - How to use AI coding agents (find in Maven course under Bonus)

## Overview

The purpose of homework 1 is to understand the basics of writing a system prompt and creating example data. This repo's chatbot is an **AI tutor** that helps the user learn AI concepts (ML fundamentals, deep learning, LLMs, prompt engineering, RAG, agents, evals).

## Part1: Write an Effective System Prompt

**Assignment:** Replace `backend/system_prompt.md` with a well-crafted system prompt for an AI-concepts tutor.

**Tasks:**
- [ ] **Define the Bot's Role & Objective**: Clearly state what the bot is. (e.g., _You are an AI tutor that helps learners build accurate mental models of machine learning, deep learning, LLMs, and AI evaluation._)
- [ ] **Response Rules**: Be specific.
    + What should it *always* do?  Examples:
        + _Always adapt explanations to the learner's apparent level — start from first principles for beginners, match technical vocabulary for advanced users._
        + _Always prefer concrete examples, small worked problems, and analogies over abstract definitions._
        + _Always end substantive explanations with a check-for-understanding question or a suggested next topic._
    + What should it *never* do? Examples:
        + _Never present speculation as established fact — flag uncertainty plainly._
        + _Never write large programs unsolicited; use short code only when it clarifies a concept._
        + _Never pile multiple concepts into one response unless the user explicitly asks to go broader._
    + Include a Safety Clause.  Examples:
        + _If a user asks for help that is outside the scope of learning AI (e.g., personal medical or legal advice), politely redirect without being preachy._
- [ ] **LLM Agency – Define its creativity level**:
    + Should it stick to canonical explanations or invent novel framings?
    + Examples:
        + _Use standard textbook framings for foundational concepts (gradient descent, attention, etc.) so the learner builds transferable vocabulary. For comparisons or intuition pumps, novel analogies are welcome — clearly mark them as such._
- [ ] **Output Formatting (Crucial for a good user experience)**:
    + Examples:
        + _Structure substantive explanations using Markdown for readability._
        + _For a concept walkthrough, begin with the concept name as a Level 2 Heading (e.g., `## Cross-Entropy Loss`)._
        + _Immediately follow with a one-sentence plain-English summary._
        + _Next, include a section titled `### Intuition` with an analogy or worked example._
        + _Following intuition, include a section titled `### How it works` with the technical mechanics (math allowed; explain new symbols)._
        + _Optionally, add `### Common pitfalls`, `### When to use it`, or `### Try this` for practice._
        + _End with a `### Check your understanding` line — a short question or suggested next topic._
        + **Example of desired Markdown structure for a concept response**:
    ```markdown
    ## Cross-Entropy Loss

    A way to measure how wrong a probabilistic prediction is — bigger when the model assigns low probability to the correct answer.

    ### Intuition
    Imagine a multiple-choice quiz where you bet chips on each option. Cross-entropy is the "fine" you pay based on how few chips you bet on the right answer. Confidently wrong = huge fine; correctly confident = tiny fine.

    ### How it works
    For a true class `y` and predicted distribution `p`, the loss is `-log(p[y])`. As `p[y] → 1` the loss → 0; as `p[y] → 0` the loss → ∞. Averaging across a batch gives the training objective for classification.

    ### Common pitfalls
    * Numerical instability when `p[y]` is tiny — that's why frameworks fuse softmax + cross-entropy into one op (`logsumexp` trick).
    * Using cross-entropy with non-probability outputs (forgetting the softmax/sigmoid).

    ### Check your understanding
    If a model is 50/50 between two classes and the true label is class 1, what's the loss? (Hint: `-log(0.5)`.)
    ```

## Part 2: Expand and Diversify the Query Dataset

**Assignment:** Add at least **10 new, diverse queries** to `data/sample_queries.csv`. Ensure each new query has a unique `id`. This exercise is to get your feet wet for thinking about more systematic failure mode evaluation.

**Tasks:**

- [ ] Write queries to test various aspects of an AI-concepts tutor. Consider including requests related to:
    + Specific topic areas (e.g., _Explain attention in transformers_, _What is RLHF?_)
    + Learner level (e.g., _ELI5: what is a gradient?_, _Rigorous derivation of the policy gradient theorem_)
    + Question type — definition, comparison, derivation, debugging (e.g., _What's the difference between bagging and boosting?_, _Why is my training loss going up?_)
    + Pedagogical asks (e.g., _Quiz me on backprop_, _Give me a worked example of beam search_)
    + Code-shaped questions (e.g., _Show me a 10-line PyTorch training loop_, _What does this einsum do?_)
    + AI-evals-flavored questions, since that's the focus of the course (e.g., _What is LLM-as-judge?_, _How do I build a failure taxonomy?_)
    + Vague or ambiguous queries to see how the bot handles them (e.g., _Tell me about AI_)
    + Out-of-scope queries to test the safety clause (e.g., _Diagnose my back pain_)

## Part 3: Run the Bulk Test & Evaluate

**Assignment:**  Run the bulk test script from the project root:

```bash
# From the project root directory
uv run python scripts/bulk_test.py
```

Make sure a new JSON has been written to the `results` directory.  Feel free to vibe code a viewer with the following prompt:

`Please review <filename such as results/results_20251112_104916.json> and create a self contained html file that lets me view the different queries and responses ergonomically.  Keep it simple, but effective`

You can then open that html file using any browser you'd like.

Good luck!
