# CPQ Requirements Assessment Matrix

Use this free, vendor-neutral Excel workbook to prepare a CPQ software selection. Assess 24 requirements across eight capability dimensions, then use the 64-capability matrix to document gaps, system ownership and the evidence vendors need to provide.

## Get the workbook

- [Download the Excel CPQ Requirements Assessment Matrix](https://github.com/configure-to-win/cpq-requirements-assessment-matrix/releases/latest)
- [Preview the Excel requirements matrix on GitHub](template/cpq-requirements-assessment-matrix.xlsx)
- [Use the interactive CPQ Requirements Assessment](https://configuretowin.com/resources/cpq-requirements-assessment)
- [Read the CPQ requirements workbook guide](docs/workbook-guide.md)

## What the workbook contains

| Worksheet | Purpose |
| --- | --- |
| Assessment | Answer 24 questions across eight capability dimensions and calculate requirement-intensity scores. |
| Requirements matrix | Translate the assessment into 64 capabilities, gaps, owners, priorities and acceptance evidence. |
| Architecture boundaries | Document systems of record, handoffs, validation ownership, failure handling and audit evidence. |
| Vendor scorecard | Evaluate vendor claims against requirements, demonstrations, mandatory status and organisation-defined weights. |
| Scenario library | Compare three fictional use cases with the same questions and scoring method. |
| Implementation checklist | Track 35 readiness decisions from scope definition through controlled release. |
| Worked example | Review a fictional configurable-industrial-equipment example across assessment, requirements, architecture and vendor evidence. |
| Definitions | Review controlled terms, answer values, scoring mechanics, classifications and software-category boundaries. |

## Eight assessment dimensions

1. Offer structure and configuration
2. Pricing complexity
3. Cost and margin control
4. Approval and governance
5. Validation and customer-ready output
6. Scale and operating model
7. Data and integration
8. Engineering configuration boundary

Each dimension contains three questions with weights of 3, 2 and 1. Answers map to **Not required = 0**, **Helpful = 1** and **Essential = 2**. A dimension score is its weighted answer total divided by its maximum possible weighted score.

The workbook keeps four different decisions separate:

- how intense the requirements are;
- which capabilities are needed;
- which system should own each capability or data object;
- what evidence a vendor must provide.

See [Methodology](docs/methodology.md) for the complete calculation and classification order.

## Recommended workflow

1. Define the quote types, business outcomes and exclusions that are in scope.
2. Complete all 24 questions in **Assessment**.
3. Review the eight dimension scores and scope classification as discussion prompts.
4. Validate the linked capabilities in **Requirements matrix** during a cross-functional workshop.
5. Record current coverage, gaps, owners, priorities and testable acceptance evidence.
6. Define systems of record and process handoffs in **Architecture boundaries**.
7. Use the validated requirements in **Vendor scorecard** rather than scoring generic feature claims.
8. Track unresolved decisions and delivery evidence in **Implementation checklist**.

Detailed instructions are available in the [Workbook guide](docs/workbook-guide.md).

## Test commercial CPQ requirements with a representative quote

If company-specific pricing, validation and approvals are in scope, use one representative quote to test how those capabilities work together. Use the same inputs and expected outcomes for each vendor, and record what the vendor demonstrates in the Vendor scorecard.

- **R06 — Rebates and off-invoice adjustments.** Change a customer rebate and check whether it flows through to the expected quote result. See how Configure to WIN supports [custom pricing calculations](https://configuretowin.com/custom-cpq-pricing-calculations).
- **R08 — Margin and floor-price checks.** Enter a quote line below the applicable floor price and verify which condition matched and what outcome it produced. See [configurable quote validation rules](https://configuretowin.com/configurable-cpq-quote-validation-rules).
- **R10 — Approval triggers.** Change a discount or calculated margin so that it crosses your policy threshold. Verify whether review is required and which group receives it. See [configurable quote approval rules](https://configuretowin.com/configurable-cpq-quote-approval-rules).

Use the Architecture boundaries worksheet to record which systems own technical product validity, CAD or BOM logic, and which system owns commercial pricing, validation and approvals.

## Documentation

- [Workbook guide](docs/workbook-guide.md)
- [Methodology](docs/methodology.md)
- [Scoring and classification](docs/scoring-and-classification.md)
- [Architecture and vendor evaluation](docs/architecture-and-vendor-evaluation.md)
- [Definitions](docs/definitions.md)
- [Worked example](docs/worked-example.md)
- [Limitations](docs/limitations.md)

## Important limitations

This workbook is a planning aid. It is not a market benchmark, vendor recommendation, implementation guarantee, formal RFP, security assessment or substitute for legal, financial, technical or procurement review. Scores describe the answers entered for the defined scope; they do not measure organisational maturity or predict project success.

Review [Limitations](docs/limitations.md) before using the output in a software-selection or investment decision.

## Version

Current release: **1.0.0**.

See [CHANGELOG.md](CHANGELOG.md) for release history.

## About Configure to WIN

[Configure to WIN](https://configuretowin.com/) provides configurable CPQ for B2B teams with complex pricing calculations and approval requirements.

Explore [configurable CPQ for complex B2B pricing](https://configuretowin.com/custom-cpq-software-for-complex-pricing) to see how your own calculation models can drive quote validation and approval rules.

## License

The workbook and original documentation are licensed under the [Creative Commons Attribution 4.0 International License](LICENSE.md).

Preferred attribution:

> CPQ Requirements Assessment Matrix by Configure to WIN  
> https://configuretowin.com/resources/cpq-requirements-assessment  
> Licensed under CC BY 4.0.
