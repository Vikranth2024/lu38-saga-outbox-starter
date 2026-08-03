# LU38 — Saga and Outbox Starter Template

This repository contains the template for the LU38 saga and outbox design assignment.

## Contents

```
lu38-saga-outbox-starter/
├── README.md
├── design/
│   └── design-template.md       ← fill in all five sections
└── diagrams/
    └── saga-template.drawio     ← complete in draw.io and export as image
```

## How to use

1. **Open `diagrams/saga-template.drawio`** in [draw.io](https://app.diagrams.net/)
2. Complete the saga diagram: add failure paths, compensation arrows, outbox, and relay
3. Export the completed diagram as PNG or PDF
4. **Open `design/design-template.md`** and fill in all five sections
5. Combine diagram + written sections into a single PDF (max 4 pages)
6. Upload the PDF to the assignment submission portal

## draw.io Diagram Requirements

Your diagram must show:
- All four services with clear boundaries
- Success path (left to right)
- Failure path at each step
- Compensation arrows (right to left where applicable)
- Outbox table (local to owning service)
- Relay process and broker

Use plain rectangles, arrows, and short labels. White/grey background. No decorative colours.

## Submission

**PDF upload only. Do not submit a PR or repository URL.**

Page 1 must be your completed draw.io diagram.
