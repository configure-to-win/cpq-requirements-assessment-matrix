[Back to README](../README.md) · [Open the Excel workbook](../template/cpq-requirements-assessment-matrix.xlsx) · [Use the interactive CPQ Requirements Assessment](https://configuretowin.com/resources/cpq-requirements-assessment)

# Methodology

## Purpose

The model structures a CPQ scoping and requirements conversation. It separates requirement intensity, capability needs, system ownership and vendor evidence so that one score is not asked to answer four different questions.

## Assessment design

The assessment contains 24 questions across eight dimensions. Each dimension has:

- one primary question with weight **3**;
- one secondary question with weight **2**;
- one supporting question with weight **1**.

Answers map to numeric values:

| Answer | Value |
| --- | ---: |
| Not required | 0 |
| Helpful | 1 |
| Essential | 2 |

For question *i*:

`weighted answer = answer value × question weight`

For a dimension:

`dimension score = sum of weighted answers ÷ sum of maximum weighted scores`

Because the maximum answer value is 2 and the weights sum to 6, each dimension has a maximum weighted score of 12. Scores are displayed as percentages.

The workbook does not calculate a complete classification until all 24 questions have been answered.

## Summary scores

- **Overall requirements intensity** — mean of all eight dimension scores.
- **Core commercial score** — mean of the first five dimensions.
- **Operating-model score** — mean of Scale and operating model plus Data and integration.
- **Engineering-boundary score** — the Engineering configuration boundary dimension score.

## Classification

The classification is evaluated in a fixed order. See [Scoring and classification](scoring-and-classification.md) for the thresholds and interpretation.

The output describes the assessed scope. It is not a maturity level, market benchmark, vendor category verdict or architecture prescription.

## Requirements translation

The Requirements matrix contains 64 capabilities: eight per dimension. The linked assessment answer supplies an initial need level. A workshop override makes a deliberate divergence visible rather than silently replacing the assessment result.

Coverage and gap fields help teams distinguish a required capability from an actual implementation gap. Ownership, software-category boundaries and acceptance evidence are then documented separately.

## Vendor evaluation

Vendor scoring occurs only after requirements are validated. Evaluation weights are organisation-defined. Vendor responses and fit scores must be supported by evidence or a demonstration reference where practicable.

The model deliberately reports mandatory requirements not demonstrated, custom-development dependencies and open evidence items alongside the weighted score.

## Governance principle

Treat every calculated result as a prompt for review. Retain the decision rationale, scope definition, evidence and authorised exceptions needed to reproduce the conclusion.

