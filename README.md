# CPQ Requirements Assessment Matrix

A free, vendor-neutral Excel workbook for assessing CPQ requirement intensity, defining system boundaries and turning workshop decisions into an evidence-based requirements matrix.

Use the workbook to prepare a CPQ software-selection process without assuming that every quoting problem belongs in one system or that the highest-scoring vendor is automatically the best fit.

## Get the workbook

- [Download the latest versioned release](https://github.com/configure-to-win/cpq-requirements-assessment-matrix/releases/latest)
- [Download the workbook from this repository](template/cpq-requirements-assessment-matrix.xlsx)
- [Use the interactive CPQ requirements assessment](https://configure.win/resources/cpq-requirements-assessment)
- [Read the background on CPQ software for complex B2B products](https://configure.win/cpq-software-for-complex-products)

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

## License

The workbook and original documentation are licensed under the [Creative Commons Attribution 4.0 International License](LICENSE.md).

Preferred attribution:

> CPQ Requirements Assessment Matrix by Configure to WIN  
> https://configure.win/resources/cpq-requirements-assessment  
> Licensed under CC BY 4.0.
