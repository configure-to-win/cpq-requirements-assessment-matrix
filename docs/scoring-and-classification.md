[Back to README](../README.md) · [Open the Excel workbook](../template/cpq-requirements-assessment-matrix.xlsx) · [Use the interactive CPQ Requirements Assessment](https://configuretowin.com/resources/cpq-requirements-assessment)

# Scoring and classification

## Thresholds

| Constant | Value | Used for |
| --- | ---: | --- |
| Engineering threshold | 65% | Specialist product-configuration classifications |
| Core commercial boundary | 50% | Engineering-led versus combined classification |
| Core commercial threshold | 65% | Commercial CPQ classifications |
| Operating-model threshold | 65% | Connected commercial CPQ architecture |
| Governed quoting threshold | 40% | Governed quote management |
| Minimum commercial dimensions | 2 | Alternative governed-quoting trigger |

## Evaluation order

The workbook applies the first matching rule:

1. **Commercial CPQ + specialist product configuration** — engineering score is at least 65% and core commercial score is at least 50%.
2. **Specialist product configuration first** — engineering score is at least 65% and core commercial score is below 50%.
3. **Connected commercial CPQ architecture** — core commercial and operating-model scores are both at least 65%.
4. **Commercial CPQ** — core commercial score is at least 65%.
5. **Governed quote management** — core commercial score is at least 40%, or at least two of the first five dimension scores are at least 40%.
6. **Structured quoting requirements** — no earlier rule matches.

Order matters. For example, a high engineering score is evaluated before the general commercial thresholds because it raises a specific system-boundary question.

## Interpretation

These labels are scope hypotheses, not product recommendations:

- **Structured quoting requirements** suggests that the immediate need may be better structure and definition before a software category is selected.
- **Governed quote management** suggests meaningful control needs without automatically implying a broad CPQ implementation.
- **Commercial CPQ** suggests substantial commercial configuration, pricing, margin, approval, validation or output requirements.
- **Connected commercial CPQ architecture** adds material scale and integration needs.
- **Specialist product configuration first** suggests that engineering or technical configuration boundaries dominate the assessed scope.
- **Commercial CPQ + specialist product configuration** suggests that commercial and engineering needs are both material and may require coordinated systems.

## Sensitivity

A classification can change when a small number of high-weight answers cross a threshold. Review the underlying dimension scores and answers rather than treating the label as a definitive conclusion. Run separate assessments when quote types or business units have materially different operating models.

