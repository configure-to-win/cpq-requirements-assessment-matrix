[Back to README](../README.md) · [Open the Excel workbook](../template/cpq-requirements-assessment-matrix.xlsx) · [Use the interactive CPQ Requirements Assessment](https://configuretowin.com/resources/cpq-requirements-assessment)

# Architecture boundaries and vendor evaluation

## Why boundaries come before vendor scoring

A CPQ selection can fail when capability ownership is assumed rather than decided. Customer data, product masters, costs, prices, valid configurations, approvals, documents and order-release data may belong to different systems.

The workbook therefore asks two separate questions:

1. Which capability is required?
2. Which system or role should own the corresponding data or decision?

## Architecture register

For each data or decision object, record:

- business owner;
- system of record;
- source and consuming systems;
- direction and event or frequency;
- validation owner;
- failure handling;
- audit evidence;
- open decisions and notes.

The five-stage process flow—Scope, Configure, Price, Approve and Release—helps expose handoffs. It does not imply that CPQ must own every stage.

## Vendor evidence

Use validated requirement IDs in the Vendor scorecard. Record what the vendor claims and what was actually evidenced or demonstrated. Evidence may include a scripted demonstration, configuration proof, technical documentation, reference architecture, test result or written exception.

Keep these fields distinct:

- **Vendor response** — the proposed way the requirement will be met;
- **Fit score** — the organisation's controlled evaluation value;
- **Evidence reference** — where supporting evidence can be found;
- **Demonstration result** — what was observed;
- **Risk or exception** — unresolved exposure or authorised deviation.

## Decision safeguards

- Do not compare vendors against unvalidated generic feature lists.
- Do not treat “available via customization” as equivalent to demonstrated standard capability.
- Do not let a high total score hide a mandatory requirement that was not demonstrated.
- Evaluate implementation, security, commercial, legal and operational risks outside this workbook where appropriate.
- Keep reviewer names and evidence references sufficiently clear for a later audit or decision review.

