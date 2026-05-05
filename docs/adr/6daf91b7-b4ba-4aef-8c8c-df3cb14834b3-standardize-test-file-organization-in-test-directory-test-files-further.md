# Standardize Test File Organization in test/ Directory: Test Files Further

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase contains multiple test files (ops.test.js, signals.test.js, candidates.test.js, assetStore.test.js) organized in a test/ directory, indicating a consistent testing structure
- Test files follow a naming convention pattern (*.test.js) which enables automated test discovery and execution in CI/CD pipelines
- The pattern was detected across 4 files with 89% confidence, suggesting this is an established architectural practice rather than an ad-hoc implementation
- Consistent test organization is critical for CI/CD automation, enabling reliable test execution, coverage reporting, and build validation

## Problem Statement

Without a standardized approach to test file organization and naming conventions, CI/CD pipelines cannot reliably discover and execute tests, leading to inconsistent build validation, missed test coverage, and difficulty in maintaining automated quality gates.

## Decision

1. MAY: Test files MAY be further organized into subdirectories within test/ for large codebases, maintaining the *.test.js naming convention

## Policy Block

- MAY Test files MAY be further organized into subdirectories within test/ for large codebases, maintaining the *.test.js naming convention

In scope:
- All JavaScript test files for unit, integration, and functional testing
- Test files executed as part of CI/CD build pipelines
- Automated test discovery mechanisms
- Test coverage reporting tools

Out of scope:
- End-to-end test files that may use different frameworks or organization
- Performance test files that require specialized execution environments
- Manual test documentation or test plans
- Test fixtures, mocks, or helper utilities that are not executable tests

Exceptions:
- EXC-001: Legacy test files exist in alternative locations during migration period
- EXC-002: Framework-specific tests require different directory structure (e.g., __tests__ for Jest)

## Rationale

- The detected pattern across 4 test files (ops.test.js, signals.test.js, candidates.test.js, assetStore.test.js) demonstrates an established convention that enables automated test discovery
- Consistent test organization is essential for CI/CD pipeline reliability, allowing build systems to automatically locate and execute tests without manual configuration
- The *.test.js naming convention is widely recognized by JavaScript testing frameworks and tools, reducing configuration overhead and improving developer experience
- Standardizing test location and naming enables better tooling integration for coverage reporting, test result aggregation, and quality metrics tracking

## Consequences

Positive:
- Automated test discovery eliminates manual test registration and reduces CI/CD configuration complexity
- Consistent structure improves developer onboarding and reduces cognitive load when navigating the codebase
- Enables reliable parallel test execution in CI/CD environments, reducing build times
- Facilitates integration with standard JavaScript testing tools and frameworks without custom configuration

Negative:
- Requires migration effort for existing projects with non-standard test organization
- May conflict with framework-specific conventions that use different directory structures
- Flat test/ directory structure may become unwieldy for very large projects without subdirectory organization
- Enforcing strict naming conventions may require additional linting or validation tooling

## Alternatives

- Co-locate test files with source files using __tests__ subdirectories (rejected)
  Rejected because: Detected pattern shows centralized test/ directory is the established convention; co-location would break existing CI/CD pipeline configuration
  When valid: Valid for new projects using Jest or React Testing Library where co-location is idiomatic
- Use spec/ directory with *.spec.js naming convention (rejected)
  Rejected because: Evidence shows *.test.js convention is already established across 4 files; changing would require codebase-wide refactoring
  When valid: Valid for projects using Angular or other frameworks where .spec.js is conventional
- Allow mixed test organization with multiple discovery patterns (rejected)
  Rejected because: Inconsistent organization increases CI/CD complexity and risk of missing tests during execution
  When valid: Only during migration periods with explicit sunset timeline for legacy patterns

## Risks

- Developers may inadvertently place test files in incorrect locations, causing tests to be skipped in CI/CD
  Mitigation: Implement pre-commit hooks and CI validation to verify test file locations match the standard
  Owner: Engineering team
- Large codebases may experience test/ directory bloat with flat structure
  Mitigation: Allow subdirectory organization within test/ while maintaining naming convention; document organization strategy
  Owner: Architecture team
- Framework updates or migrations may introduce conflicting test organization requirements
  Mitigation: Establish exception process for framework-specific requirements; document integration approach
  Owner: Tech lead

## Implementation Notes

- Configure test runners (Jest, Mocha, etc.) to use test/**/*.test.js as the test pattern in configuration files
- Update CI/CD pipeline scripts to execute tests using the standard discovery pattern
- Add linting rules or custom validation scripts to enforce test file naming and location conventions
- Document the test organization standard in project README and contribution guidelines
- For large projects, consider organizing test/ with subdirectories mirroring source structure while maintaining *.test.js naming

## Continuation Context


Verify commands:
- find test/ -type f -name '*.test.js' | wc -l
- grep -r "test.*\.js" package.json | grep -E '(jest|mocha|test)'
- ls test/*.test.js 2>/dev/null || echo 'No test files found in standard location'

Accept when:
- All test files with *.test.js extension are located in the test/ directory or its subdirectories
- CI/CD pipeline configuration includes test discovery pattern matching test/**/*.test.js
- Test execution in CI/CD successfully discovers and runs all test files without manual registration

## Enforcement

- Verified by: CI/CD pipeline validation checks for test file locations
- Verified by: Pre-commit hooks verify test file naming conventions
- Verified by: Code review checklist includes test organization verification
- Verified by: Automated linting rules flag non-compliant test file locations
- Violation handling: CI build fails if test files are found outside test/ directory without documented exception
- Violation handling: Pull requests blocked until test organization issues are resolved
- Violation handling: Automated notifications sent to developers when violations are detected
- Violation handling: Quarterly audits identify and remediate any non-compliant test files
- Exception process: Developer submits exception request with justification to tech lead
- Exception process: Tech lead reviews framework requirements and CI/CD integration approach
- Exception process: Approved exceptions documented in project ADR log with expiration date
- Exception process: Exception review required during major version upgrades or framework migrations