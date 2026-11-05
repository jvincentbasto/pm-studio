# Medium Scale Domains - Features

## E-Commerce

```mermaid
flowchart TD
  Root[Features]

  Root --> Customers
  Root --> Products

  Customers --> Carts
  Customers --> Wishlists
  Customers --> Addresses
  Customers --> Reviews
  Customers --> Orders
  Carts ~~~ Wishlists ~~~ Addresses ~~~ Reviews ~~~ Orders

  Products --> Variants
  Products --> Brands
  Products --> Bundles
  Variants ~~~ Brands ~~~ Bundles

  Variants --> Prices
  Variants --> Stock
  Prices ~~~ Stock

  Orders --> Items
  Orders --> Payments
  Orders --> Refunds
  Orders --> Promotions
  Orders --> Shipments
  Orders --> Returns
  Items ~~~ Payments ~~~ Refunds ~~~ Promotions ~~~ Shipments ~~~ Returns

  Promotions --> Discounts
  Promotions --> Coupons
  Discounts ~~~ Coupons

  Shipments --> Tracking

```

```mermaid
flowchart TD
  Root[Core]

  Root --> Fnd[Core Foundation]
  Root --> Utils[Standard Utilities]
  Root --> Ops[Operational Tracking]
  Root --> Ext[Optional Extensions]

  Fnd --> UserManagement
  Fnd --> Authentication
  Fnd --> Authorization
  Fnd --> Security
  Fnd --> Organizations
  UserManagement ~~~ Authentication ~~~ Authorization ~~~ Security ~~~ Organizations

  Utils --> Configuration
  Utils --> FileManagement
  Utils --> Notifications
  Utils --> Taxonomies
  Utils --> Billing
  Configuration ~~~ FileManagement ~~~ Notifications ~~~ Taxonomies ~~~ Billing

  Ops --> Audit
  Ops --> Logging
  Ops --> Search
  Ops --> Engagement
  Audit ~~~ Logging ~~~ Search ~~~ Engagement

  Ext --> Integrations
  Ext --> Localization
  Ext --> Scheduling
  Ext --> Monitoring
  Integrations ~~~ Localization ~~~ Scheduling ~~~ Monitoring

```

## Booking / Reservation

```mermaid
flowchart TD
  Root[Features]

  Root --> Customers
  Root --> Resources

  Customers --> Bookings
  Customers --> Waitlists
  Customers --> Reviews
  Bookings ~~~ Waitlists ~~~ Reviews

  Resources --> Availability
  Resources --> Capacity
  Resources --> Rates
  Resources --> Blackouts
  Availability ~~~ Capacity ~~~ Rates ~~~ Blackouts

  Bookings --> Slots
  Bookings --> Guests
  Bookings --> Checkins
  Bookings --> Reschedules
  Bookings --> Cancellations
  Bookings --> Payments
  Slots ~~~ Guests ~~~ Checkins ~~~ Reschedules ~~~ Cancellations ~~~ Payments

  Payments --> Deposits
  Payments --> Refunds
  Deposits ~~~ Refunds

```

```mermaid
flowchart TD
  Root[Core]

  Root --> Fnd[Core Foundation]
  Root --> Utils[Standard Utilities]
  Root --> Ops[Operational Tracking]
  Root --> Ext[Optional Extensions]

  Fnd --> UserManagement
  Fnd --> Authentication
  Fnd --> Authorization
  Fnd --> Security
  Fnd --> Organizations
  UserManagement ~~~ Authentication ~~~ Authorization ~~~ Security ~~~ Organizations

  Utils --> Configuration
  Utils --> FileManagement
  Utils --> Notifications
  Utils --> Taxonomies
  Configuration ~~~ FileManagement ~~~ Notifications ~~~ Taxonomies

  Ops --> Audit
  Ops --> Logging
  Ops --> Search
  Ops --> Engagement
  Audit ~~~ Logging ~~~ Search ~~~ Engagement

  Ext --> Scheduling
  Ext --> Integrations
  Ext --> Localization
  Ext --> Monitoring
  Scheduling ~~~ Integrations ~~~ Localization ~~~ Monitoring

  
```

## Project Management

```mermaid
flowchart TD
  Root[Features]

  Root --> Workspaces

  Workspaces --> Portfolios
  Workspaces --> Teams
  Portfolios ~~~ Teams

  Portfolios --> Projects
  Portfolios --> Roadmaps
  Projects ~~~ Roadmaps

  Projects --> Milestones
  Projects --> Sprints
  Projects --> Boards
  Projects --> Backlogs
  Projects --> Risks
  Milestones ~~~ Sprints ~~~ Boards ~~~ Backlogs ~~~ Risks

  Backlogs --> Epics
  
  Epics --> Tasks
  
  Tasks --> Subtasks
  Tasks --> Dependencies
  Tasks --> Checklists
  Tasks --> Comments
  Tasks --> Timesheets
  Subtasks ~~~ Dependencies ~~~ Checklists ~~~ Comments ~~~ Timesheets

  Teams --> Capacity
  Teams --> Allocations
  Capacity ~~~ Allocations

```

```mermaid
flowchart TD
  Root[Core]

  Root --> Fnd[Core Foundation]
  Root --> Utils[Standard Utilities]
  Root --> Ops[Operational Tracking]
  Root --> Ext[Optional Extensions]

  Fnd --> UserManagement
  Fnd --> Authentication
  Fnd --> Authorization
  Fnd --> Security
  Fnd --> Organizations
  UserManagement ~~~ Authentication ~~~ Authorization ~~~ Security ~~~ Organizations

  Utils --> Configuration
  Utils --> FileManagement
  Utils --> Notifications
  Utils --> Taxonomies
  Utils --> Billing
  Configuration ~~~ FileManagement ~~~ Notifications ~~~ Taxonomies ~~~ Billing

  Ops --> Audit
  Ops --> Logging
  Ops --> Search
  Ops --> Engagement
  Audit ~~~ Logging ~~~ Search ~~~ Engagement

  Ext --> Integrations
  Ext --> Scheduling
  Ext --> Monitoring
  Ext --> DataGovernance
  Integrations ~~~ Scheduling ~~~ Monitoring ~~~ DataGovernance
  
```

## Help Desk

```mermaid
flowchart TD
  Root[Features]

  Root --> Customers
  Root --> Queues
  Root --> Teams
  Root --> Base
  
  Customers --> Tickets
  Customers --> Surveys
  Tickets ~~~ Surveys

  Tickets --> Messages
  Tickets --> Notes
  Tickets --> Escalations
  Tickets --> SLAs
  Messages ~~~ Notes ~~~ Escalations ~~~ SLAs

  Queues --> Routing
  Queues --> Tickets
  Routing ~~~ Tickets

  Teams --> Agents
  Agents --> Shifts
  Agents --> Macros
  Agents ~~~ Shifts ~~~ Macros

  Base --> Articles
  Articles --> Feedback

```

```mermaid
flowchart TD
  Root[Core]

  Root --> Fnd[Core Foundation]
  Root --> Utils[Standard Utilities]
  Root --> Ops[Operational Tracking]
  Root --> Ext[Optional Extensions]

  Fnd --> UserManagement
  Fnd --> Authentication
  Fnd --> Authorization
  Fnd --> Security
  Fnd --> Organizations
  UserManagement ~~~ Authentication ~~~ Authorization ~~~ Security ~~~ Organizations

  Utils --> Configuration
  Utils --> FileManagement
  Utils --> Notifications
  Utils --> Taxonomies
  Utils --> Billing
  Configuration ~~~ FileManagement ~~~ Notifications ~~~ Taxonomies ~~~ Billing

  Ops --> Audit
  Ops --> Logging
  Ops --> Search
  Ops --> Engagement
  Audit ~~~ Logging ~~~ Search ~~~ Engagement

  Ext --> Integrations
  Ext --> Scheduling
  Ext --> Monitoring
  Ext --> DataGovernance
  Integrations ~~~ Scheduling ~~~ Monitoring ~~~ DataGovernance

```
