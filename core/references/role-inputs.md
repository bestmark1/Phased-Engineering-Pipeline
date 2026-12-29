# Role inputs — resolve before dispatch

The configuration table in `references/pipeline-core.md` lists project settings, not every prompt interpolation.
Read the approved request/artifacts and repository; do not interview the owner for values
already present. Substitute literal values before sending a role prompt. Missing material
input means stop that role and name the gap; do not let a placeholder act as a requirement.
Optional inputs get an explicit `none / not applicable: reason`, not fabricated content.

| Input | Source |
|---|---|
| CURRENT_DATE | Observed current date for the report, not a guessed placeholder |
| PROJECT_DESCRIPTION | Owner's request + approved Narrative/PRD; preserve the original request verbatim in a separate brief block |
| DOMAIN_RESEARCH | Existing research notes, or no research needed with reason |
| PRD_SUMMARY, PRD_CONTENT | Approved PRD (in existing-system: the scenario's approved delta PRD — framing only, criteria live in INDEX); summaries preserve active AC/QR IDs, constraints and non-goals; full document remains accessible |
| PRD_ACCEPTANCE_CRITERIA | Active AC/QR from the requirement source in `references/specs-contract.md` (PRD only before a new product's first Released; otherwise `specs/INDEX.md`), retired rows excluded |
| ACTIVE_CRITERIA, active AC/QR (any role) | new-product: PRD until the first Released, then `specs/INDEX.md`; existing-system: `specs/INDEX.md` from the Product delta on, regardless of Released or PRD. See `references/specs-contract.md` |
| QA blind-pass inputs | Active AC, snapshot SHA, run instruction, test credentials/data only — no source, diff, reports, outputs or prior findings (`references/qa-prompt.md`) |
| INTEGRATION_REQUIREMENTS, FUTURE_EXTENSIBILITY | Approved PRD + architecture decisions; no speculative extension points |
| TECH_STACK_DETAIL | Existing manifests/lockfiles + approved stack decisions |
| SYSTEM_COMPONENTS, CORE_INTERFACES | Existing architecture when available; otherwise scoped draft proposals from the Architect, not extra owner questionnaires |
| ARCHITECTURE_SUMMARY | Approved ARCHITECTURE.md + CONSTITUTION.md; full documents remain accessible |
| IMPLEMENTATION_PLAN | Approved full implementation plan |
| CURRENT_PHASE, PHASE_DESCRIPTION, PHASE_REQUIREMENTS, FILES_TO_CREATE | Active plan/phase-registry entry; expected files are not an intent whitelist |
| CODE_TO_REVIEW, IMPLEMENTED_FILES_LIST | Actual diff and changed-file inventory of the recorded snapshot, plus callers/shared utilities; not only Developer's report |
| CHECK_SCOPE | `product` or `full` from the flow |
| ARTIFACTS_CONTENT | Versioned input set appropriate for CHECK_SCOPE |
| PROJECT_NAME, PIPELINE_MODE, CHANGE_TARGET, TECH_STACK, QUALITY_RULES, INTERFACE_STYLE, DOCS_URL | Project settings in `references/pipeline-core.md` + approved decisions |
| BUILD_COMMAND, RUN_COMMAND, TEST_COMMAND, LINT_COMMAND, TYPECHECK_COMMAND, QUALITY_COMMAND, ROLLBACK_COMMAND, EVAL_COMMAND | Repository scripts/tooling and approved plan; no guessed commands; applicability/pending state follows gate-policy.md |
| STRICT_MODE, DEFAULT_REVIEW_DEPTH | Explicit project setting or documented defaults: true and medium |
| REVIEW_DEPTH | This slice's depth from the approved plan/phase registry (never below DEFAULT_REVIEW_DEPTH); Low/Medium = one combined SOLID+SRE review |
| SPECS_DIR, STATE_FILE, INITIATIVE_DIR | Project settings (`references/pipeline-core.md`): where executable specs + INDEX, run state and initiative artifacts live |
| SKILL_ROOT | Absolute path on disk to the installed skill package directory for the active pipeline (e.g. `~/.local/share/herdr-skills/development/new-product-pipeline`), used so role agents running in the target project root can open package `references/` and `scripts/` directly |

Except for `qa-blind`, the coordinator attaches snapshot identity, required gates/check
outputs, approvals, exceptions and previous findings. Never attach secrets or identify the
author to reviewers. For `qa-blind` the input list above is exhaustive. Provide only the
active AC text in `ACTIVE_CRITERIA`, mark withheld inputs `withheld (blind pass)` and use
the single-line pipeline context block in `references/qa-prompt.md`.

## Pipeline context block — paste into every role brief

Role prompts are shared by both pipelines and do not know which one is running. A role agent
sees only its brief, so the coordinator fills this block for every role except `qa-blind`.
Without it a role follows generic defaults that contradict the pipeline (trial findings F5–F7,
seam audit G1–G19).

Fill PIPELINE with the new-product mode and release stage or the existing-system step.
Set SKILL_ROOT to the absolute path of the installed skill package directory, and render
ROLE_REFERENCES as full paths under `{{SKILL_ROOT}}/references/...` (parity and entry OBS
rules for existing-system, quality profile for new-product as applicable). Use the approved
requirement source, gate IDs and permitted paths. EXTRA_INPUTS names only the materials this
role needs, such as the archaeology report.

```text
PIPELINE CONTEXT (overrides the generic prompt where they differ)
- Pipeline: {{PIPELINE}}.
  Phase/row numbers in the prompt that belong to the other pipeline (e.g. 0a, 0c, 2a) do not apply;
  state lives in {{STATE_FILE}}.
- Skill package root: {{SKILL_ROOT}} (resolve every references/... and scripts/... pointer in this prompt against this directory, not the project root).
- Requirement source: {{REQUIREMENT_SOURCE}} ({{SKILL_ROOT}}/references/specs-contract.md). Take AC/QR only from it.
  At initiative completion no row may remain planned (check_index --final).
  In existing-system the delta PRD is framing only; its stories need no AC of their own.
- INDEX statuses: active = needs its spec/evidence now; planned = spec arrives in a later slice (no spec yet,
  no label yet); retired = ignore. OBS-n rows = observed current behavior, a safety net, not a requirement:
  exclude them from QA criteria lists, coverage and blind-pass inputs; they change only through an owner
  OBS decision and the parity gate.
- Specs ({{SPECS_DIR}}): label = string literal starting with req: followed by the ID in a test name/tag/marker — never a comment
  or docstring; black box through public entry points; fakes only for external dependencies; run under the
  hermetic guard; a characterization spec never sets the value it characterizes.
- Gates of this slice/run: {{REQUIRED_GATES}}. Receipt schema 2 ({{SKILL_ROOT}}/references/receipt-contract.md).
- This role may write: {{WRITE_PATHS}}. docs/ writes need the step-0 permission (existing-system).
- Slices: existing-system slice 1 = characterization (OBS specs + parity baseline, no behavior change,
  exempt from the user-visible-outcome rule); every later slice touching the scenario carries `parity`.
- Pipeline-specific references this role must load: {{ROLE_REFERENCES}}.
- Extra inputs: {{EXTRA_INPUTS}}.
```

Before dispatch, inspect the rendered brief for remaining template tokens. This final check is
mechanical: `python3 <skill-root>/scripts/validate_gate.py --prompt brief.txt`.
A clean result proves only that tokens were resolved, not that the brief is complete.
