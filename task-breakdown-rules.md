# Task Breakdown Rules: Design to Implementation Tasks

## Purpose
This document provides rules for agents to decompose design specifications into actionable, traceable implementation tasks that can be assigned to developers and tracked through completion.

## Task Hierarchy

### Hierarchy Levels
```
Epic (Multiple Sprints)
  └── User Story (Single Sprint)
      └── Task (Hours to Days)
          └── Subtask (Hours)
```

### Task ID Format
```
TASK-[TYPE]-[COMPONENT]-[NUMBER]
```
- **TYPE**: EPIC, STORY, TASK, SUB
- **COMPONENT**: Component code from design
- **NUMBER**: Sequential number

Example: `TASK-STORY-AUTH-001`

## Translation Rules

### Rule 1: Design Component to Epic Mapping

Each major design component becomes an Epic:

```yaml
epic_generation:
  input:
    design_component: COMP-AUTH-001
    component_name: "Authentication Service"
    
  output:
    epic_id: TASK-EPIC-AUTH-001
    title: "Implement Authentication Service"
    description: "Complete implementation of JWT-based authentication"
    acceptance_criteria:
      - All authentication endpoints functional
      - Security requirements met
      - Performance targets achieved
    estimated_effort: "3 sprints"
    traced_to:
      requirements: [REQ-FUNC-AUTH-001, REQ-SEC-AUTH-001]
      design: DES-AUTH-001
```

### Rule 2: Interface to User Story Mapping

Each interface in design becomes a User Story:

```yaml
story_generation:
  input:
    interface: "login"
    endpoint: "POST /auth/login"
    
  output:
    story_id: TASK-STORY-AUTH-001
    parent_epic: TASK-EPIC-AUTH-001
    title: "As a user, I want to login with credentials"
    acceptance_criteria:
      - Valid credentials return JWT tokens
      - Invalid credentials return 401 error
      - Response time < 2 seconds
    story_points: 8
    traced_to:
      requirement: REQ-FUNC-AUTH-001
      design_interface: "AuthService.login"
```

### Rule 3: User Story to Task Decomposition

Break down each User Story into implementation tasks:

```yaml
task_breakdown_rules:
  for_each_user_story:
    generate_tasks:
      - backend_implementation
      - frontend_implementation
      - database_schema
      - api_documentation
      - unit_tests
      - integration_tests
      - security_validation
```

#### Backend Task Template
```yaml
task:
  id: TASK-TASK-AUTH-001
  parent_story: TASK-STORY-AUTH-001
  title: "Implement login endpoint"
  type: backend
  
  checklist:
    - [ ] Create controller/handler
    - [ ] Implement business logic
    - [ ] Add input validation
    - [ ] Implement error handling
    - [ ] Add logging
    - [ ] Create unit tests
    - [ ] Add integration tests
    - [ ] Document API
    
  estimated_hours: 8
  
  technical_details:
    files_to_create:
      - src/controllers/auth.controller.ts
      - src/services/auth.service.ts
      - src/validators/auth.validator.ts
    
    dependencies:
      - JWT library
      - Password hashing library
      - Database connection
      
  traced_to:
    requirement: REQ-FUNC-AUTH-001
    design_component: COMP-AUTH-001
    design_interface: "login"
```

#### Frontend Task Template
```yaml
task:
  id: TASK-TASK-AUTH-002
  parent_story: TASK-STORY-AUTH-001
  title: "Create login UI component"
  type: frontend
  
  checklist:
    - [ ] Design login form
    - [ ] Implement form validation
    - [ ] Handle API calls
    - [ ] Manage state
    - [ ] Handle errors
    - [ ] Add loading states
    - [ ] Create unit tests
    - [ ] Test accessibility
    
  estimated_hours: 6
  
  technical_details:
    files_to_create:
      - src/components/LoginForm.tsx
      - src/hooks/useAuth.ts
      - src/services/authApi.ts
    
    ui_requirements:
      - Username/email field
      - Password field with show/hide
      - Remember me checkbox
      - Submit button
      - Error message display
      - Loading spinner
```

### Rule 4: Non-Functional Requirements to Tasks

Transform non-functional requirements into specific tasks:

#### Performance Tasks
```yaml
performance_task:
  id: TASK-TASK-PERF-001
  title: "Optimize authentication response time"
  
  actions:
    - Implement Redis caching
    - Add database indexes
    - Optimize queries
    - Implement connection pooling
    
  success_criteria:
    - Response time < 200ms for cached
    - Response time < 2s for uncached
    
  traced_to:
    requirement: REQ-PERF-AUTH-001
    design_constraint: "performance.response_time"
```

#### Security Tasks
```yaml
security_task:
  id: TASK-TASK-SEC-001
  title: "Implement authentication security measures"
  
  actions:
    - Add rate limiting
    - Implement account lockout
    - Add CAPTCHA after failed attempts
    - Implement secure password hashing
    - Add SQL injection prevention
    - Implement CSRF protection
    
  traced_to:
    requirement: REQ-SEC-AUTH-001
    design_constraint: "security.authentication"
```

### Rule 5: Task Sizing and Estimation

#### Task Size Categories
```yaml
task_sizing:
  XS:
    hours: 1-2
    complexity: trivial
    examples: ["Update config", "Fix typo", "Add log statement"]
    
  S:
    hours: 2-4
    complexity: simple
    examples: ["Add validation", "Create simple component", "Write unit tests"]
    
  M:
    hours: 4-8
    complexity: moderate
    examples: ["Implement endpoint", "Create service", "Complex UI component"]
    
  L:
    hours: 8-16
    complexity: complex
    examples: ["Integrate third-party service", "Implement auth flow", "Database migration"]
    
  XL:
    hours: 16-40
    complexity: very_complex
    examples: ["Design system architecture", "Implement real-time features", "Performance optimization"]
```

### Rule 6: Task Dependencies and Sequencing

Define task execution order based on dependencies:

```yaml
task_dependencies:
  task_id: TASK-TASK-AUTH-003
  title: "Integration test for login"
  
  depends_on:
    - TASK-TASK-AUTH-001  # Backend implementation
    - TASK-TASK-AUTH-002  # Frontend implementation
    - TASK-TASK-DB-001    # Database schema
    
  can_parallel_with:
    - TASK-TASK-DOC-001   # Documentation
    
  blocks:
    - TASK-TASK-DEPLOY-001 # Deployment task
```

### Rule 7: Task Assignment Criteria

```yaml
task_assignment:
  criteria:
    skill_required:
      - backend: [Node.js, TypeScript, PostgreSQL]
      - frontend: [React, TypeScript, CSS]
      - fullstack: [All of above]
      - devops: [Docker, Kubernetes, CI/CD]
      
    experience_level:
      junior: [XS, S sized tasks]
      mid: [S, M sized tasks]
      senior: [M, L, XL sized tasks]
      
    specialization:
      security: [Security tasks, Auth implementation]
      performance: [Optimization, Caching, Database tuning]
      ui_ux: [Frontend, Accessibility, User experience]
```

### Rule 8: Definition of Done Template

Each task must have clear completion criteria:

```yaml
definition_of_done:
  development:
    - [ ] Code complete and follows standards
    - [ ] Self-review performed
    - [ ] No linting errors
    - [ ] Comments added for complex logic
    
  testing:
    - [ ] Unit tests written and passing
    - [ ] Integration tests passing
    - [ ] Manual testing completed
    - [ ] Edge cases tested
    
  documentation:
    - [ ] Code comments updated
    - [ ] API documentation updated
    - [ ] README updated if needed
    - [ ] Changelog entry added
    
  review:
    - [ ] Code review completed
    - [ ] Review comments addressed
    - [ ] Approved by reviewer
    
  traceability:
    - [ ] Linked to requirement ID
    - [ ] Design reference added
    - [ ] Test cases linked
```

### Rule 9: Task Tracking and Status

```yaml
task_status_workflow:
  states:
    backlog:
      description: "Not yet started"
      next: [ready]
      
    ready:
      description: "Ready to start, dependencies met"
      next: [in_progress]
      
    in_progress:
      description: "Being actively worked on"
      next: [review, blocked]
      
    blocked:
      description: "Cannot proceed due to dependency/issue"
      next: [in_progress]
      blocker_info_required: true
      
    review:
      description: "In code review or testing"
      next: [in_progress, done]
      
    done:
      description: "Completed and accepted"
      next: []
      
  transitions:
    start_work:
      from: ready
      to: in_progress
      trigger: "Developer assigns to self"
      
    submit_review:
      from: in_progress
      to: review
      trigger: "Pull request created"
      conditions: ["Tests passing", "Code complete"]
      
    complete:
      from: review
      to: done
      trigger: "Review approved and merged"
```

### Rule 10: Code Comment Traceability

Generate code comments that link back to requirements:

```yaml
code_comment_template:
  function_level:
    template: |
      /**
       * {function_description}
       * 
       * Implements: {requirement_id}
       * Design Ref: {design_id}
       * Task: {task_id}
       * 
       * @param {param_name} {param_description}
       * @returns {return_description}
       */
       
  class_level:
    template: |
      /**
       * {class_description}
       * 
       * Requirements: {requirement_ids}
       * Design Component: {component_id}
       * Epic: {epic_id}
       */
       
  complex_logic:
    template: |
      // {logic_description}
      // Requirement: {requirement_id} - {requirement_summary}
      // Design Decision: {design_decision_id}
```

## Task Generation Output Format

When converting design to tasks, produce:

```yaml
task_breakdown:
  epic:
    id: TASK-EPIC-{COMP}-001
    title: "Epic title"
    requirements: [REQ-IDs]
    design_refs: [DES-IDs]
    
  stories:
    - id: TASK-STORY-{COMP}-001
      title: "User story title"
      epic_id: TASK-EPIC-{COMP}-001
      acceptance_criteria: [list]
      story_points: number
      
  tasks:
    - id: TASK-TASK-{COMP}-001
      story_id: TASK-STORY-{COMP}-001
      title: "Task title"
      type: [backend|frontend|database|testing|documentation]
      estimated_hours: number
      assigned_to: unassigned
      status: backlog
      
      checklist:
        - [ ] Action item 1
        - [ ] Action item 2
        
      technical_details:
        files: [list of files]
        dependencies: [libraries/services]
        
      traceability:
        requirement: REQ-ID
        design: DES-ID
        component: COMP-ID
        interface: interface_name
        
  subtasks:
    - id: TASK-SUB-{COMP}-001
      parent_task: TASK-TASK-{COMP}-001
      title: "Subtask title"
      estimated_hours: number
      
  dependencies:
    graph:
      - task: TASK-ID
        depends_on: [TASK-IDs]
        blocks: [TASK-IDs]
        
  timeline:
    critical_path: [ordered list of tasks]
    parallel_tracks: [groups of parallel tasks]
    estimated_total: "X sprints"
```

## Example: Design to Task Breakdown

**Input Design Component**:
```yaml
component:
  id: COMP-AUTH-001
  name: AuthenticationService
  interfaces:
    - login
    - logout
    - refresh
```

**Output Tasks**:
```yaml
epic:
  id: TASK-EPIC-AUTH-001
  title: "Implement Authentication Service"
  
stories:
  - id: TASK-STORY-AUTH-001
    title: "As a user, I want to login"
    story_points: 8
    
tasks:
  - id: TASK-TASK-AUTH-001
    story_id: TASK-STORY-AUTH-001
    title: "Implement login endpoint backend"
    type: backend
    estimated_hours: 8
    checklist:
      - [ ] Create auth controller
      - [ ] Implement JWT generation
      - [ ] Add password validation
      - [ ] Create unit tests
    traceability:
      requirement: REQ-FUNC-AUTH-001
      design: DES-AUTH-001
      component: COMP-AUTH-001
      interface: login
      
  - id: TASK-TASK-AUTH-002
    story_id: TASK-STORY-AUTH-001
    title: "Create login form UI"
    type: frontend
    estimated_hours: 6
    checklist:
      - [ ] Design login form
      - [ ] Add form validation
      - [ ] Connect to API
      - [ ] Handle errors
    traceability:
      requirement: REQ-FUNC-AUTH-001
      design: DES-AUTH-001
      component: COMP-UI-001
```