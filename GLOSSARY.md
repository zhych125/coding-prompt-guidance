# Business Domain Glossary

## Purpose
This glossary defines business-specific terms, domain concepts, and technical terminology to ensure consistent understanding across requirements, design, and implementation. Each term should be unambiguous and precisely defined.

## Template for Terms
```yaml
Term: [Name]
Definition: [Clear, concise definition]
Context: [When/where this term is used]
Example: [Concrete example if applicable]
Related: [Related terms]
Not to be confused with: [Similar terms that mean different things]
```

## Business Domain Terms

### User Management

**User**
- Definition: An authenticated entity that can interact with the system
- Context: Any person or service account that has credentials
- Example: "john.doe@company.com" with role "analyst"
- Related: Account, Profile, Identity
- Not to be confused with: Visitor (unauthenticated), Session (temporary state)

**Role**
- Definition: A named set of permissions that defines what actions a user can perform
- Context: Authorization and access control
- Example: Admin, Editor, Viewer, Contributor
- Related: Permission, Access Level, Privilege
- Not to be confused with: User Group (collection of users), Department (organizational unit)

**Session**
- Definition: A time-bounded interaction between a user and the system
- Context: Active period from login to logout or timeout
- Example: 30-minute inactive timeout, 8-hour maximum duration
- Related: Authentication Token, Cookie, State
- Not to be confused with: User (persistent entity), Connection (network level)

### Data Processing

**Transaction**
- Definition: An atomic unit of work that either completes fully or rolls back entirely
- Context: Database operations, financial operations, state changes
- Example: Transfer $100 from Account A to Account B
- Related: Commit, Rollback, ACID properties
- Not to be confused with: Request (may not be atomic), Event (notification of change)

**Pipeline**
- Definition: A series of processing stages where output of one stage is input to the next
- Context: Data transformation, ETL processes, CI/CD
- Example: Raw Data → Validation → Transformation → Storage → Analytics
- Related: Stage, Step, Workflow
- Not to be confused with: Queue (storage mechanism), Stream (continuous flow)

**Batch**
- Definition: A collection of items processed together as a single unit
- Context: Bulk operations, scheduled processing
- Example: Process 1000 records every hour
- Related: Job, Schedule, Bulk Operation
- Not to be confused with: Stream (continuous), Real-time (immediate)

### System States

**Active**
- Definition: Entity is currently operational and available for use
- Context: Services, users, features, subscriptions
- Example: Active subscription can access premium features
- Related: Enabled, Online, Available
- Not to be confused with: Idle (active but not in use), Pending (not yet active)

**Suspended**
- Definition: Temporarily disabled but can be reactivated without data loss
- Context: Accounts, services, processes
- Example: Account suspended for payment issues
- Related: Paused, On Hold, Disabled
- Not to be confused with: Terminated (permanent), Blocked (security measure)

**Archived**
- Definition: Removed from active use but retained for historical/compliance purposes
- Context: Data retention, audit trails
- Example: Orders older than 2 years moved to archive storage
- Related: Historical, Backup, Cold Storage
- Not to be confused with: Deleted (removed), Inactive (may still be current)

### Business Logic

**Threshold**
- Definition: A predefined limit that triggers an action when exceeded
- Context: Monitoring, alerts, automatic scaling
- Example: CPU usage > 80% triggers scaling action
- Related: Limit, Boundary, Trigger Point
- Not to be confused with: Target (desired value), Average (statistical measure)

**SLA (Service Level Agreement)**
- Definition: Formal commitment for service performance and availability
- Context: Uptime guarantees, response times, resolution times
- Example: 99.9% uptime, < 200ms response time
- Related: SLO, SLI, Performance Metric
- Not to be confused with: Best Effort (no guarantee), Target (goal not commitment)

**Tenant**
- Definition: An isolated instance of the application serving a specific customer
- Context: Multi-tenant SaaS applications
- Example: Company A's data isolated from Company B
- Related: Organization, Customer, Instance
- Not to be confused with: User (individual), Environment (dev/staging/prod)

### Integration Terms

**Webhook**
- Definition: HTTP callback triggered by specific events
- Context: Event-driven integrations, notifications
- Example: POST to https://client.com/webhook when order completes
- Related: Callback, Event Handler, Notification
- Not to be confused with: API (request-response), Polling (client-initiated)

**Endpoint**
- Definition: A specific URL that accepts requests in an API
- Context: REST APIs, service interfaces
- Example: POST /api/v1/users/create
- Related: Route, Resource, URI
- Not to be confused with: Service (entire application), Method (HTTP verb)

**Payload**
- Definition: The data body of a request or response
- Context: API calls, message passing
- Example: JSON object containing user details
- Related: Body, Data, Content
- Not to be confused with: Headers (metadata), Parameters (URL/query)

### Time-Related Terms

**Real-time**
- Definition: Processing that happens immediately with minimal delay (<100ms)
- Context: Live updates, streaming data
- Example: Stock price updates, chat messages
- Related: Synchronous, Immediate, Live
- Not to be confused with: Near real-time (small delay), Batch (delayed processing)

**Asynchronous**
- Definition: Operations that don't block waiting for completion
- Context: Background jobs, message queues
- Example: Email sending, report generation
- Related: Non-blocking, Queue, Promise
- Not to be confused with: Synchronous (blocking), Parallel (simultaneous)

**Retention Period**
- Definition: Duration for which data must be stored before deletion
- Context: Compliance, storage management
- Example: Audit logs retained for 7 years
- Related: TTL, Expiry, Archive Policy
- Not to be confused with: Backup (for recovery), Cache (for performance)

### Validation Terms

**Sanitization**
- Definition: Cleaning input data to remove potentially harmful content
- Context: Security, data integrity
- Example: Removing SQL keywords from user input
- Related: Validation, Filtering, Escaping
- Not to be confused with: Validation (checking format), Encoding (character conversion)

**Idempotent**
- Definition: Operation that produces same result regardless of how many times executed
- Context: API design, retry logic
- Example: PUT request to update user profile
- Related: Safe, Deterministic, Repeatable
- Not to be confused with: Unique (one-time), Cached (stored result)

## Domain-Specific Examples

### E-Commerce Domain
- **Cart**: Temporary collection of items for purchase
- **Checkout**: Process of completing a purchase
- **SKU**: Stock Keeping Unit - unique product identifier
- **Inventory**: Available quantity of products
- **Fulfillment**: Process from order to delivery

### Financial Domain
- **Ledger**: Complete record of financial transactions
- **Reconciliation**: Matching transactions across systems
- **Settlement**: Final transfer of funds
- **Posting**: Recording transaction in accounts
- **Accrual**: Revenue/expense recognition when earned/incurred

### Healthcare Domain
- **Patient**: Individual receiving medical care
- **Encounter**: Single interaction between patient and provider
- **Claim**: Request for payment to insurance
- **Prior Authorization**: Approval before service delivery
- **Formulary**: List of approved medications

## Usage Guidelines

1. **When to Add Terms**:
   - Term appears in multiple requirements
   - Term has specific meaning in your domain
   - Common word with special meaning in context
   - Potential for ambiguity or confusion

2. **How to Define**:
   - Use clear, simple language
   - Avoid circular definitions
   - Include examples when helpful
   - Specify what it's NOT when confusion likely

3. **Maintenance**:
   - Review when requirements change
   - Update when ambiguity discovered
   - Version control all changes
   - Link to requirements using term