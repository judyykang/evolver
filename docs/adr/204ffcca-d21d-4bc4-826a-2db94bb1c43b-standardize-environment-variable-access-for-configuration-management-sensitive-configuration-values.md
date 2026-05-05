# Standardize Environment Variable Access for Configuration Management: Sensitive Configuration Values

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ALWAYS ACTIVE for all runtime configuration and environment management code.

## Context

- The codebase requires runtime configuration that varies across deployment environments (development, staging, production)
- Configuration values must be externalized from code to support different deployment contexts without code changes
- Environment variables provide a standard mechanism for injecting configuration at runtime across different platforms
- Pattern detected across 4 files with 88.02% confidence indicates consistent usage of process.env for configuration access
- The data access pattern facet suggests this is a fundamental architectural pattern for how configuration data is retrieved

## Problem Statement

Applications need a consistent, secure, and platform-agnostic method to access runtime configuration values that can vary across deployment environments without requiring code modifications or redeployment. Hard-coded configuration creates deployment friction and security risks, while inconsistent configuration access patterns lead to maintenance challenges and potential runtime errors.

## Decision

1. MUST: Sensitive configuration values (API keys, credentials) MUST be accessed exclusively through environment variables

## Policy Block

- MUST Sensitive configuration values (API keys, credentials) MUST be accessed exclusively through environment variables

In scope:
- All runtime configuration parameters (API endpoints, feature flags, credentials)
- Environment-specific settings (database URLs, service endpoints, timeouts)
- Deployment-specific values (region, environment name, logging levels)
- Security-sensitive data (API keys, tokens, secrets)

Out of scope:
- Application constants that never vary across environments
- Build-time configuration embedded during compilation
- Static resource paths within the application bundle
- Type definitions and interface contracts

Exceptions:
- EXC-001: Default values for optional configuration in development environments only
- EXC-002: Test fixtures and mock data in test suites

## Rationale

- Pattern detected across 4 files with 88.02% confidence indicates this is an established architectural pattern in the codebase
- Environment variables are the industry-standard approach for twelve-factor app configuration, providing platform independence
- Externalizing configuration enables the same codebase to run in multiple environments without modification, reducing deployment risk
- This pattern aligns with security best practices by keeping sensitive data out of version control and enabling secret management systems

## Consequences

Positive:
- Configuration can be changed without code modifications or redeployment
- Sensitive credentials remain outside version control, improving security posture
- Same codebase can run in multiple environments (dev, staging, production) with different configurations
- Platform-agnostic approach works across cloud providers, containers, and traditional hosting
- Enables integration with secret management systems and configuration services

Negative:
- Runtime errors may occur if required environment variables are missing or misconfigured
- Configuration is less discoverable than code-based configuration files
- Type safety is reduced as environment variables are string-based
- Local development setup requires additional steps to configure environment variables
- Debugging configuration issues may be more difficult across distributed systems

## Alternatives

- Use configuration files (JSON/YAML) committed to version control with environment-specific variants (rejected)
  Rejected because: Configuration files in version control create security risks for sensitive data and require code changes for configuration updates
  When valid: Acceptable for non-sensitive, complex structured configuration that rarely changes
- Use a centralized configuration service (e.g., Consul, etcd, AWS Parameter Store) (deferred)
  Rejected because: Adds infrastructure complexity and external dependencies; environment variables can integrate with these systems
  When valid: Appropriate for large-scale distributed systems requiring dynamic configuration updates
- Use command-line arguments for configuration (rejected)
  Rejected because: Command-line arguments are visible in process listings, creating security risks, and are harder to manage at scale
  When valid: Suitable for CLI tools and single-purpose scripts with minimal configuration needs

## Risks

- Missing or misconfigured environment variables cause runtime failures in production
  Mitigation: Implement startup validation that checks for required environment variables and fails fast with clear error messages. Use configuration schemas and validation libraries.
  Owner: Engineering team
- Environment variables may be logged or exposed in error messages, leaking sensitive data
  Mitigation: Implement sanitization in logging and error handling to redact sensitive environment variable values. Use structured logging with explicit field control.
  Owner: Security team
- Inconsistent environment variable naming across services creates integration issues
  Mitigation: Establish and document naming conventions. Use centralized configuration modules that abstract environment variable names. Implement linting rules to enforce conventions.
  Owner: Architecture team

## Implementation Notes

- Create a centralized configuration module that reads all environment variables in one place and exports typed configuration objects
- Implement validation at application startup to verify all required environment variables are present and have valid values
- Use dotenv or similar libraries for local development to load environment variables from .env files (ensure .env files are in .gitignore)
- Document all required and optional environment variables in README or dedicated configuration documentation
- Consider using environment variable prefixes (e.g., APP_*, SERVICE_*) to namespace configuration and avoid conflicts

## Continuation Context


Verify commands:
- grep -r 'process\.env\.' --include='*.js' --include='*.ts' | wc -l
- grep -r 'hardcoded.*config\|const.*API_KEY.*=.*['\"]' --include='*.js' --include='*.ts' | grep -v 'process.env' | wc -l
- find . -name 'config.js' -o -name 'config.ts' -o -name 'environment.js' | xargs grep -l 'process.env'

Accept when:
- All configuration access uses process.env with no hard-coded configuration values in source files
- A centralized configuration module exists that consolidates environment variable access
- Required environment variables are validated at application startup with clear error messages for missing values

## Enforcement

- Verified by: Automated code review checks for hard-coded configuration values
- Verified by: Static analysis tools scan for process.env usage patterns
- Verified by: CI pipeline validates that configuration module exists and follows conventions
- Verified by: Manual code review for new configuration additions
- Violation handling: CI build fails if hard-coded sensitive values are detected
- Violation handling: Code review blocks merge if configuration does not follow environment variable pattern
- Violation handling: Security scanning tools flag exposed credentials in code
- Violation handling: Architecture review required for alternative configuration approaches
- Exception process: Submit exception request to tech lead with justification for alternative approach
- Exception process: Document the exception in ADR or configuration documentation
- Exception process: Security team review required for any exceptions involving sensitive data
- Exception process: Exceptions must include compensating controls and monitoring