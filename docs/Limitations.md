![Version 3.0.0](https://img.shields.io/badge/Version-3.0.0-green.svg)
[![Forever Healthy](https://img.shields.io/badge/(c)_2026-Forever_Healthy-573D7D.svg)](https://forever-healthy.org)


# Limitations of AI & AI4L

While using AI & AI4L represents a significant advancement in creating evidence reviews and provides much-needed transparency on the interventions in question, it is important to be aware of their limitations.


### A clean audit can still miss issues

Due to the heuristic nature of AI, an audit may pass without identifying all issues in the document, even after multiple passes.


### A 100% pass rate means the document passed the checklist, not that every claim is medically correct

AI4L's audits are based on an extensive checklist of criteria, and a 100% pass rate indicates that the document has met all the criteria on the checklist.

However, this does not necessarily mean that every claim in the document is medically correct or that there are no issues at all. The checklist may not cover every possible issue, and nuances or complexities in medical information may not be captured by it. Therefore, while a clean audit is a positive indicator, it does not guarantee that the document is free of errors or inaccuracies.


### Access to sources can affect audit quality

The Evidence MCP retrieves the papers, drug labels, trial records, and web pages an audit needs, but not every source can be reached. A paper behind a paywall is available as an abstract only; a claim that the abstract does not state is then reported as unverifiable instead of being checked. A page behind a bot wall may not load at all and is reported as such.


### Claim verification depends on a decision model

Each claim is checked against its source by a separate decision model. If none is configured, the audit skips the claim verification and says so. Where it runs, it is itself an AI judgment and can be wrong in both directions.


### Model quality varies significantly

We found tremendous variability in the quality of reviews, audits, and fixes across models. This is a critical consideration when using AI4L, as the choice of model can significantly impact the results. 

For the experience with individual models see the [discussions section](https://github.com/forever-healthy/AI4L/discussions/categories/models) and our general findings in [Lessons Learned](Lessons-Learned.md).


### Evidence Reviews support judgment and do not replace medical care

AI4L's evidence reviews are designed to support informed decision-making and provide transparency on the interventions in question. However, they are not a substitute for professional medical advice, diagnosis, or treatment. Always seek the advice of your physician or other qualified health provider with any questions you may have regarding a medical condition.
