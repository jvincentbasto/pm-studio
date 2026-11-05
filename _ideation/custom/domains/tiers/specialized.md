# Specialized Enterprise Scale Systems - Features

## Logistics

```mermaid
flowchart TD
  Root[Features]

  Root --> Shipments
  Root --> Fleet
  Root --> Dispatch
  Root --> Warehouses
  Root --> Customs

  Shipments --> Orders
  Shipments --> Consignments
  Shipments --> Waybills
  Shipments --> Manifests
  Shipments --> Deliveries
  Shipments --> Returns
  Orders ~~~ Consignments ~~~ Waybills ~~~ Manifests ~~~ Deliveries ~~~ Returns

  Orders --> Items
  Orders --> Quotes
  Items ~~~ Quotes

  Fleet --> Vehicles
  Fleet --> Drivers
  Fleet --> Carriers
  Fleet --> Maintenance
  Vehicles ~~~ Drivers ~~~ Carriers ~~~ Maintenance

  Dispatch --> Routes
  Dispatch --> Hubs
  Dispatch --> Tracking
  Routes ~~~ Hubs ~~~ Tracking

  Warehouses --> Zones
  Warehouses --> Inventory
  Inventory --> Stock
  Inventory --> Batches
  Zones ~~~ Inventory ~~~ Stock ~~~ Batches

  Customs --> Tariffs
  Customs --> Clearances
  Tariffs ~~~ Clearances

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

## Healthcare

```mermaid
flowchart TD
  Root[Features]

  Root --> Patients
  Root --> Facilities
  Root --> Claims

  Patients --> Records
  Patients --> Appointments
  Patients --> Encounters
  Patients --> Consents
  Patients --> Trials
  Records ~~~ Appointments ~~~ Encounters ~~~ Consents ~~~ Trials

  Records --> Vitals
  Records --> Diagnoses
  Records --> Allergies
  Records --> Immunizations
  Vitals ~~~ Diagnoses ~~~ Allergies ~~~ Immunizations

  Encounters --> Procedures
  Encounters --> Referrals
  Encounters --> Labs
  Encounters --> Imaging
  Encounters --> Prescriptions
  Procedures ~~~ Referrals ~~~ Labs ~~~ Imaging ~~~ Prescriptions

  Labs --> Specimens
  Labs --> Results
  Specimens ~~~ Results

  Prescriptions --> Medications
  Prescriptions --> Dosages
  Medications ~~~ Dosages

  Facilities --> Departments
  Facilities --> Wards
  Wards --> Beds
  Facilities --> Providers
  Departments ~~~ Wards ~~~ Beds ~~~ Providers

  Claims --> Adjudications
  Claims --> Remittances
  Adjudications ~~~ Remittances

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

## Banking

```mermaid
flowchart TD
  Root[Features]

  Root --> Customers

  Customers --> Holders
  Customers --> KYC
  Customers --> AML
  Customers --> Fraud
  Holders ~~~ KYC ~~~ AML ~~~ Fraud

  Holders --> Accounts
  
  Accounts --> Balances
  Accounts --> Statements
  Accounts --> Limits
  Accounts --> Fees
  Accounts --> Transactions
  Accounts --> Transfers
  Accounts --> Payments
  Accounts --> Cards
  Accounts --> Loans
  Balances ~~~ Statements ~~~ Limits ~~~ Fees ~~~ Transactions ~~~ Transfers ~~~ Payments ~~~ Cards ~~~ Loans

  Transfers --> Beneficiaries

  Cards --> Authorizations
  Cards --> Disputes
  Authorizations ~~~ Disputes

  Loans --> Collaterals
  Loans --> Schedules
  Loans --> Disbursements
  Collaterals ~~~ Schedules ~~~ Disbursements
  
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

## Insurance

```mermaid
flowchart TD
  Root[Features]

  Root --> Policyholders
  Root --> Brokers

  Policyholders --> Quotes
  Policyholders --> Policies
  Policyholders --> Claims
  Quotes ~~~ Policies ~~~ Claims

  Quotes --> Underwriting
  
  Underwriting --> Risks
  Underwriting --> Ratings
  Risks ~~~ Ratings

  Policies --> Coverages
  Policies --> Endorsements
  Policies --> Assets
  Policies --> Beneficiaries
  Policies --> Renewals
  Policies --> Reinsurance
  Coverages ~~~ Endorsements ~~~ Assets ~~~ Beneficiaries ~~~ Renewals ~~~ Reinsurance

  Policies --> Premiums
  Premiums --> Installments
  Premiums ~~~ Installments

  Claims --> Incidents
  Claims --> Assessments
  Claims --> Reserves
  Claims --> Settlements
  Incidents ~~~ Assessments ~~~ Reserves ~~~ Settlements

  Brokers --> Agents
  Brokers --> Commissions
  Agents ~~~ Commissions

```

```mermaid
flowchart TD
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
