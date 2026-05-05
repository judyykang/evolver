# Standardize Environment Variable Access with Process.env for Configuration Management: Environment Variables Containing

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ALWAYS ACTIVE for all runtime configuration and environment management code.

## Context

- The codebase requires runtime configuration that varies across development, staging, and production environments without code changes
- Seven files across adapters, GEP modules, and scripts demonstrate consistent use of process.env for accessing environment variables
- Security-sensitive configuration (API keys, credentials, endpoints) must be externalized from source code to prevent credential leakage
- The pattern appears in both core application logic (adapters, asset management) and operational scripts (event logging, reporting)
- Input validation facet indicates environment variables are being validated and sanitized before use in security-critical contexts

## Problem Statement

Applications need a consistent, secure mechanism to access runtime configuration that adapts to different deployment environments while preventing hardcoded credentials in source code and ensuring proper validation of external configuration inputs.

## Decision

1. MUST: Environment variables containing sensitive data (API keys, tokens, credentials) MUST NOT be logged or exposed in error messages

## Policy Block

- MUST Environment variables containing sensitive data (API keys, tokens, credentials) MUST NOT be logged or exposed in error messages

In scope:
- All adapter implementations requiring external service configuration
- GEP modules accessing runtime configuration (asset management, logging, LLM integration)
- Operational scripts requiring environment-specific behavior
- Security-sensitive configuration (API endpoints, authentication tokens, database credentials)
- Feature flags and runtime behavior toggles

Out of scope:
- Build-time constants that never change across environments
- Application version numbers and static metadata
- Hardcoded algorithm parameters with no security implications
- Test fixtures and mock data in test suites

Exceptions:
- EXC-001: Development and testing environments may use hardcoded fallback values for non-sensitive configuration

## Rationale

- Pattern detected across 7 files with 88.41% confidence indicates this is an established architectural standard in the codebase
- Environment variable access via process.env is the Node.js ecosystem standard for twelve-factor app configuration
- Security input validation facet demonstrates the team recognizes the security implications of external configuration and validates inputs appropriately
- Consistent pattern across adapters, core modules, and scripts indicates intentional architectural decision rather than ad-hoc implementation

## Consequences

Positive:
- Configuration can be changed across environments without code modifications or redeployment
- Sensitive credentials remain external to source control, reducing security breach risk
- Consistent configuration access pattern improves code maintainability and developer onboarding
- Enables containerized deployments and cloud-native orchestration with environment-specific configuration injection

Negative:
- Runtime configuration errors may not be detected until application execution, potentially causing production failures
- Environment variable management adds operational complexity across multiple deployment environments
- Debugging configuration issues requires access to deployment environment rather than just source code
- Type safety is lost as all environment variables are strings requiring manual parsing and validation

## Alternatives

- Use configuration files (JSON/YAML) committed to source control with environment-specific branches (rejected)
  Rejected because: Requires separate branches or directories for each environment, complicates deployment pipeline, and risks committing secrets to source control
  When valid: May be appropriate for complex configuration schemas that benefit from structured validation and documentation
- Centralized configuration service (e.g., Consul, etcd) with runtime fetching (rejected)
  Rejected because: Adds infrastructure dependency and complexity; overkill for current application scale; introduces network dependency for configuration access
  When valid: Appropriate for large-scale microservices architectures requiring dynamic configuration updates without restarts
- Hardcode configuration with build-time substitution via build tools (rejected)
  Rejected because: Requires rebuild and redeployment for configuration changes; violates twelve-factor app principles; makes emergency configuration changes difficult
  When valid: Acceptable for truly static configuration that never varies across environments

## Risks

- Missing or misconfigured environment variables in production causing runtime failures
  Mitigation: Implement startup validation that checks all required environment variables and fails fast with clear error messages; maintain environment variable documentation and deployment checklists
  Owner: Engineering team and DevOps
- Accidental logging or exposure of sensitive environment variables in error messages or debugging output
  Mitigation: Implement sanitization functions that redact sensitive values; conduct security code reviews focusing on logging and error handling; use static analysis to detect potential credential exposure
  Owner: Security team and engineering team
- Type coercion errors when parsing string environment variables into expected types (numbers, booleans, arrays)
  Mitigation: Create typed configuration accessor functions with validation; document expected types and formats for all environment variables; implement comprehensive unit tests for configuration parsing
  Owner: Engineering team

## Implementation Notes

- Create a centralized configuration module that wraps process.env access with validation, type coercion, and default values
- Document all environment variables in a README or .env.example file with descriptions, expected types, and whether they are required or optional
- Implement startup validation that checks for required environment variables and fails with actionable error messages before the application begins processing
- Use a library like dotenv for local development to load .env files, but ensure .env files are in .gitignore to prevent credential commits
- Consider implementing a configuration schema validation library (e.g., joi, yup) to enforce types and constraints on environment variables

## Continuation Context


Verify commands:
- grep -r 'process\.env\.' src/ scripts/ --include='*.js' | wc -l
- grep -r 'process\.env\.' src/ scripts/ --include='*.js' | grep -v 'console.log' | head -20
- find . -name '.env' -o -name '.env.*' | xargs grep -l 'API_KEY\|TOKEN\|SECRET' 2>/dev/null || echo 'No .env files with secrets found in repo'

Accept when:
- All configuration access in adapters, GEP modules, and scripts uses process.env rather than hardcoded values
- No sensitive environment variable values appear in source code, logs, or error messages
- Environment variables are validated at appropriate points (startup or first access) with clear error handling

## Enforcement

- Verified by: Code review checklist requiring verification that new configuration uses process.env
- Verified by: Static analysis tools scanning for hardcoded credentials and configuration values
- Verified by: Security scanning in CI/CD pipeline detecting potential credential exposure
- Verified by: Manual audit of environment variable usage during security reviews
- Violation handling: Code review rejection for hardcoded credentials or configuration values
- Violation handling: CI/CD pipeline failure if static analysis detects credential patterns in source code
- Violation handling: Security incident response process for any committed credentials requiring rotation
- Violation handling: Remediation ticket creation for legacy code not following the pattern
- Exception process: Document exception request with justification in architecture decision log
- Exception process: Obtain tech lead and security team approval for any hardcoded configuration
- Exception process: Ensure exception is limited in scope and time-bound with remediation plan
- Exception process: Add inline code comments explaining the exception and referencing approval