# Standardize Structured Logging with Context Propagation for Operational Observability: Logging Statements Proxy

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all logging implementations across proxy, GEP (Generic Event Processing), and operational modules. All new logging code MUST comply with these standards immediately upon acceptance.

## Context

- The codebase exhibits a consistent logging pattern across 7 critical operational files including proxy synchronization, privacy client, task receiver, trigger operations, path management, self-repair, and cleanup modules
- These modules handle sensitive operational workflows requiring detailed observability for debugging, auditing, and incident response
- The pattern emerged organically across different subsystems (proxy, GEP, ops) suggesting a recognized need for standardized logging practices
- Current implementation shows 86.06% confidence in pattern consistency, indicating strong architectural alignment but potential gaps in enforcement
- The logging pattern appears in public API contract contexts, suggesting it serves both internal debugging and external integration monitoring needs

## Problem Statement

Without standardized structured logging practices, operational teams face inconsistent log formats, missing contextual information, and difficulty correlating events across distributed components. This hampers debugging, incident response, compliance auditing, and system observability, particularly in critical paths like proxy synchronization, privacy operations, and automated repair workflows.

## Decision

1. MUST: All logging statements in proxy, GEP, and operational modules MUST include structured context fields (timestamp, module name, operation identifier, correlation ID where applicable)

## Policy Block

- MUST All logging statements in proxy, GEP, and operational modules MUST include structured context fields (timestamp, module name, operation identifier, correlation ID where applicable)

In scope:
- Proxy synchronization modules (inbound/outbound)
- GEP subsystem components (privacyClient, taskReceiver, paths)
- Operational automation modules (trigger, self_repair, cleanup)
- Public API contract implementations
- Background job processors and scheduled tasks

Out of scope:
- Third-party library internal logging (unless wrapped/adapted)
- Development-only debug utilities not deployed to production
- Performance profiling tools with specialized output formats
- Legacy modules scheduled for deprecation within current quarter

Exceptions:
- EX-001: Performance-critical hot paths where logging overhead exceeds 5% of operation time
- EX-002: Compliance requirements mandate specialized audit log formats incompatible with structured logging

## Rationale

- Pattern detection shows 86.06% confidence across 7 files spanning multiple subsystems, indicating organic adoption of a proven approach rather than isolated experimentation
- Consistent implementation in critical operational paths (proxy sync, privacy, self-repair) demonstrates the pattern's effectiveness for high-stakes observability requirements
- The pattern's presence in public API contracts suggests it successfully balances internal debugging needs with external integration monitoring
- Standardizing this pattern will reduce cognitive load for developers, improve log aggregation tooling effectiveness, and accelerate incident response times

## Consequences

Positive:
- Unified log format enables centralized log aggregation, search, and analysis across all operational subsystems
- Context propagation improves distributed tracing capabilities, reducing mean time to resolution (MTTR) for incidents
- Structured logging facilitates automated alerting, anomaly detection, and compliance reporting
- Standardized privacy redaction reduces risk of accidental sensitive data exposure in logs

Negative:
- Initial implementation effort required to retrofit existing modules not yet following the pattern (approximately 14% of codebase based on confidence score)
- Structured logging may increase log volume and storage costs compared to minimal text logging
- Performance overhead in high-throughput paths requires careful implementation with async buffering
- Developers must learn and consistently apply structured logging APIs and context propagation patterns

## Alternatives

- Minimal text-based logging with no standardization (rejected)
  Rejected because: Insufficient for debugging distributed systems; makes log aggregation and correlation nearly impossible; high MTTR during incidents
  When valid: Only acceptable for throwaway prototypes or single-file scripts with no production deployment
- Full distributed tracing framework (OpenTelemetry) with automatic instrumentation (deferred)
  Rejected because: Higher implementation complexity and infrastructure requirements; may be future enhancement but structured logging provides immediate value
  When valid: Consider for future adoption once structured logging baseline is established and tracing infrastructure is available
- Per-module custom logging with no cross-cutting standards (rejected)
  Rejected because: Creates inconsistent developer experience; prevents effective log aggregation; detected pattern shows natural convergence toward standardization
  When valid: Never valid for production code; acceptable only for isolated experimental modules

## Risks

- Performance degradation in high-throughput proxy and task processing paths due to logging overhead
  Mitigation: Implement asynchronous buffered logging; benchmark critical paths; use sampling for verbose debug logs; enforce R-46-006 compliance
  Owner: Platform Engineering Team
- Inconsistent adoption leading to fragmented observability across modules
  Mitigation: Automated linting and CI checks; provide shared logging library/utilities; include in code review checklist; track compliance metrics
  Owner: Engineering Team Leads
- Accidental logging of sensitive data despite redaction requirements
  Mitigation: Implement automated PII detection in CI pipeline; provide safe logging wrappers; conduct security training; regular log audits
  Owner: Security and Privacy Team

## Implementation Notes

- Create shared logging utility library with context propagation helpers and privacy redaction functions to reduce implementation burden
- Prioritize retrofitting the 7 detected pattern files as reference implementations, then expand to remaining modules
- Integrate structured logging validation into CI pipeline using grep/AST analysis to detect non-compliant logging patterns
- Provide code examples and migration guide for common logging scenarios (async operations, error handling, API boundaries)
- Configure log aggregation infrastructure to parse structured format before enforcing standards across all modules

## Continuation Context


Verify commands:
- grep -r "console\.log\|console\.error" src/proxy src/gep src/ops --exclude-dir=node_modules | wc -l | awk '{if ($1 > 0) exit 1}'
- grep -rE "logger\.(info|error|warn|debug)\(.*\{.*\}" src/proxy/sync src/gep src/ops | wc -l | awk '{if ($1 < 20) exit 1}'
- npm run lint:logging && npm test -- --grep 'logging compliance'

Accept when:
- All files in src/proxy/sync/, src/gep/, and src/ops/ use structured logging with context fields (no raw console.log statements)
- At least 20 instances of structured logger calls with object parameters detected across the 7 reference files
- Automated logging compliance tests pass in CI pipeline with 100% success rate

## Enforcement

- Verified by: Automated CI pipeline checks using grep patterns and AST analysis for logging compliance
- Verified by: Code review checklist item requiring structured logging verification
- Verified by: Monthly automated audit reports showing compliance percentage by module
- Violation handling: CI pipeline fails on detection of raw console.log/console.error in scope directories
- Violation handling: Code review blocks merge if structured logging standards not followed
- Violation handling: Non-compliant code flagged in technical debt backlog for remediation within sprint
- Exception process: Developer submits exception request via architecture review board ticket with justification
- Exception process: Performance exceptions require benchmark data showing >5% overhead
- Exception process: Approved exceptions documented in code comments with EX-XXX reference and expiration date
- Exception process: Exception registry maintained and reviewed quarterly for continued validity