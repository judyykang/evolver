# Adopt Secrets Management Pattern for Environment-Based Configuration: Sensitive Configuration Values

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ALWAYS ACTIVE for all modules handling sensitive configuration data, API credentials, and environment-specific secrets.

## Context

- The codebase contains multiple modules (memoryGraphAdapter.js, hubSearch.js, explore.js) that require secure handling of sensitive configuration data and API credentials
- Pattern signature ef94ae20774934e7c1513c2c660aedde was detected across 3 files with 85.57% confidence, indicating a consistent approach to secrets management
- The security.secrets_management facet indicates that these modules implement a standardized pattern for handling sensitive data without hardcoding credentials
- Modern cloud-native applications require environment-based configuration to support multiple deployment environments (dev, staging, production) with different credentials
- The pattern emerges from the need to separate configuration from code, following twelve-factor app principles for secure and maintainable applications

## Problem Statement

Applications frequently need to access sensitive credentials (API keys, database passwords, tokens) across multiple modules, but hardcoding these values creates security vulnerabilities, makes credential rotation difficult, and prevents safe code sharing. Without a standardized secrets management approach, each module may implement ad-hoc solutions leading to inconsistent security postures and increased risk of credential exposure.

## Decision

1. MUST: All sensitive configuration values MUST be retrieved from environment variables or secure configuration management systems

## Policy Block

- MUST All sensitive configuration values MUST be retrieved from environment variables or secure configuration management systems

In scope:
- All JavaScript/TypeScript modules handling API authentication
- Database connection modules requiring credentials
- Third-party service integrations requiring API keys or tokens
- Configuration adapters and initialization code
- Modules in src/gep/ directory and similar service layers

Out of scope:
- Public configuration values that are not sensitive (e.g., feature flags, UI settings)
- Test fixtures and mock data in test suites
- Build-time constants that are not environment-specific
- Open-source library configurations that contain no credentials

Exceptions:
- EXC-001: Development and testing environments may use placeholder secrets in .env.example files for documentation purposes only
- EXC-002: Local development may use .env files for convenience, provided they are excluded from version control via .gitignore

## Rationale

- The pattern was detected across 3 files with 85.57% confidence, indicating this is an established architectural practice in the codebase that should be formalized and extended
- Environment-based secrets management aligns with industry best practices (OWASP, twelve-factor app methodology) and reduces the attack surface by preventing credential exposure in source control
- Consistent secrets management across modules simplifies security audits, credential rotation, and compliance verification
- The security.secrets_management facet classification indicates this pattern specifically addresses security concerns that are critical to application integrity

## Consequences

Positive:
- Eliminates risk of accidentally committing sensitive credentials to version control systems
- Enables safe credential rotation without code changes or redeployment
- Supports multiple deployment environments (dev, staging, production) with environment-specific credentials
- Improves security posture and simplifies compliance with security standards (SOC2, ISO 27001)
- Facilitates code sharing and open-sourcing by separating configuration from implementation

Negative:
- Requires additional infrastructure setup for managing environment variables or secrets management systems
- Increases complexity of local development setup as developers must configure environment variables
- May complicate debugging if environment variables are misconfigured or missing
- Requires documentation and training for team members unfamiliar with environment-based configuration

## Alternatives

- Hardcode credentials in source files with encryption (rejected)
  Rejected because: Encrypted credentials in source code still require key management, create rotation challenges, and violate separation of code and configuration principles. The encryption key itself becomes a secret that must be managed.
  When valid: Never recommended for production systems
- Use configuration files (JSON/YAML) with credentials stored separately (rejected)
  Rejected because: Configuration files with credentials are difficult to manage across environments, still risk accidental commits, and lack the standardization of environment variables. They also complicate containerized deployments.
  When valid: May be acceptable for legacy systems with established file-based configuration management
- Integrate with dedicated secrets management services (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault) (deferred)
  Rejected because: Not rejected, but deferred as a future enhancement. Dedicated secrets management provides additional features like audit logging, dynamic secrets, and fine-grained access control.
  When valid: Recommended for enterprise applications with complex security requirements or regulatory compliance needs

## Risks

- Environment variables may be exposed through process listings, logs, or error reporting systems
  Mitigation: Implement strict logging policies that filter sensitive values, use secure error reporting configurations, and restrict access to production systems
  Owner: Security team and engineering team
- Missing or misconfigured environment variables in production could cause service outages
  Mitigation: Implement startup validation that checks for required environment variables and fails fast with clear error messages. Use infrastructure-as-code to ensure consistent environment configuration.
  Owner: DevOps team and engineering team
- Developers may accidentally use production credentials in development environments
  Mitigation: Establish clear naming conventions for environment variables (e.g., PROD_*, DEV_*), implement separate credential stores per environment, and provide comprehensive onboarding documentation
  Owner: Engineering team and security team

## Implementation Notes

- Use process.env in Node.js or equivalent environment variable access mechanisms in other languages to retrieve secrets at runtime
- Implement a configuration module or adapter pattern (similar to memoryGraphAdapter.js) that centralizes environment variable access and validation
- Create .env.example files with placeholder values to document required environment variables without exposing real credentials
- Add startup validation logic that checks for required environment variables and provides clear error messages indicating which variables are missing
- Use dotenv or similar libraries for local development to load environment variables from .env files (ensure .env is in .gitignore)

## Continuation Context


Verify commands:
- grep -r "password\s*=\s*['\"]" --include="*.js" --include="*.ts" src/ || echo 'No hardcoded passwords found'
- grep -r "api[_-]key\s*=\s*['\"]" --include="*.js" --include="*.ts" src/ || echo 'No hardcoded API keys found'
- grep -r "process\.env" src/gep/*.js | wc -l | awk '{if($1>0) print "Environment variables used in gep modules"; else exit 1}'

Accept when:
- No hardcoded credentials (passwords, API keys, tokens) are found in source code via grep patterns
- All modules in src/gep/ directory use process.env or equivalent for accessing configuration
- Documentation exists listing all required environment variables for the application
- .env files are properly excluded from version control via .gitignore

## Enforcement

- Verified by: Automated CI/CD pipeline checks using grep patterns to detect hardcoded credentials
- Verified by: Code review process with security checklist including secrets management verification
- Verified by: Static analysis tools (e.g., git-secrets, truffleHog) scanning for credential patterns
- Verified by: Periodic security audits of configuration management practices
- Violation handling: CI/CD pipeline fails if hardcoded credentials are detected in commits
- Violation handling: Pull requests containing potential credential exposure are blocked until remediated
- Violation handling: Security team is notified of violations for investigation and potential credential rotation
- Violation handling: Developers receive immediate feedback with guidance on proper secrets management
- Exception process: Exceptions must be requested through security team with written justification
- Exception process: Security team reviews exception request and assesses risk
- Exception process: Approved exceptions are documented with compensating controls and expiration dates
- Exception process: All exceptions are reviewed quarterly and must be re-approved or remediated