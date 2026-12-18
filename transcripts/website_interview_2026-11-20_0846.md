# Interview transcript (website version)
Date: 20/11/2026, 08:46:31
Model: gemini-3.1-flash-lite
Topics: Large reasoning models, LRMs (IBM Technology); Hallucinations (IBM Technology)

**Interviewer:**
Hello, I am Sofie, and I will be asking you two questions regarding our AI frameworks today.

What is a large reasoning model (LRM)?

**Candidate:**
Is a Large Language Model trained to solve tasks that require reasoning

**Interviewer:**
Thanks. Suppose you are using an AI tool to summarize a large set of financial audit reports, and you notice the model is frequently generating contradictory figures. Based on the factors that cause hallucinations, explain how you would adjust your prompting strategy and model settings to improve the accuracy of these summaries.

**Candidate:**
I would give more clear prompts, since LLMs are only token readers and guessers, the more clear the prompt, that easiest it is for the LLM to give the real answer. Also, using RL, I could manage to make the LLM that sometimes it can not know the answer and admit it, instead of hallucinating.

**Feedback:**
## Interview feedback

**Overall:** The candidate demonstrates a basic awareness of AI concepts but lacks the technical depth required to distinguish between standard LLMs and LRMs, or to apply specific mitigation strategies for hallucinations.

### Question-by-question

| # | Topic | Verdict |
| :--- | :--- | :--- |
| 1 | Large Reasoning Models (LRM) | Partly correct |
| 2 | Hallucinations | Partly correct |

### Strengths
*   The candidate correctly identifies that clear prompting is a valid method for reducing hallucinations.
*   The candidate understands the fundamental goal of LRMs in solving complex reasoning tasks.

### Knowledge gaps
*   **LRM Mechanism:** The candidate failed to mention the defining characteristic of an LRM: the "think before you talk" approach, which utilizes an internal chain of thought to plan and verify steps.
*   **Hallucination Mitigation:** The candidate suggested using Reinforcement Learning (RL) as a user-side strategy, which is not a method available to the user for adjusting model behavior in this context. They also missed the critical technical setting of "temperature" control.

### Incorrect answers
*   **Answer 1:** The candidate defined an LRM simply as an LLM trained to reason. *Correction:* An LRM is distinct because it predicts tokens by planning, weighing options, and checking calculations via an internal chain of thought before providing an answer.
*   **Answer 2:** The candidate suggested using RL to stop hallucinations. *Correction:* While RL is used during model training, a user should mitigate hallucinations by adjusting the "temperature" setting (lower for more conservative, accurate output) and using multi-shot prompting to provide clear patterns for the model to follow.

### What to review
*   **Large reasoning models (LRMs):** [https://www.youtube.com/watch?v=enLbj0igyx4](https://www.youtube.com/watch?v=enLbj0igyx4)
*   **Hallucinations:** [https://www.youtube.com/watch?v=cfqtFvWOfg0](https://www.youtube.com/watch?v=cfqtFvWOfg0)
