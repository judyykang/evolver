# Log External Client Interactions at System Boundaries: Error Conditions External

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ALWAYS ACTIVE for all components that interact with external clients or handle inbound requests at system boundaries.

## Context

- External client interactions represent critical system boundary crossings where failures, security issues, and performance problems are most likely to manifest
- The codebase shows a consistent pattern across proxy/sync components and GEP (privacy client, task receiver) modules where external client communication is explicitly logged
- Debugging production issues involving external integrations requires detailed visibility into request/response flows, timing, and error conditions at the boundary layer
- The pattern appears in 3 distinct files with 85.67% confidence, indicating an established architectural practice for handling external client boundaries

## Problem Statement

Without standardized logging at external client boundaries, teams lack visibility into integration failures, performance degradation, and security incidents. This makes troubleshooting production issues time-consuming and increases mean time to resolution (MTTR) for external service-related incidents.

## Decision

1. MUST: Error conditions in external client communication MUST be logged at ERROR level with sufficient context for diagnosis (error type, status code, retry attempts)

## Policy Block

- MUST Error conditions in external client communication MUST be logged at ERROR level with sufficient context for diagnosis (error type, status code, retry attempts)

In scope:
- Proxy components handling inbound synchronization requests
- GEP privacy client modules communicating with external privacy services
- Task receiver components accepting external task submissions
- API gateways and reverse proxies at system boundaries
- Service mesh sidecars handling external traffic
- Client SDK wrappers for third-party services

Out of scope:
- Internal service-to-service communication within the same trust boundary
- Database query logging (covered by separate data layer logging policies)
- Application business logic logging unrelated to external boundaries
- Performance profiling and metrics collection (use dedicated observability tools)

Exceptions:
- EXC-001: High-frequency health check endpoints where logging would create excessive volume
- EXC-002: Real-time streaming connections where per-message logging is impractical

## Rationale

- Pattern detected with 85.67% confidence across 3 files (proxy/sync/inbound.js, gep/privacyClient.js, gep/taskReceiver.js) indicates this is an established practice
- External client boundaries are high-risk areas where network failures, authentication issues, and integration bugs commonly occur
- Consistent logging at boundaries enables correlation of issues across distributed systems and reduces debugging time
- The facet 'boundaries.external_clients' explicitly identifies this as a boundary-crossing concern requiring special observability treatment

## Consequences

Positive:
- Improved observability and faster incident resolution for external integration failures
- Enables proactive monitoring and alerting on external client communication patterns
- Facilitates security auditing and compliance reporting for external data flows
- Provides data for SLA tracking and performance analysis of external dependencies

Negative:
- Increased log volume and storage costs, especially for high-traffic external APIs
- Potential performance overhead from synchronous logging operations in critical paths
- Risk of accidentally logging sensitive data if sanitization is not properly implemented
- Additional development effort to implement and maintain consistent logging across all boundary components

## Alternatives

- Rely solely on infrastructure-level logging (load balancer, API gateway) without application-level logs (rejected)
  Rejected because: Infrastructure logs lack application context (correlation IDs, business logic state) needed for effective debugging
  When valid: May be sufficient for simple pass-through proxies with no business logic
- Implement distributed tracing (OpenTelemetry) instead of explicit logging (deferred)
  Rejected because: Tracing and logging serve complementary purposes; tracing excels at request flow but logging provides detailed event context
  When valid: Should be adopted in addition to logging for comprehensive observability
- Log only errors and omit successful interactions to reduce volume (rejected)
  Rejected because: Success logs are essential for establishing baselines, detecting anomalies, and confirming system health
  When valid: May be acceptable for extremely high-volume endpoints with separate metrics collection

## Risks

- Sensitive data (PII, credentials, tokens) accidentally logged in request/response payloads
  Mitigation: Implement automated log sanitization libraries and conduct regular security audits of log output
  Owner: Security team with engineering team support
- Log volume growth causing storage costs to exceed budget or overwhelming log aggregation systems
  Mitigation: Implement log sampling for high-volume endpoints, set retention policies, and monitor log volume metrics
  Owner: Platform engineering team
- Synchronous logging introduces latency in critical request paths affecting SLAs
  Mitigation: Use asynchronous logging frameworks with buffering and implement circuit breakers for log system failures
  Owner: Engineering team

## Implementation Notes

- Use structured logging libraries (e.g., Winston, Bunyan, Pino for Node.js) with consistent field naming conventions
- Implement a shared logging utility/middleware for external client interactions to ensure consistency across components
- Configure log levels appropriately: ERROR for failures, INFO for successful requests, DEBUG for detailed diagnostics
- Include standard fields in all external client logs: timestamp, correlation_id, client_id, operation, duration_ms, status_code, error_message (if applicable)

## Continuation Context


Verify commands:
- grep -r 'log.*external.*client\|log.*inbound\|log.*outbound' src/ --include='*.js' | wc -l
- grep -r 'boundaries\.external_clients' src/ --include='*.js' | head -5
- find src/proxy src/gep -name '*.js' -exec grep -l 'logger\|log\.' {} \; | wc -l

Accept when:
- All components identified in policy scope contain logging statements for external client interactions
- Logs include required fields (correlation ID, timestamp, client identifier, operation) as specified in rules R-46-001 through R-46-003
- Code review checklist includes verification that external client logging is implemented and sensitive data is sanitized

## Enforcement

- Verified by: Automated code review checks scanning for external client interaction patterns without corresponding log statements
- Verified by: Pull request checklist requiring confirmation of logging implementation for boundary components
- Verified by: Periodic architecture audits reviewing log coverage across external integration points
- Violation handling: Pull requests introducing new external client integrations without logging are blocked until logging is added
- Violation handling: Existing violations identified in audits are tracked as technical debt tickets with priority based on component criticality
- Violation handling: Repeated violations trigger team training sessions on observability best practices
- Exception process: Submit exception request to platform team with justification and alternative monitoring approach
- Exception process: Exception requires approval from both platform team lead and security team for sensitive integrations
- Exception process: Approved exceptions are documented in service README and reviewed quarterly for continued validity