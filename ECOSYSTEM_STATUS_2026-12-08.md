# ArgLearn — Ecosystem Status

Date: 2026-12-08
Status: GOVERNED COMPONENT — CURRENT FUNCTIONAL V1 INTEGRATION CANDIDATE CI-VERIFIED

## Architectural role

ArgLearn remains the evidence-driven learning, analysis, discovery and experiment component. It has epistemic autonomy within authorized operations, not constitutional authority. It cannot modify ArgCore mandates, silently change Arg runtime behavior or bypass Governor/ArgCore controls.

## Current integration

The original ARG Functional v1 candidate is Kelziejordan/Arg PR #143:

- Candidate head: 10200da23b5fc2a67d85df0c018459e8f5efb226
- State: OPEN / DRAFT / UNMERGED
- Arg PR #143 pins ArgLearn to exact commit d129803e6ef09920c47b8a3d8550e84bb97c1ff7 in its dependency declaration/lockfile as reconciled during candidate audit.
- Four required ARG workflows passed on that exact candidate head on 2026-12-08:
  - Arg Orchestration CI: run 48122965830 — SUCCESS, including PostgreSQL integration.
  - ArgOS Memory Lifecycle: run 48122965912 — SUCCESS.
  - ArgOS Proof Spine: run 48122966094 — SUCCESS.
  - Arg B1 Denial Boundary: run 48122966020 — SUCCESS.
- The candidate persists execution-time runtime/environment provenance in TCS intent. Recovery uses that durable provenance; legacy records without it are quarantined rather than assigned the current runtime's environment.
- This is integration CI evidence for the candidate, not a claim that ArgLearn's default branch is the deployed dependency or that production behavior is proven.

## Functional v1 recovery scope

Automatic recovery/resume is explicitly excluded from Functional v1. Ambiguous external effects remain fail-closed; no automatic replay is authorized. Knowledge Vault observation reconciliation is limited to completed TCS evidence with persisted execution-time provenance.

## Remaining boundaries

- Fresh independent Codex review of Arg PR #143: requested against exact head 10200da23b5fc2a67d85df0c018459e8f5efb226; pending.
- Full autonomous adaptive learning across the complete canonical lifecycle: NOT PROVEN.
- Production deployment, production database state, live provider calls and live economic operation: NOT AUTHORIZED.
- ARG-X / ArgLearn-X remains a separate experimental system and must not be conflated with this repository.

## Authority and scope

ArgLearn findings remain proposals until accepted through the governed Arg runtime and constitutional contracts. No ArgLearn source or runtime behavior is changed by this status record.

## Disposition

Preserve ArgLearn's role and exact dependency provenance. Continue ARG Functional v1 closure in Arg; do not expand ArgLearn or ARG-X scope as a substitute for closing the current acceptance gates.
