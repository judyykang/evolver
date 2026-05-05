# Adopt Event-Driven Integration Pattern for Real-Time Proxy Extensions: Integration Components Implementing

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all integration components implementing real-time proxy extensions, session management, and agent-to-agent communication patterns.

## Context

- The system requires real-time bidirectional communication between proxy extensions (dmHandler, sessionHandler) and external services
- Integration boundaries need to support asynchronous event-driven patterns for session management and agent-to-agent (a2a) export operations
- The proxy server routes must handle both synchronous HTTP requests and asynchronous event streams with consistent error handling
- Multiple integration points (4 identified files) demonstrate a recurring pattern of event-driven architecture with real-time requirements
- The facet 'boundaries.realtime' indicates that integration boundaries must support low-latency, event-driven communication patterns

## Problem Statement

How should integration components handle real-time bidirectional communication across system boundaries while maintaining loose coupling, supporting asynchronous operations, and ensuring consistent error handling across proxy extensions, session management, and agent-to-agent communication patterns?

## Decision

1. MUST: All integration components implementing real-time communication MUST use event-driven patterns with explicit event handlers (e.g., dmHandler, sessionHandler)

## Policy Block

- MUST All integration components implementing real-time communication MUST use event-driven patterns with explicit event handlers (e.g., dmHandler, sessionHandler)

In scope:
- Proxy server extensions (dmHandler, sessionHandler)
- Real-time session management components
- Agent-to-agent (a2a) export and communication modules
- Route handlers managing bidirectional event streams
- Integration adapters connecting to external real-time services

Out of scope:
- Batch processing integrations without real-time requirements
- Synchronous-only REST API endpoints without event streaming
- Internal function calls within a single service boundary
- Database query operations and ORM interactions
- Static file serving and content delivery

Exceptions:
- EXC-001: Legacy integrations that cannot be refactored to event-driven patterns without breaking existing clients
- EXC-002: Prototype or experimental features with explicit temporary status and sunset date

## Rationale

- Pattern detected across 4 files with 86.05% confidence indicates a consistent architectural approach to real-time integration
- Event-driven patterns provide loose coupling between proxy extensions and external services, enabling independent scaling and deployment
- The 'boundaries.realtime' facet demonstrates explicit architectural intent to support low-latency, asynchronous communication
- Unified event handling across dmHandler, sessionHandler, a2a_export, and routes enables consistent error handling and observability

## Consequences

Positive:
- Loose coupling between integration components enables independent evolution and deployment of services
- Asynchronous event-driven patterns support high-throughput real-time operations without blocking
- Consistent event handler patterns across proxy extensions improve code maintainability and developer onboarding
- Circuit breaker and resilience patterns prevent cascade failures across integration boundaries

Negative:
- Event-driven architectures introduce complexity in debugging and tracing asynchronous flows across boundaries
- Maintaining stateful connections for session handlers increases memory overhead and connection management complexity
- Eventual consistency models may require additional conflict resolution logic for distributed state
- Developers must understand event-driven patterns and asynchronous programming models, increasing learning curve

## Alternatives

- Synchronous REST-only integration pattern with polling for real-time updates (rejected)
  Rejected because: Polling introduces unnecessary latency and resource overhead for real-time requirements; does not support true bidirectional communication needed for proxy extensions
  When valid: Acceptable for non-real-time integrations with update frequencies > 30 seconds
- WebSocket-only integration without event handler abstraction (rejected)
  Rejected because: Tight coupling to WebSocket protocol limits flexibility; lacks abstraction for different event sources and makes testing difficult
  When valid: May be used as transport layer underneath event handler abstraction
- Message queue-based integration (e.g., RabbitMQ, Kafka) for all real-time communication (deferred)
  Rejected because: Adds infrastructure complexity and operational overhead; may be overkill for direct proxy-to-service communication
  When valid: Should be reconsidered when scaling beyond 10,000 concurrent connections or requiring guaranteed delivery semantics

## Risks

- Event handler memory leaks from improper cleanup of long-lived connections in sessionHandler and dmHandler
  Mitigation: Implement explicit lifecycle management with connection timeouts, health checks, and automated cleanup; monitor connection pool metrics
  Owner: Engineering team (integration platform)
- Message ordering guarantees may be lost in distributed event-driven systems, causing state inconsistencies
  Mitigation: Implement sequence numbers and idempotency keys in event payloads; use ordered message channels where ordering is critical
  Owner: Engineering team (integration platform)
- Cascading failures across integration boundaries if circuit breakers are not properly configured
  Mitigation: Establish baseline metrics for circuit breaker thresholds; implement comprehensive integration testing with failure injection
  Owner: Engineering team (SRE and integration platform)

## Implementation Notes

- Use established event emitter patterns (e.g., Node.js EventEmitter, RxJS Observables) for consistency across handlers
- Implement structured logging with correlation IDs to trace events across asynchronous boundaries
- Define event schemas using TypeScript interfaces or JSON Schema for compile-time and runtime validation
- Establish monitoring dashboards tracking event throughput, latency percentiles, error rates, and connection pool health for all integration points

## Continuation Context


Verify commands:
- grep -r "EventEmitter\|Observable\|on(\|emit(" src/proxy/extensions/ --include="*.js" | wc -l
- grep -r "async.*function\|await\|Promise" src/proxy/extensions/ --include="*.js" | wc -l
- find src/proxy -name "*Handler.js" -exec grep -l "error\|catch\|reject" {} \; | wc -l

Accept when:
- All proxy extension handlers (dmHandler, sessionHandler) implement event-driven patterns with explicit event emitters or observables
- Integration components demonstrate asynchronous operation handling with proper error boundaries and cleanup logic
- Route handlers support both synchronous and asynchronous patterns with unified error handling across at least 80% of endpoints

## Enforcement

- Verified by: Automated code review checks scanning for event handler patterns in integration components
- Verified by: Integration test suite validating asynchronous behavior, error handling, and connection lifecycle
- Verified by: Architecture review for new integration components ensuring compliance with event-driven patterns
- Verified by: Runtime monitoring alerts for connection pool exhaustion, event queue backpressure, and error rate thresholds
- Violation handling: CI pipeline fails if new integration components lack event handler patterns or asynchronous error handling
- Violation handling: Code review blocks merge requests introducing synchronous-only patterns in real-time integration boundaries
- Violation handling: Runtime violations (connection leaks, unhandled errors) trigger alerts to on-call engineering team
- Violation handling: Quarterly architecture audits identify non-compliant components for remediation planning
- Exception process: Submit exception request to architecture review board with technical justification and migration plan
- Exception process: Temporary exceptions (< 90 days) require tech lead approval and feature flag isolation
- Exception process: All exceptions must include monitoring strategy and documented technical debt in issue tracker
- Exception process: Exception review occurs at quarterly architecture review meetings with renewal or remediation decision