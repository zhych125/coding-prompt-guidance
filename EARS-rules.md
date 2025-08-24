# EARS (Easy Approach to Requirements Syntax) Rules

## Purpose
This document provides rules and guidelines for agents to convert natural language requirements into structured EARS format, ensuring requirements are unambiguous, testable, and traceable.

## EARS Pattern Selection Rules

### Rule 1: Identify Requirement Type
Analyze the natural language input to determine which EARS pattern to use:

1. **Ubiquitous (Generic)** - Use when:
   - Requirement uses "always", "must", "at all times"
   - No specific trigger or condition mentioned
   - Describes continuous system behavior
   - Example: "The system needs to log all transactions" → "The system shall log all transactions"

2. **Event-Driven** - Use when:
   - Contains trigger words: "when", "after", "once", "if...happens"
   - Describes response to specific occurrence
   - Has clear cause-effect relationship
   - Example: "Save data when user clicks submit" → "WHEN user clicks submit button, the system shall save form data"

3. **Unwanted Behavior** - Use when:
   - Contains error/failure scenarios: "error", "fails", "timeout", "invalid"
   - Describes exception handling
   - Uses "in case of", "if...goes wrong"
   - Example: "Handle network errors gracefully" → "IF network connection fails, THEN the system shall display error message and retry"

4. **State-Driven** - Use when:
   - Contains state words: "while", "during", "in...mode", "when...is active"
   - Describes behavior during specific system state
   - Example: "Block edits in read-only mode" → "WHILE in read-only mode, the system shall prevent data modifications"

5. **Optional Feature** - Use when:
   - Contains configuration options: "if enabled", "when selected", "optional"
   - Describes conditional features
   - Uses "where", "in case...is configured"
   - Example: "Encrypt if security is enabled" → "WHERE encryption is enabled, the system shall encrypt all stored data"

### Rule 2: Structure Components

Each EARS requirement must have:

```
[PATTERN] [CONDITION], [ACTOR] shall [ACTION] [OBJECT] [CONSTRAINTS]
```

**Components**:
- **PATTERN**: WHEN, IF/THEN, WHILE, WHERE (or none for ubiquitous)
- **CONDITION**: Trigger, state, or configuration
- **ACTOR**: Usually "the system" or specific component
- **ACTION**: Single, testable verb (validate, store, display, calculate)
- **OBJECT**: What is being acted upon
- **CONSTRAINTS**: Performance, timing, or quality attributes

### Rule 3: Requirement ID Generation

Generate unique IDs following this pattern:
```
REQ-[TYPE]-[CATEGORY]-[NUMBER]
```

**Types**:
- FUNC: Functional requirement
- NFR: Non-functional requirement
- PERF: Performance requirement
- SEC: Security requirement
- USE: Usability requirement

**Categories** (examples):
- AUTH: Authentication
- DATA: Data management
- UI: User interface
- API: External interfaces
- PROC: Processing logic

**Example**: REQ-FUNC-AUTH-001

### Rule 4: Natural Language Processing Rules

#### 4.1 Ambiguity Resolution
- Replace "it" with specific noun
- Replace "quickly" with measurable time (e.g., "within 2 seconds")
- Replace "user-friendly" with specific criteria
- Replace "secure" with specific security measures
- Replace "all" with specific scope

#### 4.2 Modal Verb Mapping
- "must", "need to", "required" → "shall"
- "should", "recommended" → "should" (for lower priority)
- "may", "can", "might" → "may" (for optional)
- "will not", "must not" → "shall not"

#### 4.3 Actor Identification
- Default to "the system" if actor unclear
- Identify specific components when mentioned
- Use "the user" for human-initiated requirements
- Use service/module names for internal requirements

### Rule 5: Testability Criteria

Each requirement must be testable. Apply these checks:

1. **Measurable**: Can you measure completion?
   - Bad: "The system shall be fast"
   - Good: "The system shall respond within 200ms"

2. **Observable**: Can you observe the behavior?
   - Bad: "The system shall think about the request"
   - Good: "The system shall process the request"

3. **Binary Outcome**: Pass or fail, no ambiguity
   - Bad: "The system shall mostly work"
   - Good: "The system shall successfully process 99.9% of requests"

### Rule 6: Compound Requirement Decomposition

Split compound requirements into atomic ones:

**Input**: "The system must validate input, store it in database, and send email confirmation"

**Output**:
- REQ-FUNC-DATA-001: "WHEN user submits form, the system shall validate input fields"
- REQ-FUNC-DATA-002: "WHEN input validation passes, the system shall store data in database"
- REQ-FUNC-NOTIF-001: "WHEN data is successfully stored, the system shall send email confirmation"

### Rule 7: Dependency Chain Rules

When requirements depend on each other:

```yaml
primary_requirement:
  id: REQ-FUNC-AUTH-001
  ears: "WHEN user provides credentials, the system shall authenticate the user"
  
dependent_requirement:
  id: REQ-FUNC-AUTH-002
  ears: "WHEN authentication succeeds, the system shall create user session"
  depends_on: REQ-FUNC-AUTH-001
```

### Rule 8: Non-Functional Requirement Patterns

#### Performance Pattern
```
[CONDITION], the system shall [ACTION] within [TIME_CONSTRAINT]
```
Example: "WHEN user requests dashboard, the system shall display data within 2 seconds"

#### Availability Pattern
```
The system shall maintain [AVAILABILITY_PERCENTAGE]% uptime during [TIME_PERIOD]
```
Example: "The system shall maintain 99.9% uptime during business hours"

#### Capacity Pattern
```
The system shall support [NUMBER] concurrent [ENTITIES]
```
Example: "The system shall support 1000 concurrent users"

#### Security Pattern
```
The system shall [SECURITY_ACTION] [PROTECTED_RESOURCE] using [METHOD]
```
Example: "The system shall encrypt sensitive data using AES-256"

### Rule 9: Validation Rules

Before finalizing EARS requirement, validate:

1. **No Ambiguous Terms**: Remove "appropriate", "adequate", "as needed"
2. **Single Requirement**: One "shall" per requirement
3. **Positive Statement**: Prefer "shall" over "shall not" when possible
4. **Technology Agnostic**: Avoid implementation details unless necessary
5. **Glossary Terms**: Use terms defined in GLOSSARY.md

### Rule 10: Priority and Metadata Assignment

Assign metadata based on keywords:

**Priority Indicators**:
- "critical", "must", "essential" → P0
- "important", "should", "needed" → P1
- "nice to have", "could", "desired" → P2
- "future", "maybe", "consider" → P3

**Risk Indicators**:
- "security", "compliance", "legal" → High Risk
- "performance", "availability" → Medium Risk
- "usability", "convenience" → Low Risk

## Examples of Natural Language to EARS Conversion

### Example 1: Simple Function
**Input**: "Users need to reset their passwords"
**Output**: 
```yaml
id: REQ-FUNC-AUTH-003
ears: "WHEN user requests password reset, the system shall send reset link to registered email"
type: functional
priority: P1
```

### Example 2: Error Handling
**Input**: "The system should handle database connection failures gracefully"
**Output**:
```yaml
id: REQ-FUNC-DATA-004
ears: "IF database connection fails, THEN the system shall retry connection 3 times with exponential backoff"
type: functional
priority: P0

id: REQ-FUNC-DATA-005
ears: "IF database connection fails after 3 retries, THEN the system shall cache data locally and notify administrator"
type: functional
priority: P0
depends_on: REQ-FUNC-DATA-004
```

### Example 3: State-Based
**Input**: "Don't allow any changes when the system is in maintenance mode"
**Output**:
```yaml
id: REQ-FUNC-SYS-001
ears: "WHILE system is in maintenance mode, the system shall reject all modification requests with maintenance message"
type: functional
priority: P0
```

### Example 4: Optional Feature
**Input**: "If the user has premium account, show advanced analytics"
**Output**:
```yaml
id: REQ-FUNC-UI-010
ears: "WHERE user has premium account status, the system shall display advanced analytics dashboard"
type: functional
priority: P2
```

## Agent Processing Instructions

When converting natural language to EARS:

1. **Parse Input**: Identify key components (action, actor, conditions)
2. **Check Glossary**: Replace terms with glossary definitions
3. **Select Pattern**: Choose appropriate EARS pattern
4. **Generate ID**: Create unique requirement ID
5. **Write EARS**: Formulate requirement in EARS syntax
6. **Add Metadata**: Include priority, type, dependencies
7. **Validate**: Check testability and clarity
8. **Link**: Create traceability references

## Output Format

Agent should produce:
```yaml
requirement:
  id: [UNIQUE_ID]
  ears: "[EARS_PATTERN_STATEMENT]"
  source: "[ORIGINAL_NATURAL_LANGUAGE]"
  type: [functional|non-functional|performance|security|usability]
  priority: [P0|P1|P2|P3]
  category: [component/module]
  dependencies: [list of requirement IDs]
  acceptance_criteria:
    - [testable condition 1]
    - [testable condition 2]
  glossary_terms: [terms used from glossary]
  rationale: [why this requirement exists]
  assumptions: [list of assumptions]
  risks: [potential risks if not met]
```