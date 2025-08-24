# Design Rules: Translating EARS Requirements to Design

## Purpose
This document provides rules for agents to translate EARS requirements into detailed design specifications, maintaining full traceability between requirements and design decisions.

## Design Document Structure

### Design ID Format
```
DES-[COMPONENT]-[NUMBER]
```
Example: `DES-AUTH-001` (Authentication component design)

## Translation Rules

### Rule 1: Requirement to Component Mapping

For each EARS requirement, identify:

1. **Affected Components**: Which system parts implement this requirement
2. **Component Type**: 
   - Service (microservice, API service)
   - Module (library, package)
   - Function (specific functionality)
   - Data Store (database, cache)
   - Interface (UI, API)
   - Infrastructure (network, deployment)

3. **Responsibility Assignment**: Map requirement to component based on:
   - Single Responsibility Principle
   - Existing component capabilities
   - Minimal coupling between components

### Rule 2: EARS Pattern to Design Pattern Mapping

#### Event-Driven Requirements → Event-Driven Architecture
**EARS**: "WHEN [event] the system shall [action]"
**Design**:
```yaml
design_pattern: event-driven
components:
  event_producer:
    type: service
    publishes: [event_name]
  event_consumer:
    type: service
    subscribes: [event_name]
    implements: [action]
  message_broker:
    type: infrastructure
    technology: [Queue/Topic/Stream]
```

#### State-Driven Requirements → State Machine
**EARS**: "WHILE [state] the system shall [behavior]"
**Design**:
```yaml
design_pattern: state-machine
components:
  state_manager:
    states: [list of states]
    transitions: [state transition rules]
    behaviors: [state-specific behaviors]
```

#### Unwanted Behavior → Exception Handling
**EARS**: "IF [error] THEN the system shall [recovery]"
**Design**:
```yaml
design_pattern: circuit-breaker/retry/fallback
components:
  error_handler:
    error_types: [list of errors]
    recovery_strategies: [retry, fallback, circuit-break]
    monitoring: [alerts, logs]
```

### Rule 3: Non-Functional to Design Constraints

#### Performance Requirements
**Input**: "Response within 200ms"
**Design Constraints**:
- Caching strategy (Redis, in-memory)
- Database indexing requirements
- Connection pooling configuration
- Async processing where applicable
- CDN for static assets

#### Scalability Requirements
**Input**: "Support 1000 concurrent users"
**Design Constraints**:
- Horizontal scaling capability
- Load balancer configuration
- Stateless service design
- Database replication strategy
- Message queue for decoupling

#### Security Requirements
**Input**: "Encrypt sensitive data"
**Design Constraints**:
- Encryption at rest (AES-256)
- Encryption in transit (TLS 1.3)
- Key management service
- Access control lists
- Audit logging

### Rule 4: Design YAML Schema

```yaml
design_document:
  id: DES-[COMPONENT]-[NUMBER]
  version: "1.0.0"
  requirement_refs: [REQ-FUNC-XXX-001, REQ-FUNC-XXX-002]
  
  architecture:
    pattern: [layered|microservices|event-driven|serverless]
    style: [REST|GraphQL|gRPC|WebSocket]
    
  components:
    - id: COMP-[NAME]-001
      name: ComponentName
      type: [service|module|library|database]
      responsibility: "What this component does"
      requirements_implemented: [REQ-IDs]
      
      interfaces:
        - name: InterfaceName
          type: [REST|gRPC|internal|database]
          operations:
            - name: operationName
              input:
                - name: paramName
                  type: dataType
                  required: boolean
                  validation: "validation rules"
              output:
                type: dataType
                schema: "response schema"
              errors:
                - code: ERROR_CODE
                  message: "Error description"
              implements: REQ-FUNC-XXX-001
              
      dependencies:
        - component_id: COMP-XXX-001
          type: [sync|async|database]
          purpose: "Why this dependency exists"
          
      data_model:
        entities:
          - name: EntityName
            attributes:
              - name: attributeName
                type: dataType
                constraints: [unique|not-null|foreign-key]
            relationships:
              - type: [one-to-one|one-to-many|many-to-many]
                target: OtherEntity
                
      behavior:
        state_management:
          stateful: boolean
          state_store: [memory|redis|database]
        
        processing:
          sync_operations: [list]
          async_operations: [list]
          batch_operations: [list]
          
        error_handling:
          strategies:
            - error_type: "Type"
              strategy: [retry|fallback|circuit-breaker]
              config:
                max_retries: 3
                backoff: exponential
                
      non_functional:
        performance:
          response_time: "200ms"
          throughput: "1000 req/s"
        
        scalability:
          horizontal: true
          auto_scaling:
            min_instances: 2
            max_instances: 10
            trigger: "CPU > 70%"
            
        security:
          authentication: [JWT|OAuth2|API-Key]
          authorization: [RBAC|ACL]
          encryption: [TLS|AES-256]
          
      deployment:
        environment: [dev|staging|production]
        infrastructure:
          type: [container|serverless|VM]
          orchestration: [Kubernetes|ECS|Lambda]
        
        configuration:
          - name: CONFIG_NAME
            type: [env|file|secret]
            value: "value or reference"
```

### Rule 5: Requirement to Design Traceability

For each requirement, create traceable design elements:

```yaml
traceability_matrix:
  requirement_id: REQ-FUNC-AUTH-001
  design_elements:
    - component: COMP-AUTH-001
      interface: authenticateUser
      implementation_details:
        - Validate input credentials
        - Query user database
        - Generate JWT token
        - Return authentication response
    - component: COMP-DB-001
      interface: getUserByCredentials
      implementation_details:
        - Prepared statement for SQL injection prevention
        - Password hash comparison
        - User status check
```

### Rule 6: Design Decision Documentation

For each design choice, document:

```yaml
design_decision:
  id: DD-001
  title: "Authentication Strategy"
  requirement_refs: [REQ-FUNC-AUTH-001]
  
  context: "Need secure, scalable authentication"
  
  options_considered:
    - option: "Session-based"
      pros: ["Simple", "Server-controlled"]
      cons: ["Not scalable", "Stateful"]
    - option: "JWT-based"
      pros: ["Stateless", "Scalable", "Mobile-friendly"]
      cons: ["Token size", "Can't revoke easily"]
      
  decision: "JWT-based authentication"
  rationale: "Better suits microservices architecture and mobile clients"
  
  implications:
    - "Need token refresh mechanism"
    - "Implement token blacklisting for logout"
    - "Set appropriate token expiry"
```

### Rule 7: Interface Contract Generation

From EARS requirements, generate interface contracts:

**EARS**: "WHEN user submits order, the system shall validate inventory"

**Interface Contract**:
```yaml
interface:
  name: submitOrder
  version: "1.0"
  endpoint: POST /api/v1/orders
  
  request:
    headers:
      - name: Authorization
        type: string
        required: true
        pattern: "Bearer [token]"
    
    body:
      type: object
      properties:
        customer_id:
          type: string
          required: true
        items:
          type: array
          items:
            product_id: string
            quantity: integer
            
  response:
    success:
      status: 201
      body:
        order_id: string
        status: "pending|confirmed"
        estimated_delivery: date
        
    errors:
      - status: 400
        code: "INVALID_REQUEST"
      - status: 404
        code: "PRODUCT_NOT_FOUND"
      - status: 409
        code: "INSUFFICIENT_INVENTORY"
        
  implements: REQ-FUNC-ORD-001
```

### Rule 8: Data Flow Design

Map requirement data flow through components:

```yaml
data_flow:
  requirement: REQ-FUNC-DATA-001
  flow_name: "User Registration Flow"
  
  steps:
    - step: 1
      component: API_Gateway
      action: "Receive registration request"
      data_transformation: "Validate request format"
      
    - step: 2
      component: Auth_Service
      action: "Check user uniqueness"
      data_transformation: "Normalize email"
      
    - step: 3
      component: User_Service
      action: "Create user record"
      data_transformation: "Hash password, generate ID"
      
    - step: 4
      component: Database
      action: "Store user data"
      data_transformation: "None"
      
    - step: 5
      component: Email_Service
      action: "Send confirmation"
      data_transformation: "Generate confirmation token"
```

### Rule 9: Technology Selection Rules

Based on requirements, select appropriate technologies:

```yaml
technology_mapping:
  requirement_characteristics:
    - real_time: true
      suggested_tech: [WebSocket, Server-Sent Events, gRPC streaming]
    
    - high_throughput: true
      suggested_tech: [Kafka, Redis, Cassandra]
    
    - complex_queries: true
      suggested_tech: [PostgreSQL, Elasticsearch]
    
    - global_distribution: true
      suggested_tech: [CDN, Multi-region deployment, DynamoDB Global]
    
    - machine_learning: true
      suggested_tech: [Python services, TensorFlow, SageMaker]
```

### Rule 10: Design Validation Checklist

Before finalizing design, validate:

- [ ] All requirements have corresponding design elements
- [ ] No requirement is implemented in multiple places (DRY)
- [ ] Components have single responsibility
- [ ] Interfaces are versioned and backward compatible
- [ ] Error handling covers all EARS "IF" scenarios
- [ ] Performance constraints are achievable with design
- [ ] Security requirements are addressed at each layer
- [ ] Design is testable (unit, integration, system)
- [ ] Deployment strategy is defined
- [ ] Monitoring and observability are built-in

## Output Format for Agents

When translating EARS to design, produce:

```yaml
design_output:
  design_id: DES-[COMPONENT]-001
  implements_requirements: [REQ-IDs]
  
  summary: "Brief design description"
  
  components:
    [component definitions]
    
  interactions:
    [sequence/flow diagrams in text/mermaid format]
    
  design_decisions:
    [key decisions and rationale]
    
  risks:
    - risk: "Description"
      mitigation: "How addressed in design"
      
  traceability:
    requirements_to_components: [mapping]
    components_to_interfaces: [mapping]
    interfaces_to_operations: [mapping]
    
  validation:
    checklist_passed: true/false
    notes: "Any validation concerns"
```

## Example: EARS to Design Translation

**Input EARS**:
```
REQ-FUNC-AUTH-001: "WHEN user submits login credentials, the system shall authenticate the user within 2 seconds"
```

**Output Design**:
```yaml
design_id: DES-AUTH-001
implements_requirements: [REQ-FUNC-AUTH-001]

summary: "JWT-based authentication service with Redis session cache"

components:
  - id: COMP-AUTH-001
    name: AuthenticationService
    type: microservice
    
    interfaces:
      - name: login
        type: REST
        endpoint: POST /auth/login
        input:
          - username: string
          - password: string
        output:
          - access_token: string
          - refresh_token: string
          - expires_in: integer
        implements: REQ-FUNC-AUTH-001
        
    dependencies:
      - component_id: COMP-USER-DB-001
        type: database
        purpose: "Verify user credentials"
      - component_id: COMP-REDIS-001
        type: cache
        purpose: "Cache session for performance"
        
    non_functional:
      performance:
        response_time: "< 200ms with cache, < 2s without"
        caching_strategy: "Redis with 5-minute TTL"
        
design_decisions:
  - id: DD-AUTH-001
    decision: "Use JWT instead of sessions"
    rationale: "Stateless, scalable for microservices"
    
traceability:
  REQ-FUNC-AUTH-001:
    components: [COMP-AUTH-001]
    interfaces: [login]
    performance_guarantee: "Redis cache ensures < 2s response"
```