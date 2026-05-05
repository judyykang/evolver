# Standardize Message Queue Integration for Asynchronous Event Processing: Message Queue Connection

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all components that handle asynchronous events, background processing, or inter-service communication within the runtime environment.

## Context

- The system requires reliable asynchronous communication between components for event-driven operations including asset call logging, skills monitoring, agent-to-agent promotion workflows, and signal processing
- Message queues provide decoupling between producers and consumers, enabling independent scaling and fault tolerance across distributed system components
- Pattern detected across 4 files (assetCallLog.js, skills_monitor.js, a2a_promote.js, signals.js) with 88.20% confidence, indicating consistent architectural approach to message-based communication
- Runtime environment configuration must support message queue connectivity, credentials management, and connection pooling for optimal performance
- The boundaries.message_queues facet indicates explicit architectural boundaries for queue-based communication patterns

## Problem Statement

Without a standardized approach to message queue integration, components may implement inconsistent connection patterns, error handling, and configuration management, leading to reliability issues, difficult debugging, and operational complexity in distributed event processing workflows.

## Decision

1. MUST: Message queue connection parameters (host, port, credentials, queue names) MUST be externalized through environment configuration, not hardcoded

## Policy Block

- MUST Message queue connection parameters (host, port, credentials, queue names) MUST be externalized through environment configuration, not hardcoded

In scope:
- Asset call logging operations (assetCallLog.js)
- Skills monitoring and telemetry (skills_monitor.js)
- Agent-to-agent promotion workflows (a2a_promote.js)
- Signal processing and event distribution (signals.js)
- Any new components requiring asynchronous event processing
- Background job processing and task queuing

Out of scope:
- Synchronous API request-response patterns
- Direct database operations without event notification requirements
- Real-time WebSocket communication for immediate client updates
- In-memory event buses for single-process applications
- File-based logging and audit trails

Exceptions:
- EXC-001: Development and testing environments where message queue infrastructure is not available
- EXC-002: Performance-critical paths where message queue latency is unacceptable and direct communication is required

## Rationale

- Pattern detected with 88.20% confidence across 4 critical system components (asset logging, skills monitoring, agent promotion, signal processing), demonstrating established architectural practice
- Message queues provide essential decoupling for distributed systems, enabling independent component scaling, deployment, and failure isolation
- Standardizing message queue integration reduces operational complexity, improves debugging capabilities, and ensures consistent error handling across the system
- Environment-based configuration management aligns with 12-factor app principles and enables seamless deployment across development, staging, and production environments

## Consequences

Positive:
- Improved system resilience through decoupled component communication and automatic retry mechanisms
- Enhanced scalability by enabling independent scaling of message producers and consumers
- Simplified debugging and monitoring through centralized message queue observability
- Consistent configuration management across all message queue integrations reduces operational errors
- Better fault tolerance with message persistence and dead letter queue handling

Negative:
- Additional infrastructure complexity requiring message queue deployment, monitoring, and maintenance
- Increased latency compared to direct synchronous communication due to message queue overhead
- Potential for message ordering issues in distributed consumer scenarios requiring careful design
- Additional operational burden for managing message queue credentials, connection pools, and capacity planning
- Learning curve for developers unfamiliar with message-driven architectures

## Alternatives

- Direct synchronous HTTP/RPC calls between components (rejected)
  Rejected because: Creates tight coupling between components, reduces fault tolerance, and makes independent scaling difficult. Does not support asynchronous processing patterns required by asset logging and skills monitoring.
  When valid: Only appropriate for synchronous request-response patterns where immediate response is required
- Database-based job queue using polling (rejected)
  Rejected because: Introduces database load from constant polling, lacks native message delivery guarantees, and provides poor performance compared to dedicated message queue systems.
  When valid: Acceptable for low-volume background jobs where message queue infrastructure is not available
- Event streaming platform (e.g., Kafka) for all event processing (deferred)
  Rejected because: Provides additional capabilities (event replay, stream processing) but introduces higher operational complexity. Current message queue pattern meets requirements.
  When valid: Should be reconsidered if requirements emerge for event sourcing, stream processing, or long-term event retention

## Risks

- Message queue infrastructure failure causing system-wide event processing outage
  Mitigation: Implement high-availability message queue deployment with clustering, monitoring, and automated failover. Establish runbook for message queue recovery procedures.
  Owner: Infrastructure team
- Message queue capacity exhaustion during traffic spikes leading to message loss or system degradation
  Mitigation: Implement queue depth monitoring with alerting, establish capacity planning procedures, and configure appropriate message TTL and dead letter queues.
  Owner: Operations team
- Inconsistent message queue configuration across environments causing deployment failures
  Mitigation: Use infrastructure-as-code for message queue provisioning, implement configuration validation in CI/CD pipeline, and maintain environment-specific configuration documentation.
  Owner: DevOps team

## Implementation Notes

- Use established message queue client libraries (e.g., amqplib for RabbitMQ, ioredis for Redis) with connection pooling enabled
- Store message queue configuration in environment variables following naming convention: MQ_HOST, MQ_PORT, MQ_USER, MQ_PASSWORD, MQ_QUEUE_NAME
- Implement graceful shutdown handlers that drain in-flight messages and close connections before process termination
- Add message queue health checks to application readiness probes to prevent routing traffic to instances with failed queue connections
- Use structured logging to include message IDs, queue names, and correlation IDs for distributed tracing across message-driven workflows

## Continuation Context


Verify commands:
- grep -r 'process\.env\.MQ_' src/ scripts/ | grep -v 'node_modules' # Verify environment-based configuration
- grep -r 'connect.*retry\|reconnect' src/ scripts/ | grep -v 'node_modules' # Check for retry logic implementation
- grep -r 'close\|disconnect\|shutdown' src/gep/ src/ops/ scripts/ | grep -v 'node_modules' # Verify cleanup handlers

Accept when:
- All message queue connection parameters are externalized through environment variables with no hardcoded credentials or hostnames
- Components implement connection retry logic with exponential backoff and proper error handling for queue connectivity failures
- Graceful shutdown handlers are present to close message queue connections and clean up resources on application termination

## Enforcement

- Verified by: Automated code review checks for hardcoded message queue credentials or connection strings
- Verified by: CI/CD pipeline integration tests validating message queue connectivity and retry behavior
- Verified by: Architecture review for new components requiring asynchronous event processing
- Violation handling: CI/CD pipeline fails if hardcoded credentials or connection strings are detected in message queue integration code
- Violation handling: Code review blocks merge requests that do not implement required retry logic and connection cleanup
- Violation handling: Production deployment checklist requires verification of message queue configuration in target environment
- Exception process: Submit exception request to architecture review board with justification and alternative approach
- Exception process: Provide evidence that exception does not compromise system reliability or security
- Exception process: Document approved exceptions in ADR amendments with expiration date and remediation plan