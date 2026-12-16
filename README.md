# AI-Assisted Commercial Loan OnBoarding Quality Control Starter Kit

Proof-of-work project demonstrating process analysis, Claude Skills, n8n orchestration, hybrid rules + AI review, and validation for Commercial Quality Control.

## What this shows
- Translating a manual loan boarding QC checklist into precise, reproducible logic
- Hybrid design: deterministic rules first, Claude Skill for synthesis and exceptions
- Explicit human-review posture (automation prepares evidence; humans make final calls)
- Validation against representative cases and audit-friendly structured output
- Documentation suitable for handoff

## Stack
- Claude Skills (procedural knowledge + structured output)
- n8n (orchestration, rules, logging, routing)
- Synthetic commercial loan data only

## Quick start
1. Review `docs/process-analysis.md`
2. Load the Claude Skill from `skills/loan-boarding-qc/`
3. Import `workflows/loan-boarding-qc-n8n.json` into n8n
4. Run against files in `data/` and compare to `validation/expected-outcomes.md`

## Human-review posture
This workflow never makes the final QC disposition. It produces structured observations, cites evidence, and routes exceptions for human review.
