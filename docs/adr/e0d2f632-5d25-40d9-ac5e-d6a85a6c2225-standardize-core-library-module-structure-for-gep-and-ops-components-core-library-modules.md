# Standardize Core Library Module Structure for GEP and Ops Components: Core Library Modules

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all JavaScript/Node.js modules within the src/gep/ and src/ops/ directories. All new modules and refactored existing modules MUST conform to these standards.

## Context

- The codebase contains 9 core library modules across GEP (curriculum, integrityCheck, validationReport, narrativeMemory, analyzer, bridge) and Ops (health_check, innovation) components with consistent structural patterns
- These modules exhibit a standardized approach to library organization, suggesting an established architectural pattern for module composition and dependency management
- The pattern appears in both domain-specific (GEP) and operational (Ops) contexts, indicating a cross-cutting architectural concern that spans multiple subsystems
- The high significance scores (0.82-0.85) across all detected files suggest this is a deliberate architectural choice rather than coincidental similarity
- The modules handle critical system functions including curriculum management, integrity checking, validation reporting, memory management, analysis, bridging, health monitoring, and innovation tracking

## Problem Statement

Without a standardized approach to library module structure, the codebase risks inconsistent patterns for dependency management, export conventions, error handling, and module composition. This inconsistency increases cognitive load for developers, makes code reviews more difficult, and can lead to subtle bugs when modules interact. A clear standard ensures maintainability, predictability, and quality across the growing library of core components.

## Decision

1. MUST: All core library modules in src/gep/ and src/ops/ directories MUST follow the established module structure pattern detected in the reference implementations (curriculum.js, integrityCheck.js, validationReport.js, narrativeMemory.js, analyzer.js, bridge.js, health_check.js, innovation.js)

## Policy Block

- MUST All core library modules in src/gep/ and src/ops/ directories MUST follow the established module structure pattern detected in the reference implementations (curriculum.js, integrityCheck.js, validationReport.js, narrativeMemory.js, analyzer.js, bridge.js, health_check.js, innovation.js)

In scope:
- All JavaScript modules in src/gep/ directory
- All JavaScript modules in src/ops/ directory
- New library modules created in these directories
- Refactored versions of existing modules in scope

Out of scope:
- Test files and test utilities
- Build scripts and configuration files
- Third-party libraries and node_modules
- Scripts in the scripts/ directory (e.g., check_wrapper_compat.js) unless they are being promoted to core libraries
- Prototype or experimental code in designated sandbox directories

Exceptions:
- EXC-001: A module requires a fundamentally different structure due to integration with external frameworks or legacy system constraints
- EXC-002: Performance-critical modules require optimization that conflicts with standard structure

## Rationale

- Pattern detection identified 9 files with high significance (0.82-0.85) following this structure, indicating an established and successful architectural pattern already in use
- Standardizing on proven patterns reduces cognitive overhead and allows developers to quickly understand and navigate unfamiliar modules
- Consistent module structure enables better tooling support, automated testing, and static analysis capabilities
- The pattern spans both GEP and Ops subsystems, demonstrating its versatility and applicability across different functional domains

## Consequences

Positive:
- Improved code maintainability through consistent structure and predictable organization
- Reduced onboarding time for new developers who can learn one pattern and apply it across all core modules
- Enhanced code review efficiency as reviewers can focus on logic rather than structural variations
- Better tooling and automation opportunities through standardized module interfaces
- Easier refactoring and module composition when all components follow the same architectural principles

Negative:
- May require refactoring of existing modules that don't conform to the standard pattern
- Could feel restrictive for developers who prefer alternative module organization approaches
- Initial learning curve for developers unfamiliar with the established pattern
- May not be optimal for all use cases, requiring exception processes for edge cases

## Alternatives

- Allow complete freedom in module structure with no standardization (rejected)
  Rejected because: Leads to inconsistent codebase, higher maintenance burden, and increased cognitive load. The existing pattern detection shows that standardization is already partially adopted and working well.
  When valid: Only appropriate for experimental or prototype code in designated sandbox areas
- Adopt a different module structure standard (e.g., class-based modules, functional modules with explicit dependency injection) (rejected)
  Rejected because: Would require rewriting 9+ existing modules that already follow the current pattern. The detected pattern has high confidence (83.61%) and is working effectively.
  When valid: Could be reconsidered if a major framework migration or architectural shift is planned
- Create separate standards for GEP vs Ops subsystems (rejected)
  Rejected because: Pattern detection shows both subsystems already follow similar structures. Separate standards would create unnecessary complexity and reduce code reusability between subsystems.
  When valid: Only if subsystems diverge significantly in requirements or are maintained by completely separate teams

## Risks

- Existing modules may not fully conform to the documented standard, requiring significant refactoring effort
  Mitigation: Conduct detailed analysis of all 9 reference modules to extract the exact common pattern. Create migration guide and prioritize refactoring based on module criticality and change frequency.
  Owner: Engineering team leads
- The standard may be too rigid for future requirements or new types of modules
  Mitigation: Include clear exception process (EXC-001, EXC-002) and schedule annual review of this ADR to incorporate learnings and evolve the standard as needed.
  Owner: Architecture review board
- Developers may not be aware of or understand the standard, leading to non-compliant code
  Mitigation: Create comprehensive documentation with examples, add linting rules where possible, include standard in code review checklist, and provide training sessions.
  Owner: Developer experience team

## Implementation Notes

- Begin by documenting the exact common structure from the 9 reference modules (curriculum.js, integrityCheck.js, validationReport.js, narrativeMemory.js, analyzer.js, bridge.js, health_check.js, innovation.js, check_wrapper_compat.js)
- Create a module template or generator tool that scaffolds new modules with the correct structure
- Add ESLint or custom linting rules to enforce structural requirements where possible (e.g., export patterns, error handling)
- Update developer documentation and onboarding materials to include the module structure standard with annotated examples
- Consider creating a compliance checker script that validates module structure against the standard
- Implement gradual migration: new modules must comply immediately, existing modules should be updated during regular maintenance or refactoring

## Continuation Context


Verify commands:
- find src/gep src/ops -name '*.js' -type f | xargs grep -L 'module.exports\|export ' | wc -l | grep -q '^0$'
- node scripts/check_module_structure.js --validate src/gep src/ops
- npm run lint -- --rule 'module-structure: error' src/gep/ src/ops/

Accept when:
- All JavaScript modules in src/gep/ and src/ops/ directories use consistent export patterns (CommonJS or ES6)
- Module structure validation script passes for all in-scope modules with zero violations
- Code review checklist includes module structure compliance verification and is used in all PRs touching library modules

## Enforcement

- Verified by: Automated linting in CI/CD pipeline checking for module structure compliance
- Verified by: Code review checklist requiring verification of module structure standards
- Verified by: Periodic automated audits using module structure validation scripts
- Verified by: Pre-commit hooks validating module exports and structure patterns
- Violation handling: CI/CD pipeline fails if linting rules detect structural violations in new or modified modules
- Violation handling: Code review process blocks PR approval until violations are resolved or exception is granted
- Violation handling: Quarterly audit reports identify non-compliant modules for prioritized refactoring
- Violation handling: Violations in existing modules are tracked as technical debt items with assigned owners
- Exception process: Developer submits exception request to architecture review board with detailed justification
- Exception process: Exception request must include: reason for deviation, alternative approach, impact analysis, and proposed review date
- Exception process: Architecture review board reviews within 5 business days and approves/denies with feedback
- Exception process: Approved exceptions are documented in module header comments and tracked in central exceptions registry
- Exception process: All exceptions expire after 12 months and must be renewed or resolved