# Adopt Asynchronous Logging with Non-Blocking I/O for Concurrent Operations: Log Statements Concurrent

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all logging operations in concurrent execution contexts including event-driven architectures, message processing systems, and asynchronous client operations.

## Context

- The codebase exhibits a pattern of concurrent operations across multiple components including privacy clients, task receivers, and batch processing scripts that require observability without blocking execution
- Traditional synchronous logging approaches can introduce latency and performance bottlenecks in high-throughput asynchronous workflows, particularly in event-driven and message-processing architectures
- The detected pattern (signature 826a21fc9a491b735eb535a9b494bddb) appears consistently across 3 files with 87.07% confidence, indicating a deliberate architectural choice for handling logging in concurrent contexts
- Modern Node.js applications require non-blocking I/O patterns to maintain responsiveness and throughput, especially when dealing with external service integrations and message queue processing
- The facet 'paradigm.concurrency_model' suggests this pattern is fundamentally tied to how the system handles concurrent execution and observability requirements

## Problem Statement

How should logging be implemented in concurrent, asynchronous execution contexts to maintain observability without introducing performance degradation, blocking operations, or race conditions that could impact system throughput and responsiveness?

## Decision

1. MUST: Log statements in concurrent workflows MUST include correlation identifiers (request IDs, task IDs, or trace IDs) to enable tracing across asynchronous boundaries

## Policy Block

- MUST Log statements in concurrent workflows MUST include correlation identifiers (request IDs, task IDs, or trace IDs) to enable tracing across asynchronous boundaries

In scope:
- All asynchronous client implementations (e.g., privacyClient.js)
- Message queue consumers and task receivers (e.g., taskReceiver.js)
- Batch processing scripts with concurrent operations (e.g., seed-merchants.js)
- Event-driven architectures and callback-based flows
- Promise-based and async/await execution contexts

Out of scope:
- Synchronous CLI tools with sequential execution
- One-time initialization scripts that run before application startup
- Development-only debugging utilities not used in production
- Test fixtures and mock implementations

Exceptions:
- EXC-001: Critical error conditions requiring immediate synchronous logging before process termination
- EXC-002: Audit logging with regulatory compliance requirements mandating synchronous persistence

## Rationale

- The pattern was detected across 3 files with 87.07% confidence, indicating consistent adoption of asynchronous logging practices in concurrent execution contexts
- Non-blocking logging preserves the performance characteristics of asynchronous architectures by preventing I/O operations from stalling the event loop
- The facet 'paradigm.concurrency_model' directly correlates with the need for logging strategies that align with the system's concurrency approach
- Modern observability requirements demand structured, traceable logging that can operate efficiently in distributed, event-driven systems without becoming a bottleneck

## Consequences

Positive:
- Maintains high throughput and low latency in concurrent operations by eliminating blocking I/O from logging
- Enables comprehensive observability without sacrificing application performance or responsiveness
- Facilitates distributed tracing and debugging through correlation identifiers in asynchronous flows
- Improves system resilience by handling log backpressure gracefully rather than blocking execution

Negative:
- Increased complexity in logging configuration and buffer management compared to simple synchronous logging
- Potential for log message loss under extreme load conditions if buffers overflow and messages are dropped
- Debugging becomes more challenging as log writes may complete out of order relative to application execution
- Requires careful selection and configuration of logging libraries that properly support asynchronous operation

## Alternatives

- Use synchronous logging with fs.writeFileSync for all log operations (rejected)
  Rejected because: Synchronous file I/O blocks the event loop, causing severe performance degradation in asynchronous workflows and defeating the purpose of non-blocking architectures
  When valid: Only acceptable in purely synchronous CLI tools or scripts with no concurrency requirements
- Implement custom async logging with worker threads for I/O isolation (rejected)
  Rejected because: Adds significant complexity and maintenance burden when mature logging libraries (Winston, Pino, Bunyan) already provide robust asynchronous logging with better performance
  When valid: May be considered for specialized requirements not met by existing libraries, such as custom encryption or compression
- Disable logging in concurrent contexts to avoid performance impact (rejected)
  Rejected because: Eliminates critical observability needed for debugging, monitoring, and incident response in production systems
  When valid: Never valid for production systems; only acceptable in performance benchmarking scenarios

## Risks

- Log messages may be lost during application crashes if buffered writes have not flushed to disk
  Mitigation: Configure appropriate buffer sizes and flush intervals; implement graceful shutdown handlers that flush logs before exit; use external log aggregation systems for critical logs
  Owner: Engineering Team
- Misconfigured logging libraries may still perform blocking operations, negating performance benefits
  Mitigation: Establish verification tests that measure event loop lag during logging; document approved logging configurations; conduct code reviews focusing on logging setup
  Owner: Platform Team
- Correlation identifiers may be lost across asynchronous boundaries if not properly propagated
  Mitigation: Adopt async context tracking mechanisms (AsyncLocalStorage in Node.js); establish patterns for passing context through callbacks and promises; implement automated testing for trace continuity
  Owner: Observability Team

## Implementation Notes

- Use established async logging libraries like Pino (fastest), Winston (most features), or Bunyan (structured) rather than implementing custom solutions
- Configure log transports to use streams with appropriate buffering; avoid direct file writes in application code
- Implement correlation ID propagation using AsyncLocalStorage or explicit context passing in promise chains
- Set up log aggregation infrastructure (ELK, Splunk, CloudWatch) to handle async log streams and provide searchable observability
- Establish log level conventions (ERROR, WARN, INFO, DEBUG) and ensure production environments filter appropriately to manage volume
- Test logging performance under load to verify non-blocking behavior; monitor event loop lag metrics in production

## Continuation Context


Verify commands:
- grep -r 'fs\.writeFileSync\|fs\.appendFileSync' src/ --include='*.js' | grep -i log
- grep -r 'console\.log\|console\.error' src/gep/ src/scripts/ --include='*.js' | wc -l
- node -e "const logger = require('./src/lib/logger'); console.log(logger.constructor.name); console.log(typeof logger.info);"

Accept when:
- No synchronous file system operations (writeFileSync, appendFileSync) are used in logging code paths within concurrent execution contexts
- All logging in src/gep/ and concurrent scripts uses a configured async logging library (not raw console.log in production code)
- Logger instance can be imported and exposes standard async logging methods (info, warn, error, debug)

## Enforcement

- Verified by: Automated static analysis in CI pipeline scanning for synchronous file operations in async contexts
- Verified by: Code review checklist requiring verification of logging approach in concurrent components
- Verified by: Performance testing measuring event loop lag under load with logging enabled
- Violation handling: CI pipeline fails if synchronous file operations are detected in async logging paths
- Violation handling: Code review blocks merge if logging does not follow async patterns in concurrent contexts
- Violation handling: Performance regression tests fail if event loop lag exceeds thresholds during logging operations
- Exception process: Developer submits exception request with justification to Tech Lead
- Exception process: Tech Lead reviews against policy exceptions (EXC-001, EXC-002) and approves/denies
- Exception process: Approved exceptions are documented in code comments with reference to exception ID and approval
- Exception process: Exception registry is maintained and reviewed quarterly for continued validity