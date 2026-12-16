# Neurofy --- Project Handoff & Architecture Context

**Purpose:** Transfer the Neurofy discussion from the previous chat into
the dedicated ChatGPT Project. **Source boundary:** This document is
based only on the Neurofy-related discussion and the 21-page "Webhook
and Integration API Requirements" PDF present in that chat. It
intentionally excludes unrelated projects and profile information.
**Status:** Working context, not a final approved architecture
specification.

------------------------------------------------------------------------

## 1. How to use this document

Continue the architecture discussion from this context. Do not treat
every idea below as an approved decision.

The document distinguishes:

-   **Confirmed / accepted:** explicitly stated or accepted by the user.
-   **Current direction:** the approach the conversation was moving
    toward, but which may still need detailed design.
-   **Proposal:** an assistant recommendation that has not necessarily
    been approved.
-   **Open:** requires a decision.

Do not repeat questions already answered. Ask one important question at
a time. Keep responses concise and conversational unless the user asks
for a full document or detailed analysis.

The user wants to understand and validate requirements first, then
assign each requirement to the appropriate engine or Directus
capability, and only then design implementation.

------------------------------------------------------------------------

## 2. Product and system context

Neurofy is an IoT platform. It receives information from devices and
sensors, processes that information, stores it in the appropriate system
entities, and is intended to communicate with external customer systems.

The current architecture is Directus-centric. Directus is the central
backend/data-management platform in the current MVP. Several engines are
discussed as logical responsibility areas. Their names do not
automatically mean that each one must be a separately deployed
microservice.

The architecture components discussed in this chat are:

-   Directus
-   Gateway Engine
-   Event Engine
-   Integration Engine
-   Job Engine
-   Schedule Engine
-   Log Engine
-   API Gateway capability
-   Web frontend
-   Mobile application
-   External customer systems

The user has not stated that every engine must be an independent
microservice. Keep deployment topology separate from logical
responsibility boundaries.

------------------------------------------------------------------------

## 3. Directus: core platform and implementation philosophy

### 3.1 Directus is the fixed core for the current phase

**Confirmed direction:** - Directus is the core of the MVP. - The user
expects to continue using Directus for approximately the next two
years. - There is no near-term plan to replace Directus. - A possible
replacement may be reconsidered closer to product finalization, if there
is a real reason.

Do not propose replacing Directus as a default architectural
improvement.

### 3.2 Prefer Directus Flows

**Confirmed development principle:**

> Use Directus Flows wherever they can reasonably meet the requirement.
> Write custom code or an Extension only when a Flow cannot adequately
> implement the needed behavior.

The goal is to keep MVP delivery fast and flexible, reduce unnecessary
custom code, and avoid premature complexity.

This does not mean that every requirement must be forced into a Flow. If
there is a genuine technical limitation, an Extension or another
implementation mechanism can be considered.

### 3.3 Directus as the communication center

The discussion described Directus as the central point through which the
backend, engines/microservices, web frontend, mobile app, and external
integrations communicate.

Conceptually:

``` text
Web Frontend ─┐
Mobile App ───┤
Engines ──────┼──> Directus ───> Data / Flows / Backend capabilities
External APIs ┘
```

This is a high-level description, not a finalized protocol diagram. The
exact use of REST, GraphQL, Flows, Extensions, queues, or internal
service calls remains a technical design matter.

------------------------------------------------------------------------

## 4. Gateway Engine

### 4.1 Current device-data path

The user described an existing, implemented device ingestion path:

``` text
Device / Sensor
      |
     MQTT
      |
Gateway Engine
      |
  Device Log
      |
Decode / Process
      |
Relevant Entity
```

The flow is:

1.  Devices/sensors send data through MQTT.
2.  Gateway Engine receives the data.
3.  The raw information is recorded in Device Log.
4.  The data is subsequently decoded/processed.
5.  The resulting information is written to the relevant Entity.

This path already exists in the system.

### 4.2 Confirmed decisions

-   All device/sensor data must pass through Gateway Engine.
-   There is no alternate device-data ingress path.
-   Gateway Engine is a fixed/core component.
-   Gateway Engine is not currently considered an optional or removable
    component.

### 4.3 Integration Engine and the standard ingestion path

A key architecture question was whether Integration Engine should write
directly to core Entities or use the same standard data-ingestion route.

The user explicitly agreed with the principle that Integration Engine
should use the standard ingestion path rather than creating a separate
route for changing core data.

Conceptual direction:

``` text
External Customer System
          |
   Integration Engine
          |
 Standard Data Ingestion Path
          |
 Validation / Processing
          |
 Relevant Entity
```

The discussion referred to using the Gateway/standard processing path.
The exact technical mechanism is not yet designed. Do not assume that
external integration payloads are literally MQTT messages or that the
current device protocol can be reused unchanged. The accepted point is
the **single standard path for creating/updating core data**, not a
finalized implementation detail.

The intended benefits are: - one standard entry path for data changes; -
consistent validation and business rules; - consistent logging and event
behavior; - fewer parallel paths and less duplicated logic.

------------------------------------------------------------------------

## 5. Event Engine

### 5.1 Role

Event Engine is intended to be the central mechanism for recognizing
meaningful system events, evaluating rules, and triggering actions.

A key design principle established in the discussion:

> Notification is not the center of the system. Event Engine is the
> center; Notification is only one possible action/output.

### 5.2 Raw Event and Business Event

The discussion distinguished two useful concepts.

**Raw Event:** a technical event that occurred in the underlying system.

Example:

``` text
user_profiles.items.update
```

**Business Event:** a meaningful business-level occurrence.

Examples:

``` text
user.role_changed
service.completed
asset.delivered
asset.picked_up
asset.missing_suspected
```

Conceptual flow:

``` text
Directus Trigger
       |
    Raw Event
       |
 Event Processing
       |
  Business Event
       |
   Event Rules
       |
     Actions
```

For the MVP, the implementation may simplify or combine some steps. The
distinction between technical/raw events and business events remains
useful.

### 5.3 Events collection --- proposed data model

A proposed `events` collection may include:

``` text
id
event_type
company
source_collection
source_item_id
actor
payload
status
created_at
processed_at
```

Example:

``` json
{
  "event_type": "user.role_changed",
  "company": 1,
  "source_collection": "user_profiles",
  "source_item_id": 19,
  "payload": {
    "old_role": "operator",
    "new_role": "report_viewer"
  }
}
```

Possible statuses discussed:

``` text
pending
processing
processed
failed
ignored
```

These fields/statuses were suggestions, not a finalized schema.

Important principle: an Event does not necessarily need to trigger an
Action. Some events may simply be recorded.

### 5.4 Event Types --- proposed collection

A possible `event_types` collection:

``` text
key
name
description
category
active
```

Examples:

``` text
user.role_changed
service.completed
asset.missing_suspected
invoice.under_billed
```

The purpose is to define and manage known event types in a controlled
way.

### 5.5 Event Rules --- proposed collection

The proposed `event_rules` collection replaces the narrow concept of
`notification_rules`.

Rules should not be limited to notifications. A rule can evaluate
conditions and trigger multiple kinds of action.

Example:

``` text
Rule:
Missing Asset Detection

Event Type:
asset.activity_checked

Condition:
last_scan_days > 7

Actions:
- Create Alert
- Send Notification
- Create Task
```

Conceptually:

``` text
Event
  |
Event Rule
  |
Conditions
  |
Actions
```

The exact timing/order of event persistence versus rule evaluation still
needs to be specified carefully. Earlier diagrams in the discussion
showed more than one possible ordering. Do not assume this is fully
settled.

------------------------------------------------------------------------

## 6. Alert and Notification are different entities

This was an important conceptual decision.

### 6.1 Alert

An Alert represents a business condition, risk, issue, or exception that
requires attention or follow-up.

Examples:

``` text
Missing Asset
Overdue Pickup
Location Mismatch
Billing Exception
Critical Damage
```

Example Alert:

``` text
Title: Asset Missing Suspected
Type: MISSING_ASSET_SUSPECTED
Severity: High
Status: Open
Asset: Asset-123
Company: Company-1
Source Event: Event-456
```

Possible Alert statuses discussed:

``` text
Open
Acknowledged
In Progress
Resolved
Dismissed
```

These are proposed values, not a confirmed final enum.

### 6.2 Notification

A Notification is a message that informs a user or recipient about
something.

Example:

``` text
You have a new missing asset alert.
```

A user reading or dismissing a Notification does not automatically
resolve the underlying Alert.

For example:

``` text
Alert:
Asset Missing
Status: Open

Notification:
You have a new missing asset alert.
```

The Alert remains Open until the business issue is actually resolved or
dismissed through the appropriate workflow.

### 6.3 Relationship

One Alert may produce multiple Notifications:

``` text
Alert
  ├── In-App Notification
  ├── Email
  └── SMS
```

An Alert may also exist without any Notification and appear only in a
dashboard.

A Notification may exist without an Alert. Example: `service.completed`
may simply notify someone that a service completed successfully.

### 6.4 Notifications collection --- current fields mentioned

The user described these existing fields:

``` text
status
company
rule
source_collection
item_id
payload
recipients
channels
notification_type
message_title
message_text_body
message_email_body
```

Proposed additional optional relationships:

``` text
event
event_rule
alert
```

The `alert` relationship should be optional because not every
Notification is related to an Alert.

### 6.5 Notification delivery logs

The existing `notification_delivery_logs` collection was considered
appropriate to retain.

A Notification may have separate deliveries:

``` text
Notification
  ├── In-App Delivery
  ├── Email Delivery
  └── SMS Delivery
```

Example:

``` text
In-App: Sent
Email: Sent
SMS: Failed
```

------------------------------------------------------------------------

## 7. Integration Engine

### 7.1 Current role and direction

Integration Engine is responsible for communication between Neurofy and
external/customer systems.

The requirements document describes both Push/Webhook and Pull/REST API.
However, the user clarified the actual current usage:

-   The current real use case has mostly been outbound: Neurofy sends
    data to external/customer systems.
-   No current requirement has been established for ingesting data from
    those external systems.
-   If inbound requirements arise later, the user will specify them.
-   Real-time integration is not currently required.
-   Scheduled synchronization and manual synchronization are sufficient
    for the current direction.

Do not turn the document's broad Push/Pull scope into an assumption that
both directions are already required in the current implementation.

### 7.2 Connector approach

When integrating with a specific important external system, the user
prefers a dedicated Connector/Extension for that system.

The user's own data model differs from customer data models. The system
should not force every customer to use one generic data structure when
the customer owns and understands their own structure.

Principles: - Use a dedicated connector for important named external
systems when appropriate. - Respect the customer's data ownership and
model. - Do not impose one universal customer-side schema without a real
requirement. - Data ownership may depend on the particular data and
integration.

### 7.3 Integration responsibilities to consider

The requirements document mentions: - Integration creation and
management; - external-system identification; - credentials and security
settings; - Webhook configuration; - event subscriptions; - asset
scope; - delivery settings; - connection tests; -
activation/deactivation; - delivery status and history; - outbound data
transfer; - REST API access for external systems; - monitoring and
health.

These are requirements to assess, not a final allocation of every
function to Integration Engine.

### 7.4 Integration and data ingestion

For any inbound data that is eventually supported, the agreed principle
is to use the platform's standard ingestion path rather than bypassing
it and writing directly into core Entities.

------------------------------------------------------------------------

## 8. Job Engine and Schedule Engine

### 8.1 Schedule Engine and Cron

The future Job Engine / Schedule Engine arrangement is expected to work
with Cron.

Cron should trigger a normal Job. Cron itself should not own the
business execution/retry lifecycle.

### 8.2 Retry ownership

**Explicit user decision:**

> Retry responsibility belongs to Job Engine, not Cron.

Conceptually:

``` text
Cron / Scheduler
       |
   Trigger Job
       |
    Job Engine
       |
   Execute Job
       |
   Failure?
       |
 Retry Management
```

The exact retry policy, backoff, maximum attempts, and persistence model
are not yet decided.

### 8.3 Integration execution modes

The user said real-time integration is not needed at this stage. Manual
and scheduled synchronization are enough.

------------------------------------------------------------------------

## 9. Log Engine

The discussion assigned the responsibility for history and logs to Log
Engine.

In particular, Integration history and delivery/operation logs should be
handled in the Log Engine area rather than inventing a separate
unrelated logging subsystem inside every engine.

The requirements document mentions logs such as: - API requests; - API
responses; - Webhook deliveries; - authentication failures; - rate-limit
events; - Integration status changes; - retries and failures.

The precise division between operational logs, business history, audit
records, and delivery records remains to be designed. Do not assume
every kind of record must be stored in one collection or one physical
log store.

------------------------------------------------------------------------

## 10. API Gateway

### 10.1 Initial question

The possibility of implementing API Gateway as a separate microservice
was discussed.

### 10.2 Current conclusion for MVP

The user and assistant concluded that a separate API Gateway
microservice is not currently necessary because Directus already
provides most of the required capabilities.

Two gaps were identified in the discussion:

1.  A stronger security/front-door layer for external endpoints and
    requests was desired. The exact threat model and technical meaning
    of the security requirement were not fully clarified.
2.  Better and more controlled external URLs for Directus Flows were
    desired, instead of exposing default Flow URLs directly.

### 10.3 Current implementation direction

The proposed direction is to implement the missing API Gateway-like
behavior through a Directus Extension, if required, rather than
introducing a separate microservice for the MVP.

Conceptually:

``` text
External Request
       |
API Gateway capability / Extension
       |
    Directus
       |
  APIs / Flows / Backend Logic
```

This is a current direction, not a complete security architecture. The
exact security layer, endpoint routing, authentication,
WAF/reverse-proxy requirements, and URL mapping still need design.

------------------------------------------------------------------------

## 11. Feature Flags versus Configuration

This topic was explicitly discussed and corrected after the user
clarified the deployment model.

### 11.1 Initial idea

A Feature Flag capability was proposed to enable/disable features by
tenant, connector, or environment without a deployment.

The user initially agreed to discuss it, then clarified the actual
context.

### 11.2 User clarification

The system is not planned to be installed separately on each customer's
server. It is one centrally hosted service.

A feature or capability may be enabled for one customer and disabled for
another, but this is primarily a matter of per-customer/service
configuration.

### 11.3 Current decision

**A separate Feature Flag Engine is not needed for the MVP.**

Use Directus configuration/settings to manage: - Integration
active/inactive; - Webhook active/inactive; - Event Subscription
enabled/disabled; - customer-specific availability/configuration of
capabilities.

Conceptual examples:

``` text
Integration: Active / Inactive
Webhook: Active / Inactive
Event Subscription: Enabled / Disabled
Customer Configuration: Available Capabilities
```

The distinction matters: - Configuration is ordinary operational setup
for each integration/customer. - A full Feature Flag system would be a
more general release/rollout/experimentation mechanism.

A dedicated Feature Flag Engine is not part of the current MVP
direction. If advanced use cases such as A/B testing or gradual rollout
arise later, revisit them then.

------------------------------------------------------------------------

## 12. The 21-page Webhook and Integration API Requirements PDF

### 12.1 Document identity and status

The chat included a 21-page PDF titled:

**«نیازمندیهای سیستم Webhook و Integration API»**

The user explained that a colleague prepared it with AI assistance and
had not fully reviewed/validated all of it.

The user wants to understand what the document actually requests and
then map those requirements to the Neurofy architecture.

**Critical working rule agreed in the chat:**

> Treat this PDF as a Requirements document, not as an Architecture
> document.

It describes what capabilities may be needed. It does not decide which
engine owns each feature, whether a component is a microservice, or how
the feature should be implemented.

Do not silently promote its suggestions into approved requirements or
architecture decisions. Validate them with the user.

### 12.2 Purpose stated in the PDF

The document says the IoT platform should connect to external systems
using two methods:

-   Push / Webhook: automatically send information when an Event occurs.
-   Pull / REST API: external systems can request their permitted Asset
    information on demand.

It gives examples such as device data, service completion, device
status, and other Event types.

The document's broad Pull requirement is not the same as the user's
statement about current implementation. Current real usage has mainly
been outbound; inbound requirements have not yet been established.

### 12.3 Core concepts in the PDF

The PDF identifies:

-   Tenant / Customer;
-   Asset;
-   Event;
-   Integration.

It describes an Integration as potentially containing: - Customer; -
External System; - API Credentials; - Webhook Configuration; - Event
Subscriptions; - Delivery Settings; - Security Settings; - Status.

### 12.4 Integration management requirements

The PDF mentions: - create, edit, enable/disable, delete; - list
existing Integrations; - view status; - view creation and modification
dates; - identify the owning Customer; - identify the external system; -
select Integration type.

Types listed:

``` text
Webhook
API Access
Webhook + API Access
```

### 12.5 Webhook configuration requirements

The PDF mentions: - register/edit Webhook URL; - enable/disable
Webhook; - choose Events to send; - choose Assets in scope; - test
Webhook; - view status; - view last successful/failed send; - view
successful/failed counts.

### 12.6 Event Subscription requirements

A Customer or Integration should be able to choose which Events are
sent.

Examples in the PDF:

``` text
Service Completed
Tank Level Changed
Device Offline
```

It describes enabling/disabling Events, viewing active Events, changing
subscriptions, subscribing to multiple Events, and potentially
subscribing to all permitted Events.

### 12.7 Asset Scope requirements

The PDF says an Integration should be linked to a Customer and
restricted to that Customer's Assets.

It mentions: - selecting all Customer Assets; - selecting particular
Assets or groups; - adding/removing Assets from scope; - ensuring an
Integration cannot access another Customer's Assets.

### 12.8 Webhook Payload requirements

The PDF proposes a standard payload containing:

``` text
Event ID
Event Type
Event Time
Asset ID
Device ID (if applicable)
Customer / Tenant ID
Event Data
Schema Version
```

The exact payload contract is left for the design stage.

### 12.9 Webhook Delivery requirements

The PDF requests: - automatic Event sending; - send timestamp; - HTTP
response status; - success/failure result; - attempt count; - scope
filtering; - Retry; - manual resend of failed Events.

### 12.10 Retry and Delivery status requirements

Retry features listed: - retry failed requests; - maximum retry count; -
retry interval/delay; - distinguish retryable from non-retryable
errors; - record each attempt; - update final Delivery status.

Examples of retryable errors given:

``` text
Timeout
Connection Error
HTTP 5xx
```

Example Delivery statuses:

``` text
Pending
Processing
Delivered
Failed
Retrying
Expired
```

The document also asks for Delivery history showing Event, Asset, send
time, destination URL, HTTP status, retry count, final status, last
attempt, and error. Secrets must not be shown.

The architectural responsibility for retry must respect the already
accepted decision that Job Engine owns Retry, not Cron. The exact
collaboration between Integration Engine and Job Engine remains to be
designed.

### 12.11 Webhook security requirements

The PDF lists possible authentication methods:

``` text
API Key
Bearer Token
HMAC Signature
```

It asks for secure Secret storage and for Secrets not to be fully
displayed in the UI or logs.

It also discusses signature-related headers:

``` text
Signature
Timestamp
Event ID
```

The exact signature method is deferred to security design.

### 12.12 Webhook test requirements

The PDF requests: - test event; - select Event for test; - show HTTP
response; - show test success/failure; - show response time; - test
before activation.

A test must not create a real business Event.

### 12.13 REST API requirements

The PDF proposes secure, tenant-aware APIs for external systems. An API
client should only access its permitted Customer/Asset data.

It lists possible authentication approaches:

``` text
API Key
OAuth 2.0 / Client Credentials
JWT
```

The document explicitly leaves the final authentication choice to
architecture/security design.

### 12.14 API Client Management

The PDF mentions: - create API Client; - enable/disable; - delete; -
create/change/revoke credentials; - show creation time; - show last-used
time; - do not display full Secrets after creation.

### 12.15 API endpoints and data access

The PDF lists possible API capabilities:

**Asset API** - get one Asset; - list Assets; - search/filter; -
pagination/sorting; - status and specifications.

**Device API** - get one Device; - list Devices; - search; - status; -
latest data; - Asset relationship.

**Latest Device Data API** Examples:

``` text
GPS
Temperature
Humidity
Occupancy
Battery
Tank Level
Orientation
Device Status
```

**Historical Data API** Filters by Asset, Device, Event Type, Data Type,
date/time range, pagination, sorting.

**Event API** Get Events by Asset or Device, filter by Event Type and
date/time, pagination and sorting.

**Service API** Conditional requirement for Service Management
information, such as completed services, Asset-related services, service
confirmation and status.

**Alert / Notification API** Conditional requirement if system Alerts
are enabled; includes retrieving Alerts by Asset, type, status,
date/time, new Alerts, and resolved Alerts.

These are capabilities proposed in the PDF. Their MVP priority and
actual need have not yet been validated.

### 12.16 API quality and reliability requirements

The PDF asks for:

**Pagination** - page or cursor; - page size; - next page; - previous
page if needed; - total count if needed.

**Filtering** Examples: Asset ID, Device ID, Event Type, Status, date
range, Customer Scope.

**Incremental Data Retrieval** Examples:

``` text
Since Timestamp
Since Event ID
Cursor
Last Updated
```

**Idempotency** Repeated processing of an Event should not create
duplicate effects. Event IDs should allow duplicate detection.

**Rate Limiting** Limits by request, Client, or Customer, with
configurable thresholds and appropriate responses.

**Standard API Error Handling** Examples:

``` text
Unauthorized
Forbidden
Not Found
Bad Request
Validation Error
Rate Limit
Server Error
```

**API Versioning** Example `v1`, with future versions introduced without
breaking old Integrations.

**API Documentation** Endpoints, methods, authentication, parameters,
request/response examples, errors, rate limits, versions, and Webhook
Events.

### 12.17 Logging, monitoring, and health

The PDF asks to record: - API requests/responses; - Webhook
deliveries; - authentication failures; - rate-limit events; -
Integration status changes.

It also requests metrics such as: - successful/failed Webhooks; - retry
counts; - last Event sent; - last Integration error; - API request/error
counts; - Integration health.

Example health states:

``` text
Healthy
Warning
Failed
Disabled
```

The discussion assigned history/log responsibility to Log Engine, but
exact storage boundaries and the distinction between operational logs,
audit trails, and delivery records remain open.

### 12.18 Admin UI and permissions

The PDF proposes an Integration administration area with: - Integration
list; - Customer; - type and status; - Webhook status; - last
activity; - general/API/Webhook settings; - Event subscriptions; - Asset
scope; - delivery history; - logs.

It also lists permissions such as: - view/create/edit/delete
Integration; - manage Webhook; - manage API credentials; - view logs; -
view delivery history; - test Webhook.

A user must not access or modify Integrations belonging to another
Customer.

### 12.19 Audit Trail and security

The PDF asks to audit changes to: - Integration; - Webhook; -
credentials; - Event subscriptions; - Asset scope.

Audit records should identify action, user, and timestamp.

Security requirements include: - secure credential storage; - no Secrets
in UI/logs; - HTTPS; - tenant-aware Asset access; - shared
access-control model for API and Webhook.

### 12.20 Further Webhook and Integration reliability requirements

The PDF also mentions: - Webhook Event filtering; - Webhook payload
versioning; - automatic and manual retry; - showing failure reasons and
last response; - marking failures as resolved; - pausing problematic
Webhooks; - dead-letter / failed-event handling after retry
exhaustion; - manual replay/resend; - configurable/default Webhook
timeout; - identifying the external Customer, Integration, and API
Client for each request; - API usage tracking by Integration.

### 12.21 Integration lifecycle and onboarding

Example lifecycle in the PDF:

``` text
Created
   ↓
Configured
   ↓
Active
   ↓
Suspended
   ↓
Disabled
```

Suggested onboarding:

``` text
Choose Customer
      ↓
Define Integration
      ↓
Choose Type
      ↓
Configure Authentication
      ↓
Configure Webhook
      ↓
Choose Events
      ↓
Define Asset Scope
      ↓
Test Connection
      ↓
Activate
```

### 12.22 Phase 2 suggestions in the PDF

The PDF explicitly labels these as possible later-phase capabilities,
not mandatory first-version features:

-   OAuth 2.0;
-   multiple Webhooks per Integration;
-   Event transformation;
-   custom Webhook headers;
-   custom payload mapping;
-   Webhook/API IP allowlists;
-   sandbox environment;
-   Integration marketplace;
-   self-service setup;
-   API usage dashboard;
-   automated Integration health alerts;
-   Webhook replay;
-   bulk data export API.

Do not automatically include these in MVP.

### 12.23 Expected architecture outputs listed by the PDF

The PDF expects the architecture team to define:

``` text
Integration Architecture
Webhook Architecture
API Architecture
Authentication Model
Authorization Model
Tenant / Asset Scope Model
Event Model
Webhook Queue / Processing Model
Retry Strategy
Failure Handling
API Versioning Strategy
Webhook Versioning Strategy
Rate Limiting Strategy
Logging Strategy
Audit Strategy
Security Model
Database Changes
API Contract
Webhook Contract
Monitoring and Alerting Architecture
```

The document's overall success criterion is that external systems can
receive desired Events through Push and retrieve permitted Asset data
through Pull, with both paths secure, controllable, observable, and
extensible.

------------------------------------------------------------------------

## 13. Requirement-to-architecture working method

The user explicitly wants to examine what the colleague's document
requests without distorting those requirements into an architecture
prematurely.

Use this method for each requirement:

``` text
Requirement from source
        |
Understand exact meaning
        |
Validate whether it is really needed
        |
Check existing architecture decisions
        |
Assign logical owner / engine
        |
Determine whether Directus Flow is enough
        |
If not, identify Extension or other implementation
        |
Only then design the technical implementation
```

For each requirement, record: 1. Original requirement and wording. 2.
Whether it is accepted, rejected, deferred, or needs clarification. 3.
Which engine or platform component owns it. 4. Whether it can be
implemented with Directus/Flows. 5. Whether custom code is actually
necessary. 6. Dependencies on other engines. 7. MVP or later phase. 8.
Any architecture change required and why.

The file is AI-assisted and not fully validated by the colleague. It
must be reviewed, not blindly adopted.

------------------------------------------------------------------------

## 14. Confirmed decisions and current directions at a glance

  -----------------------------------------------------------------------
  Topic                               Current status
  ----------------------------------- -----------------------------------
  Directus as current core            Confirmed

  Continue with Directus for roughly  User's stated expectation
  two years                           

  Prefer Directus Flows               Confirmed principle

  Custom Extension only when          Confirmed principle
  necessary                           

  Gateway Engine                      Fixed/core component

  All device data through Gateway     Confirmed
  Engine                              

  Existing MQTT → Gateway → Device    Existing implementation
  Log → Decode → Entity path          

  Integration writes through standard User agreed to principle
  ingestion path                      

  Event Engine as central             Current architecture direction
  event/action mechanism              

  Raw Event vs Business Event         Discussed design concept
  distinction                         

  Alert and Notification are separate Accepted architecture principle

  Notification is one Event Engine    Accepted principle
  action, not the center              

  Job Engine owns Retry               Explicit user decision

  Cron triggers a normal Job          Confirmed direction

  No real-time Integration            User clarified
  requirement currently               

  Manual and scheduled Integration    User clarified
  sync are enough currently           

  Dedicated Connector for important   User preference
  named systems                       

  Do not force one customer data      User's stated principle
  model                               

  Integration inbound data must use   User agreed to principle
  standard ingestion route            

  Log/history responsibility belongs  Agreed direction
  to Log Engine                       

  Separate API Gateway microservice   Not currently needed
  for MVP                             

  API Gateway Extension for           Current proposal/direction
  identified Directus gaps            

  Separate Feature Flag Engine        Not needed for MVP

  Use Directus Configuration for      Current decision
  customer/integration settings       

  Connector versioning strategy       Open
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 15. Open decisions and questions

### 15.1. Connector versioning --- the last active topic

The last question raised in the previous chat was:

Suppose Neurofy has a Connector for an ERP today. Six months later, that
ERP changes its API.

Should Neurofy: - replace the old Connector version; - support old and
new versions side by side; - or allow different customers/integrations
to use different Connector versions?

The initial assistant recommendation was to design with versioning in
mind from the beginning, even if only one version is used initially.

**No final decision was made.**

Continue from this question. Do not assume the recommendation was
accepted.

### 15.2. Other open design topics

The PDF and discussion leave further topics to validate. These are not
necessarily all MVP requirements:

-   API versioning and backward compatibility;
-   Webhook payload/schema versioning;
-   Connector versioning;
-   per-connector authentication choices;
-   credential and Secret lifecycle/storage;
-   authorization and tenant/asset scope;
-   idempotency;
-   rate limiting;
-   standardized error contract;
-   retry policy and interaction between Integration Engine and Job
    Engine;
-   dead-letter and replay behavior;
-   Webhook timeout;
-   one or multiple Webhooks per Integration;
-   Event transformation and customer-specific payload mapping;
-   audit record design;
-   health/monitoring definitions;
-   API usage tracking;
-   exact security/front-door requirement behind the API Gateway
    discussion;
-   precise boundaries between Event Engine, Integration Engine, Job
    Engine, and Log Engine;
-   exact implementation of the shared data-ingestion path for external
    data.

Ask about these one at a time, prioritizing architecture-impacting
decisions.

------------------------------------------------------------------------

## 16. Important corrections and guardrails for the next chat

1.  Do not confuse the user's current outbound Integration use case with
    every Push/Pull capability in the PDF.
2.  Do not claim inbound Integration is already required. It is only a
    future possibility unless the user confirms otherwise.
3.  Do not introduce real-time Integration; the user said it is not
    needed currently.
4.  Do not put Retry responsibility in Cron. Job Engine owns Retry.
5.  Do not suggest a separate Feature Flag Engine for MVP. The user
    clarified that per-customer capability settings are Configuration.
6.  Do not assume each logical Engine must be a separately deployed
    microservice.
7.  Do not bypass the standard ingestion route for external data
    updates.
8.  Do not force one generic data model on customers whose systems own
    their data structure.
9.  Do not treat the AI-assisted 21-page PDF as an approved
    architecture.
10. Do not silently add features from general best practices. Clearly
    label recommendations and ask for the user's decision.
11. Do not repeat settled questions.
12. Keep the discussion concise and ask one question at a time.

------------------------------------------------------------------------

## 17. Suggested opening instruction for the Neurofy Project

You can use this as the first instruction when adding this file to the
dedicated ChatGPT Project:

> This file contains the working context and decisions from an earlier
> Neurofy architecture discussion. Read it as project context, not as a
> final architecture specification. Continue from the open questions,
> starting with Connector Versioning. Preserve the distinction between
> confirmed decisions, current directions, proposals, and unresolved
> questions. The 21-page Webhook and Integration API PDF is a
> requirements document, not an architecture document. Do not mix this
> project with unrelated conversations or assume requirements that the
> user has not approved. Ask one question at a time and keep responses
> concise.
