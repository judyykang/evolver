# Standardize Structured Logging with Consistent Format Across Operational Components: Log Entries Include

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all logging implementations in operational scripts, proxy components, GEP modules, and ops utilities. All new logging code MUST comply with these standards.

## Context

- The codebase contains operational scripts (generate_history.js, validate-suite.js, human_report.js) and core operational modules (trigger.js, self_repair.js, cleanup.js) that require consistent logging for debugging and monitoring
- Pattern detected across 10 files with 87.24% confidence indicates a standardized logging approach has emerged organically in proxy synchronization, GEP privacy clients, task receivers, and operational utilities
- Distributed system components (proxy/sync/inbound.js, gep/taskReceiver.js, gep/privacyClient.js) require structured logging for tracing requests across service boundaries
- Operational maintenance scripts need consistent log output formats for automated parsing, alerting, and troubleshooting workflows
- The signature 7099aad0873ebd56049ed37654eb2e94 represents a specific logging pattern implementation that has been consistently applied across critical operational paths

## Problem Statement

Without standardized logging practices, operational components produce inconsistent log formats that hinder debugging, monitoring, and automated log analysis. This creates challenges in tracing issues across distributed components, correlating events, and building reliable alerting systems. The lack of structured logging standards increases mean time to resolution (MTTR) and reduces operational visibility.

## Decision

1. MUST: Log entries MUST include a component identifier that clearly indicates the source module (e.g., 'proxy.sync.inbound', 'gep.taskReceiver', 'ops.trigger')

## Policy Block

- MUST Log entries MUST include a component identifier that clearly indicates the source module (e.g., 'proxy.sync.inbound', 'gep.taskReceiver', 'ops.trigger')

In scope:
- All JavaScript/Node.js operational scripts in /scripts directory
- All proxy synchronization modules under /src/proxy
- All GEP (Generic Event Processing) modules under /src/gep
- All operational utilities under /src/ops (trigger, self_repair, cleanup)
- Any new modules that handle request processing, background jobs, or system maintenance

Out of scope:
- Third-party library logging (though integration adapters should conform)
- Development-only debug utilities not deployed to production
- Legacy modules scheduled for deprecation within 6 months
- Client-side browser logging (covered by separate ADR)

Exceptions:
- EXC-001: Performance-critical hot paths where structured logging overhead is measured to exceed 5% of execution time
- EXC-002: Emergency hotfixes where immediate deployment is required to restore service

## Rationale

- Pattern detected with 87.24% confidence across 10 files indicates this logging approach has proven effective in practice and has been naturally adopted by the development team
- Consistent logging across operational components (scripts, proxy, GEP, ops utilities) enables efficient troubleshooting and reduces MTTR by providing predictable log formats
- Structured logging with correlation IDs is essential for distributed tracing in systems with proxy layers, event processing pipelines, and asynchronous task receivers
- Standardization reduces cognitive load for engineers debugging issues across multiple components and enables automated log analysis and alerting

## Consequences

Positive:
- Improved operational visibility with consistent log formats enabling automated parsing and analysis across all components
- Reduced mean time to resolution (MTTR) through better correlation of events across distributed components using correlation IDs
- Enhanced security posture by enforcing PII redaction and sensitive data handling in logging standards
- Easier onboarding for new engineers with predictable logging patterns and clear component identification

Negative:
- Initial refactoring effort required to standardize logging in existing modules that don't conform to the pattern
- Slight performance overhead from structured logging compared to simple string concatenation (typically <1% in most cases)
- Increased log volume when using JSON format may require additional storage capacity in log aggregation systems
- Learning curve for developers accustomed to ad-hoc console.log debugging patterns

## Alternatives

- Use console.log with unstructured string messages throughout the codebase (rejected)
  Rejected because: Unstructured logging makes automated parsing impossible, hinders distributed tracing, and significantly increases debugging time in production incidents
  When valid: Only acceptable for local development debugging that never reaches production
- Adopt a heavyweight enterprise logging framework (e.g., Log4j-style with complex configuration) (rejected)
  Rejected because: Adds unnecessary complexity and dependencies for Node.js environment; the detected pattern shows a lightweight structured approach is sufficient
  When valid: May be reconsidered if compliance requirements mandate specific logging framework features
- Implement separate logging standards for each subsystem (scripts, proxy, GEP, ops) (rejected)
  Rejected because: Fragmented logging standards prevent correlation across components and increase operational complexity
  When valid: Only if subsystems are completely isolated with no interaction or shared infrastructure

## Risks

- Performance degradation in high-throughput paths due to structured logging overhead
  Mitigation: Implement log level filtering at runtime, use asynchronous logging for non-critical paths, and apply sampling for high-frequency events. Benchmark critical paths and use exception process if overhead exceeds 5%.
  Owner: Platform Engineering Team
- Accidental logging of sensitive data (PII, credentials) despite redaction rules
  Mitigation: Implement automated log scanning in CI/CD pipeline to detect common sensitive patterns, provide logging utility functions with built-in redaction, and conduct security reviews of logging code.
  Owner: Security Team
- Log volume explosion causing storage costs and making log analysis difficult
  Mitigation: Implement log retention policies, use sampling for verbose operations, set appropriate log levels per environment (DEBUG in dev, INFO+ in prod), and monitor log volume metrics.
  Owner: Operations Team

## Implementation Notes

- Create a shared logging utility module (e.g., @company/logger) that encapsulates the structured logging pattern and provides consistent API across all components
- Implement logging middleware for proxy and GEP components that automatically injects correlation IDs and component identifiers into log context
- Provide code examples and templates for common logging scenarios (request handling, error logging, operational events) in the developer documentation
- Set up log aggregation pipeline (e.g., ELK, Splunk, CloudWatch) configured to parse the JSON structured format and create dashboards for operational monitoring
- Conduct team training session on structured logging best practices and demonstrate how to use correlation IDs for distributed tracing

## Continuation Context


Verify commands:
- grep -r 'console\.log' src/ scripts/ | grep -v 'node_modules' | wc -l  # Should be 0 or minimal
- find src/ scripts/ -name '*.js' -exec grep -L 'logger\|log\.' {} \; | wc -l  # Files without logging should be minimal
- grep -r 'password\|apiKey\|token' src/ scripts/ | grep -i 'log' | grep -v 'redact\|mask\|sanitize'  # Should return no matches

Accept when:
- All operational scripts and core modules use the standardized logging utility with structured format
- Log entries include required fields (timestamp, level, component, message) and correlation IDs for request-scoped operations
- No sensitive data (passwords, tokens, PII) appears in logs without redaction, verified by automated scanning
- Log aggregation system successfully parses 95%+ of log entries without format errors

## Enforcement

- Verified by: Automated CI/CD pipeline checks for console.log usage and sensitive data patterns in logs
- Verified by: Code review checklist includes verification of structured logging compliance
- Verified by: Log aggregation system monitoring alerts on unparseable log entries
- Verified by: Quarterly audit of logging practices across operational components
- Violation handling: CI/CD pipeline fails builds that contain direct console.log usage in production code paths
- Violation handling: Code review blocks merges that don't use structured logging in new operational components
- Violation handling: Post-incident reviews examine logging quality and identify gaps in standardization
- Violation handling: Technical debt tickets created for non-compliant legacy code with prioritization based on operational impact
- Exception process: Developer submits exception request to architecture review board with justification and evidence (e.g., performance benchmarks)
- Exception process: Exception requests reviewed within 2 business days with decision documented in ADR exceptions log
- Exception process: Approved exceptions require inline code documentation and monitoring plan for alternative observability approach
- Exception process: Exceptions reviewed quarterly to determine if they can be retired as tooling improves