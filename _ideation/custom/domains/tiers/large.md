# Enterprise Scale Systems - Features

## CRM

```mermaid
flowchart TD
  Root[Features]

  Root --> Leads
  Root --> Territories

  Leads --> Scoring
  Leads --> Campaigns
  Scoring ~~~ Campaigns

  Territories --> Quotas
  Territories --> Accounts
  Quotas ~~~ Accounts

  Accounts --> Hierarchies
  Accounts --> Contacts
  Accounts --> Opportunities
  Accounts --> Contracts
  Accounts --> Tickets
  Hierarchies ~~~ Contacts ~~~ Opportunities ~~~ Contracts ~~~ Tickets

  Contacts --> Activities

  Opportunities --> Pipelines
  Opportunities --> Quotes
  Opportunities --> Forecasts
  Pipelines ~~~ Quotes ~~~ Forecasts

  Quotes --> Products
  Products --> Pricebooks
  Products ~~~ Pricebooks

  Tickets --> SLAs
  Tickets --> Articles
  SLAs ~~~ Articles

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
  Fnd --> Organizations
  Fnd --> Authorization
  Fnd --> Security
  UserManagement ~~~ Authentication ~~~ Organizations ~~~ Authorization ~~~ Security

  Utils --> Configuration
  Utils --> FileManagement
  Utils --> Notifications
  Utils --> Taxonomies
  Configuration ~~~ FileManagement ~~~ Notifications ~~~ Taxonomies

  Ops --> Audit
  Ops --> Search
  Ops --> Engagement
  Audit ~~~ Search ~~~ Engagement

  Ext --> Scheduling
  Ext --> Integrations
  Ext --> Localization
  Ext --> DataGovernance
  Scheduling ~~~ Integrations ~~~ Localization ~~~ DataGovernance
  
```

## LMS

```mermaid
flowchart TD
  Root[Features]

  Root --> Learners
  Root --> Catalog

  Learners --> Enrollments
  Learners --> Credentials
  Learners --> Competencies
  Enrollments ~~~ Credentials ~~~ Competencies

  Catalog --> Curricula
  Catalog --> Courses
  Curricula ~~~ Courses

  Courses --> Modules
  Courses --> Versions
  Courses --> Classrooms
  Courses --> Assessments
  Courses --> Assignments
  Modules ~~~ Versions ~~~ Classrooms ~~~ Assessments ~~~ Assignments

  Classrooms --> Sessions
  Classrooms --> Attendance
  Sessions ~~~ Attendance

  Enrollments --> Progress
  Enrollments --> Grades
  Enrollments --> Compliance
  Compliance --> Recertifications
  Progress ~~~ Grades ~~~ Compliance ~~~ Recertifications

  Assessments --> Questions
  Assessments --> Proctoring
  Questions ~~~ Proctoring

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
  Fnd --> Organizations
  Fnd --> Authorization
  Fnd --> Security
  UserManagement ~~~ Authentication ~~~ Organizations ~~~ Authorization ~~~ Security

  Utils --> Configuration
  Utils --> FileManagement
  Utils --> Notifications
  Utils --> Taxonomies
  Utils --> Billing
  Configuration ~~~ FileManagement ~~~ Notifications ~~~ Taxonomies ~~~ Billing

  Ops --> Audit
  Ops --> Search
  Ops --> Engagement
  Audit ~~~ Search ~~~ Engagement

  Ext --> Scheduling
  Ext --> Integrations
  Ext --> Localization
  Ext --> DataGovernance
  Scheduling ~~~ Integrations ~~~ Localization ~~~ DataGovernance
  
```

## HR / Payroll

```mermaid
flowchart TD
  Root[Features]

  Root --> Employees
  Root --> Requisitions

  Employees --> Positions
  Employees --> Attendance
  Employees --> Leaves
  Employees --> Compensation
  Employees --> Benefits
  Employees --> Expenses
  Employees --> Reviews
  Employees --> Offboarding
  Positions ~~~ Attendance ~~~ Leaves ~~~ Compensation ~~~ Benefits ~~~ Expenses ~~~ Reviews ~~~ Offboarding

  Requisitions --> Candidates
  Candidates --> Applications
  Applications --> Offers
  Offers --> Onboarding
  Candidates ~~~ Applications ~~~ Offers ~~~ Onboarding

  Positions --> Departments
  Positions --> Headcount
  Positions --> Succession
  Departments ~~~ Headcount ~~~ Succession

  Attendance --> Timesheets
  Attendance --> Shifts
  Timesheets ~~~ Shifts

  Compensation --> Payrolls
  
  Payrolls --> Earnings
  Payrolls --> Deductions
  Payrolls --> Taxes
  Payrolls --> Disbursements
  Earnings ~~~ Deductions ~~~ Taxes ~~~ Disbursements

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
  Fnd --> Organizations
  Fnd --> Authorization
  Fnd --> Security
  UserManagement ~~~ Authentication ~~~ Organizations ~~~ Authorization ~~~ Security

  Utils --> Configuration
  Utils --> FileManagement
  Utils --> Notifications
  Utils --> Taxonomies
  Configuration ~~~ FileManagement ~~~ Notifications ~~~ Taxonomies

  Ops --> Audit
  Ops --> Search
  Audit ~~~ Search

  Ext --> Scheduling
  Ext --> Integrations
  Ext --> Localization
  Ext --> DataGovernance  
  Scheduling ~~~ Integrations ~~~ Localization ~~~ DataGovernance

```

## Inventory / Warehouse

```mermaid
flowchart TD
  Root[Features]

  Root --> Warehouses
  Root --> Products
  Root --> Stock
  Root --> Receipts
  Root --> Orders
  Root --> Transfers
  Root --> Returns
  Root --> Landings

  Warehouses --> Zones
  Zones --> Bins
  Zones ~~~ Bins

  Products --> Variants
  Products --> Kits
  Products --> Replenishments
  Variants ~~~ Kits ~~~ Replenishments

  Stock --> Lots
  Stock --> Serials
  Stock --> Expirations
  Stock --> Counts
  Lots ~~~ Serials ~~~ Expirations ~~~ Counts

  Receipts --> Putaways
  Receipts --> Crossdocks
  Receipts --> Inspections
  Putaways ~~~ Crossdocks ~~~ Inspections

  Orders --> Allocations
  Allocations --> Picks
  Picks --> Packs
  Packs --> Shipments
  Allocations ~~~ Picks ~~~ Packs ~~~ Shipments

  Transfers --> Manifests
  Returns --> Dispositions
  Manifests ~~~ Dispositions

  Landings --> Costs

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
  Fnd --> Organizations
  Fnd --> Authorization
  Fnd --> Security
  UserManagement ~~~ Authentication ~~~ Organizations ~~~ Authorization ~~~ Security

  Utils --> Configuration
  Utils --> FileManagement
  Utils --> Notifications
  Utils --> Taxonomies
  Configuration ~~~ FileManagement ~~~ Notifications ~~~ Taxonomies

  Ops --> Audit
  Ops --> Search
  Audit ~~~ Search

  Ext --> Scheduling
  Ext --> Integrations
  Ext --> Localization
  Ext --> Monitoring
  Ext --> DataGovernance  
  Scheduling ~~~ Integrations ~~~ Localization ~~~ Monitoring ~~~ DataGovernance
  
```

## Accounting

```mermaid
flowchart TD
  Root[Features]

  Root --> Ledgers
  Root --> Periods
  Root --> Customers
  Root --> Vendors
  Root --> Banks
  Root --> Assets
  Root --> Taxes
  Root --> Consolidations
  Root --> Contracts

  Ledgers --> Accounts
  Ledgers --> Journals
  Accounts ~~~ Journals
  
  Journals --> Entries

  Periods --> Closings
  Periods --> Statements
  Periods --> Budgets
  Closings ~~~ Statements ~~~ Budgets

  Customers --> Invoices
  Invoices --> Receivables
  Receivables --> Credits
  Invoices ~~~ Receivables ~~~ Credits

  Vendors --> Bills
  Bills --> Payables
  Payables --> Remittances

  Banks --> Reconciliations
  
  Assets --> Depreciations
  
  Taxes --> Filings
  
  Consolidations --> Eliminations
  
  Contracts --> Recognitions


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
  Fnd --> Organizations
  Fnd --> Authorization
  Fnd --> Security
  UserManagement ~~~ Authentication ~~~ Organizations ~~~ Authorization ~~~ Security

  Utils --> Configuration
  Utils --> FileManagement
  Utils --> Notifications
  Utils --> Taxonomies
  Configuration ~~~ FileManagement ~~~ Notifications ~~~ Taxonomies

  Ops --> Audit
  Ops --> Search
  Audit ~~~ Search

  Ext --> Scheduling
  Ext --> Integrations
  Ext --> Localization
  Ext --> DataGovernance
  Scheduling ~~~ Integrations ~~~ Localization ~~~ DataGovernance

```

## ERP

```mermaid
flowchart TD
  Root[Features]
  
  Root --> Master
  Root --> Suites
  Root --> Operations

  subgraph Master [Master Data & Governance]
    Entities
    Risks
    Entities ~~~ Risks
  end

  subgraph Suites [Domain Suites]
    CRM
    HRP
    Warehouse
    Accounting
    Projects
    CRM ~~~ HRP ~~~ Warehouse ~~~ Accounting ~~~ Projects
  end

  subgraph Operations [Enterprise Operations]
    Sales
    Procurement
    Planning
    Manufacturing
    Assets
    Treasury
    Dispatch
    Quality
    Sales ~~~ Procurement ~~~ Planning ~~~ Manufacturing ~~~ Assets ~~~ Treasury ~~~ Dispatch ~~~ Quality
  end

```

```mermaid
flowchart TD
  Root[Master Data & Governance]
  
  Root --> Entities
  Root --> Risks

  Entities --> Subsidiaries
  Entities --> Plants
  Entities --> Costcenters
  Subsidiaries ~~~ Plants ~~~ Costcenters
  
  Risks --> Controls
  Risks --> Audits
  Controls ~~~ Audits

```

```mermaid
flowchart TD
  Root[Enterprise Operations]
  
  Root --> Sales
  Root --> Procurement
  Root --> Planning
  Root --> Manufacturing
  Root --> Assets
  Root --> Treasury
  Root --> Dispatch
  Root --> Quality
  Sales ~~~ Procurement ~~~ Planning ~~~ Manufacturing ~~~ Assets ~~~ Treasury ~~~ Dispatch ~~~ Quality

  Sales --> Quotes
  Sales --> Orders
  Sales --> Contracts
  Sales --> Deliveries
  Quotes ~~~ Orders ~~~ Contracts ~~~ Deliveries

  Procurement --> Requisitions
  Procurement --> Solicitations
  Procurement --> Bids
  Procurement --> Purchases
  Procurement --> Vendors
  Requisitions ~~~ Solicitations ~~~ Bids ~~~ Purchases ~~~ Vendors

  Planning --> Forecasts
  Planning --> Demand
  Planning --> Supply
  Forecasts ~~~ Demand ~~~ Supply

  Manufacturing --> BOMs
  Manufacturing --> Routings
  Manufacturing --> Workcenters
  Manufacturing --> Workorders
  BOMs ~~~ Routings ~~~ Workcenters ~~~ Workorders

  Assets --> Equipment
  Assets --> Maintenance
  Assets --> Calibrations
  Equipment ~~~ Maintenance ~~~ Calibrations

  Treasury --> Cashflows
  Treasury --> Investments
  Treasury --> Debt
  Cashflows ~~~ Investments ~~~ Debt

  Dispatch --> Technicians
  Dispatch --> Visits
  Dispatch --> Parts
  Technicians ~~~ Visits ~~~ Parts

  Quality --> Inspections
  Quality --> Nonconformances
  Quality --> Capas
  Inspections ~~~ Nonconformances ~~~ Capas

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
  Fnd --> Organizations
  Fnd --> Authorization
  Fnd --> Security
  UserManagement ~~~ Authentication ~~~ Organizations ~~~ Authorization ~~~ Security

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

  Ext --> Scheduling
  Ext --> Integrations
  Ext --> Localization
  Ext --> Monitoring
  Ext --> DataGovernance
  Scheduling ~~~ Integrations ~~~ Localization ~~~ Monitoring ~~~ DataGovernance

```
