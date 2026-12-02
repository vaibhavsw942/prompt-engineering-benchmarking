# Prompt Engineering Benchmarking & Evaluation

A systematic evaluation of core prompt engineering techniques using **Google AI Studio** and **Gemma 4 26B (`gemma-4-26b-a4b-it`)** at `Temperature = 0`.

## Project Overview
This benchmark evaluates 29 test prompts across three core NLP tasks to measure how prompt structure, examples, and step-by-step reasoning cues impact Large Language Model (LLM) accuracy and output reliability.

## Summary of Experiments & Results

| Task | Technique | Test Cases | Accuracy / Success Rate | Key Observation |
| :--- | :--- | :---: | :---: | :--- |
| **Task 1: Sentiment Classification** | Zero-Shot | 10 | **90%** | Handled Hinglish sarcasm well; classified mixed sentiment as Neutral. |
| **Task 1: Sentiment Classification** | Few-Shot (4 Examples) | 10 | **90%** | Stabilized output format; edge cases require representative examples. |
| **Task 2: Math Reasoning** | Direct Prompting | 3 | **33.3%** | Arithmetic errors on multi-step percentage calculations without steps. |
| **Task 2: Math Reasoning** | Chain-of-Thought (CoT) | 3 | **100%** | Step-by-step reasoning eliminated calculation errors completely. |
| **Task 3: Structured Extraction** | JSON Schema Prompt | 3 | **100%** | Extracted `name`, `date`, and `amount` as clean, valid JSON. |

## Key Takeaways
- **Chain-of-Thought is critical for reasoning:** Adding `"Think step-by-step before giving the final answer"` boosted multi-step math accuracy from **33.3% to 100%**.
- **Explicit JSON constraints ensure pipeline readiness:** Defining exact schema keys and strict output rules produced 100% valid JSON across unstructured Hinglish inputs.
- **Few-Shot guides boundaries:** While Zero-shot handles straightforward and sarcastic sentiment accurately, Few-shot prompting enforces strict formatting and clarifies edge-case boundaries.

## Repository Contents
- `prompt_engineering_benchmarking_report.pdf` — Complete report with all 29 prompts, model outputs, comparison tables, limitations, and conclusions.
- [Full Google Doc Report](https://docs.google.com/document/d/1-sDQHih-qfNkYBYYFQapXLT4HndBpIQKHcd2wJatDe4/edit?usp=sharing)
