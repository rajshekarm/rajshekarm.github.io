---
title: Feedback Functions: Scaling LLM Evaluations Programmatically
date: 2026-11-28
summary: Scaling Evaluations.
tags: AI, RAG, LLM Correctness, 
---


# 

*Moving from manual validation to continuous evaluation in production-grade RAG applications.*

## The challenge with evaluating LLM applications

Building a RAG application is one thing. Knowing whether it's consistently performing well is an entirely different challenge.

Early in development, we ask a few questions, inspect the retrieved documents and review the answers manually. This works for 10 or 20 test cases. But what happens when an application handles thousands of queries every day?

We cannot manually review every response. This is where feedback functions come into the picture.

## What are feedback functions?

A feedback function is a reusable evaluator that takes information from an application run and returns a measurable assessment. It could be a Python rule, a specialized classifier, or an LLM acting as a judge.

Think of feedback functions as the evaluation layer of an AI application. Traditional unit tests check deterministic behavior. Feedback functions can also assess questions that are harder to express as exact assertions: is this answer relevant, faithful to the evidence, or complete?

```text
User query
    |
Retriever --> Retrieved context
    |              |
    v              v
Generator --> Generated answer
    |
Feedback functions
    |
Scores, explanations, alerts and regression reports
```

## Start with a simple Python feedback function

Not every evaluation needs an LLM. Suppose the application must return a non-empty answer.

```python
def non_empty_answer(answer: str) -> float:
    return float(bool(answer.strip()))


print(non_empty_answer("Employees get 20 vacation days."))
# 1.0

print(non_empty_answer("   "))
# 0.0
```

This is cheap, deterministic and easy to run against every response. Of course, it tells us nothing about factual accuracy. That's where semantic evaluations become useful.

## Evaluating the RAG triad with TruLens

For RAG, I like to separate retrieval quality from generation quality.

| Feedback function | Inputs | Question it answers |
| --- | --- | --- |
| Context relevance | Query + retrieved chunks | Did we find useful evidence? |
| Groundedness | Context + answer | Are the claims supported by the evidence? |
| Answer relevance | Query + answer | Did we answer the actual question? |

Let's walk through a concrete example. The user asks how many vacation days employees get. The retriever returns a policy stating that employees get 20 days annually.

We want an evaluator to check the relationship between the question, policy and generated answer. TruLens provides these evaluators through its provider interface.

Install the packages and set OPENAI_API_KEY in your environment before running:

```bash
pip install trulens trulens-providers-openai numpy
```

```python
from statistics import mean
from trulens.providers.openai import OpenAI

judge = OpenAI(model_engine="gpt-4.1-mini")

question = "How many vacation days do employees get?"
chunks = [
    "Employees receive 20 paid vacation days annually.",
    "Employees are eligible for health insurance."
]
answer = "Employees receive 20 paid vacation days per year."

context_scores = [
    judge.context_relevance(question, chunk)
    for chunk in chunks
]

groundedness, explanation = (
    judge.groundedness_measure_with_cot_reasons(
        "\n".join(chunks), answer
    )
)
answer_relevance, _ = judge.relevance_with_cot_reasons(
    question, answer
)

scores = {
    "context_relevance": mean(context_scores),
    "groundedness": groundedness,
    "answer_relevance": answer_relevance,
}
print(scores)
print(explanation)
```

One possible result (illustrative, not measured):

```python
{
    "context_relevance": 0.50,
    "groundedness": 1.00,
    "answer_relevance": 1.00
}
```

Why is context relevance lower? Because one retrieved chunk is unrelated to the question. The answer can still be fully supported by the other chunk. This is precisely why we evaluate the three dimensions separately instead of assuming they rise and fall together.

## Connecting feedback functions to application traces

In a real application, manually passing the question, documents and answer to every evaluator doesn't scale very well. Instrumentation captures these values during a run, and selectors map them to evaluator arguments.

```python
import numpy as np
from trulens.core import Metric, Selector

context_metric = Metric(
    name="Context Relevance",
    implementation=judge.context_relevance,
    selectors={
        "question": Selector.select_record_input(),
        "context": Selector.select_context(collect_list=False),
    },
    agg=np.mean,
)

groundedness_metric = Metric(
    name="Groundedness",
    implementation=judge.groundedness_measure_with_cot_reasons,
    selectors={
        "source": Selector.select_context(collect_list=True),
        "statement": Selector.select_record_output(),
    },
)

answer_metric = Metric(
    name="Answer Relevance",
    implementation=judge.relevance_with_cot_reasons,
    selectors={
        "prompt": Selector.select_record_input(),
        "response": Selector.select_record_output(),
    },
)

metrics = [context_metric, groundedness_metric, answer_metric]
```

These definitions assume your app has been instrumented to expose its input, output and retrieval spans. Pass the metrics into the appropriate TruLens recorder for your framework.

Notice the difference between collect_list=False and collect_list=True. Context relevance is evaluated per retrieved chunk and averaged; groundedness considers the collected evidence together.

## From one test case to a regression suite

Once we can evaluate a single run, scaling is largely an engineering problem: collect a representative dataset, run the same evaluators, aggregate the results and investigate regressions.

```python
def evaluate_batch(records):
    if not records:
        raise ValueError("No evaluation records")

    results = []
    for record in records:
        q = record["question"]
        a = record["answer"]
        chunks = record["contexts"]

        if not chunks:
            raise ValueError("Handle no-context cases separately")

        context = mean(
            judge.context_relevance(q, c) for c in chunks
        )
        grounded, _ = judge.groundedness_measure_with_cot_reasons(
            "\n".join(chunks), a
        )
        relevant, _ = judge.relevance_with_cot_reasons(q, a)

        results.append({
            "context_relevance": context,
            "groundedness": grounded,
            "answer_relevance": relevant,
        })

    return {
        metric: mean(row[metric] for row in results)
        for metric in results[0]
    }
```

This batch evaluator can support CI regression checks, prompt experiments, retrieval experiments and offline evaluation. In production, add bounded concurrency, timeouts, retries, error reporting and evaluation cost limits.

## What I watch for in production

- **Low context relevance:** Investigate chunking, embedding quality, filters and reranking.
- **High context relevance but low groundedness:** Investigate prompting, evidence synthesis and unsupported claims.
- **High groundedness but low answer relevance:** Investigate whether the response actually addresses the user's intent.
- **Missing evidence:** Measure appropriate abstention separately.
- **High averages with poor individual results:** Track low-score rates and slices by query type, not just the mean.

An LLM judge is not ground truth. Calibrate evaluators against a human-reviewed dataset, version judge prompts and models, protect sensitive data, and treat thresholds as application-specific. A score of 0.8 isn't automatically acceptable simply because it looks high.

For production traffic, inexpensive deterministic checks may run on every request while semantic evaluators run asynchronously on a representative sample. This keeps the user-facing latency and evaluation budget manageable.

## Final thoughts

The real value of feedback functions isn't that they eliminate human judgment. It's that they let us encode evaluation criteria, apply them repeatedly and identify failures at a scale manual review cannot achieve.

I think of them as part of the engineering feedback loop: define quality, measure it, understand failures, improve the application and measure again.

A RAG application becomes easier to improve once we can distinguish a retrieval problem from a generation problem. Feedback functions give us that visibility.

---

### References

- [TruLens — Feedback Functions](https://www.trulens.org/getting_started/core_concepts/feedback_functions/)
- [TruLens — Quickstart](https://www.trulens.org/getting_started/quickstarts/quickstart/)
- [TruLens — Feedback Selectors](https://www.trulens.org/component_guides/evaluation/feedback_selectors/)
- [TruLens — Running metrics with your app](https://www.trulens.org/component_guides/evaluation/running_feedback_functions/with_app/)

Code examples follow the documented Metric/Selector API. Live judge calls require an API key and were not executed for this article.
