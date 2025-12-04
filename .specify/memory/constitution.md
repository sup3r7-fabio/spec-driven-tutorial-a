# <!--
# Sync Impact Report
# - Version change: template -> 1.0.0
# - Modified principles: placeholder-based template ->
#   I. Code Quality & Maintainability
#   II. Test-First & Automated Testing Standards
#   III. User Experience Consistency & Accessibility
#   IV. Performance & Resource Budgets
#   V. Observability, Simplicity & Responsible Versioning
# - Added sections: Cross-cutting Constraints & Non-Functional Requirements; Development Workflow, Reviews & Quality Gates
# - Templates inspected/updated: .specify/templates/plan-template.md (✅ updated), .specify/templates/tasks-template.md (✅ updated), .specify/templates/spec-template.md (⚠ updated guidance)
# - Follow-up TODOs: none (all placeholders replaced)
# -->

# Spec-Driven Tutorial Constitution

## Core Principles

### I. Code Quality & Maintainability (NON-NEGOTIABLE)

All delivered code MUST be readable, maintainable, and designed so future contributors can safely iterate.

Rules (testable and enforceable):

- All source code MUST pass the project's configured linters and formatters when verified by CI.
- Pull requests MUST include an implementation summary, a rationale for design choices, and an explicit complexity/migration note for large changes.
- Code MUST be modular, follow single-responsibility boundaries, and expose minimal public surfaces.
- Complexity increases MUST be justified in the PR and, when appropriate, split into smaller, reviewable changes.

Rationale: High code quality reduces review friction, decreases defect rates, and makes the codebase sustainable.
<!-- Example: Every feature starts as a standalone library; Libraries must be self-contained, independently testable, documented; Clear purpose required - no organizational-only libraries -->

### II. Test-First & Automated Testing Standards (NON-NEGOTIABLE)

Testing is a specification and safety net. Tests MUST be written first for new behavior and enforced in CI.

Rules (testable and enforceable):

- Developers MUST write tests for new functionality before implementation (TDD): tests should fail initially and then be made green by the implementation.
- Every PR MUST include appropriate tests: unit tests for logic, integration/contract tests for cross-component behavior, and end-to-end tests where user journeys require them.
- Coverage targets: critical modules MUST achieve >= 90% coverage; non-critical modules SHOULD target >= 70% coverage.
- Flaky tests are not allowed: any intermittent behavior MUST be fixed or removed with documented justification.
- CI pipelines MUST fail the build for failing tests; no merge without green tests unless an explicitly recorded and time-limited exception is approved by maintainers.

Rationale: Tests document expected behavior, prevent regressions, and enable safe refactors.
<!-- Example: Every library exposes functionality via CLI; Text in/out protocol: stdin/args → stdout, errors → stderr; Support JSON + human-readable formats -->

### III. User Experience Consistency & Accessibility (MUST)

User-facing interfaces MUST be consistent, accessible, and aligned with the project's interaction patterns.

Rules (testable and enforceable):

- UI components MUST follow the project's design system and documented interaction patterns.
- Accessibility baseline: user-facing features MUST meet WCAG 2.1 AA where applicable; any deviation MUST be documented and explicitly approved.
- Visual and interaction consistency MUST be verified via design review checklists and, when feasible, automated visual or interaction tests.
- Acceptance criteria in specs MUST include concrete user scenarios demonstrating UX expectations.

Rationale: Predictable and accessible UX reduces user friction, supports inclusion, and raises product quality.
<!-- Example: TDD mandatory: Tests written → User approved → Tests fail → Then implement; Red-Green-Refactor cycle strictly enforced -->

### IV. Performance & Resource Budgets (MUST)

Systems must meet measurable performance goals and adhere to resource budgets defined at planning time.

Rules (testable and enforceable):

- Every feature MUST define measurable performance goals in the plan (e.g., latency p95, throughput, memory or CPU budgets) and list relevant constraints.
- Any PR that affects a critical path MUST include benchmarks or show preserved baselines; regressions beyond agreed thresholds MUST block merge.
- Components with hard SLAs MUST include performance, stress, and regression tests in CI pipelines.

Rationale: Explicit performance goals protect user experience and ensure predictable operational behaviour.
<!-- Example: Focus areas requiring integration tests: New library contract tests, Contract changes, Inter-service communication, Shared schemas -->

### V. Observability, Simplicity & Responsible Versioning (MUST)

Keep designs simple and observable. Version intentionally and provide migration paths for breaking changes.

Rules (testable and enforceable):

- Services and libraries MUST emit structured logs and expose relevant metrics for troubleshooting.
- Telemetry, error budgets and key indicators MUST be defined in the plan and connected to the monitoring/alerting system.
- Avoid unnecessary complexity; every architectural decision that increases complexity MUST be justified in the design and reviewed.
- Follow semantic versioning for published APIs/components; breaking changes MUST be documented, communicated, and provided with a migration strategy.

Rationale: Observability shortens mean time to recovery, simplicity reduces risk, and clear versioning reduces downstream disruption.
<!-- Example: Text I/O ensures debuggability; Structured logging required; Or: MAJOR.MINOR.BUILD format; Or: Start simple, YAGNI principles -->

## Cross-cutting Constraints & Non-Functional Requirements

These non-functional constraints apply across the project and are part of constitutional gates.

- Security & Privacy: Code that handles sensitive or personal data MUST follow the project's security checklist and secret-management practices.
- Compliance: Any feature handling regulated data MUST include a documented compliance review and approval.
- Accessibility: User-facing changes MUST meet the accessibility bar defined in UX principles.
- Resilience & Recovery: Services MUST declare failure modes and include rollback/mitigation strategies for releases that affect availability.
<!-- Example: Technology stack requirements, compliance standards, deployment policies, etc. -->

## Development Workflow, Reviews & Quality Gates

The project enforces a gated workflow where automation and reviewers validate the Constitution rules.

Mandatory gates that MUST pass before merging (unless an approved exception exists):

- Formatting and lint checks.
- Unit tests, and the relevant integration/contract tests for the modified modules.
- Security analysis (static scans and dependency vulnerabilities).
- Performance/regression checks for performance-sensitive components.
- UX/Design sign-off and accessibility checklist for UI changes.

Exceptions MUST be documented in the PR and approved by two maintainers. Temporary exceptions are time-limited and require a remediation plan.

Every PR and release MUST include links to the relevant spec, test artifacts, performance baselines (when applicable), and an operational rollback plan.
<!-- Example: Code review requirements, testing gates, deployment approval process, etc. -->

## Governance

This Constitution is the source of truth for engineering standards in the Spec-Driven Tutorial repository. Non-negotiable principles are explicitly marked; other guidance is normative but may evolve.

Amendment procedure & versioning discipline:

1. Propose: Submit an amendment as a spec under `specs/constitution-amendments/<title>/spec.md` including the change, rationale, compatibility analysis, and required automation changes.
2. Review: PATCH-level edits (clarifications, wording) require two maintainer approvals and automated validation that no non-negotiable rule was relaxed.
3. MINOR changes (adding material guidance or new principle) require a public design discussion, adoption plan, and maintainer approval.
4. MAJOR changes (removing or materially changing a non-negotiable principle) require consensus, an explicit deprecation timeline (minimum 60 days), automation updates, and a migration strategy.

Enforcement & compliance:

- CI automation MUST codify the gates wherever technically feasible and report failures.
- Reviewers are expected to enforce the Constitution during reviews; maintainers MUST escalate repeated violations.
- Exceptions must be time-limited, documented, and include a remediation plan.

**Version**: 1.0.0 | **Ratified**: 2025-12-04 | **Last Amended**: 2025-12-04
