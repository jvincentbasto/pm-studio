# GovTech

## Section: Citizen Identity, Civil Registry & Household Profiling

### `Citizen Registry, National IDs & Vital Records V1`

```mermaid
erDiagram
  CITIZEN_PROFILE {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER"
    varchar national_id_hash UK "PhilSys PSN / SSN / National ID"
    varchar first_name
    varchar middle_name
    varchar last_name
    date date_of_birth
    varchar sex_at_birth "MALE, FEMALE"
    varchar civil_status "SINGLE, MARRIED, WIDOWED, ANNULLED"
    varchar barangay_or_district_code
    varchar voter_registration_status "REGISTERED, UNREGISTERED, DEACTIVATED"
    varchar verification_level "UNVERIFIED, L1_BASIC, L2_BIOMETRIC_VERIFIED"
    timestamptz registered_at
  }

  HOUSEHOLD_UNIT {
    uuid id PK
    varchar household_number UK
    varchar street_address
    varchar barangay_or_district_code
    varchar municipality_city
    varchar socioeconomic_classification "INDIGENT_4PS, LOW_INCOME, MIDDLE_INCOME"
    decimal monthly_household_income
  }

  HOUSEHOLD_MEMBER {
    uuid id PK
    uuid household_id FK
    uuid citizen_id FK
    varchar relationship_to_head "HEAD, SPOUSE, CHILD, DEPENDENT_PARENT"
    boolean is_active_member
  }

  CIVIL_VITAL_RECORD {
    uuid id PK
    uuid primary_citizen_id FK "Ref: CITIZEN_PROFILE"
    uuid secondary_citizen_id FK "Ref: CITIZEN_PROFILE (Nullable, e.g. Spouse)"
    varchar registry_number UK
    varchar record_type "BIRTH_CERTIFICATE, MARRIAGE_CERTIFICATE, DEATH_CERTIFICATE"
    date event_date
    varchar place_of_event
    varchar digital_seal_hash
    timestamptz issued_at
  }

  HOUSEHOLD_UNIT ||--|{ HOUSEHOLD_MEMBER : "comprises"
  CITIZEN_PROFILE ||--o{ HOUSEHOLD_MEMBER : "belongs_to"
  CITIZEN_PROFILE ||--o{ CIVIL_VITAL_RECORD : "documented_in"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_SEC["BIOMETRIC_KYC_VAULT (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["SIGNED_PSA_CIVIL_DOC_PDF (id)"]
    Utils_TAX["PSGC_REGION_BARANGAY_TAG (id)"]
  end

  subgraph Citizen_V1 ["Citizen Identity & Civil Registry V1"]
    CITIZEN_PROFILE["CITIZEN_PROFILE (user_id)"]
    HOUSEHOLD_UNIT["HOUSEHOLD_UNIT (id)"]
    CIVIL_VITAL_RECORD["CIVIL_VITAL_RECORD (id)"]
  end

  CITIZEN_PROFILE -->|user_id -> id| Fnd_USER
  CITIZEN_PROFILE -.->|verifies national ID & biometrics| Fnd_SEC
  HOUSEHOLD_UNIT -.->|maps to PSGC barangay/municipality code| Utils_TAX
  CIVIL_VITAL_RECORD -.->|generates QR-verifiable e-certificate| Utils_FILE

```

## Section: Permits, Licensing & Regulatory Clearances

### `Business Permits, Building Clearances & Digital Licenses V1`

```mermaid
erDiagram
  PERMIT_TYPE_CATALOG {
    uuid id PK
    uuid issuing_agency_org_id FK "Ref: Fnd.ORGANIZATION (BPLO, OBO, BFP, DENR)"
    varchar permit_code UK "MAYORS_BUSINESS_PERMIT, BUILDING_PERMIT, SANITARY_PERMIT, FSIC_FIRE"
    varchar permit_name
    varchar applicant_category "INDIVIDUAL_CITIZEN, SOLE_PROP, CORPORATION_NGO"
    int validity_months
    decimal base_filing_fee
    boolean requires_site_inspection
  }

  PERMIT_APPLICATION {
    uuid id PK
    uuid permit_type_id FK
    uuid applicant_user_id FK "Ref: Fnd.USER"
    uuid business_org_id FK "Ref: Fnd.ORGANIZATION (Nullable)"
    uuid assigned_evaluator_id FK "Ref: Fnd.USER"
    varchar application_number UK
    varchar application_mode "NEW_APPLICATION, ANNUAL_RENEWAL, AMENDMENT"
    jsonb submitted_form_data
    varchar workflow_status "DRAFT, SUBMITTED, DOCUMENT_REVIEW, FOR_INSPECTION, FOR_PAYMENT, APPROVED, REJECTED"
    timestamptz submitted_at
  }

  ISSUED_PERMIT_LICENSE {
    uuid id PK
    uuid application_id FK
    varchar permit_license_number UK
    varchar qr_verification_token UK
    date issue_date
    date expiry_date
    varchar status "ACTIVE, EXPIRED, SUSPENDED, REVOKED"
  }

  PERMIT_TYPE_CATALOG ||--o{ PERMIT_APPLICATION : "governs"
  PERMIT_APPLICATION ||--o| ISSUED_PERMIT_LICENSE : "grants"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["DTI_SEC_BARANGAY_CLEARANCE_FILES (id)"]
    Utils_NOTIF["PERMIT_RENEWAL_NOTICE (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["SIGNATORY_APPROVAL_AUDIT (id)"]
  end

  subgraph Permits_V1 ["Permits & Licensing V1"]
    PERMIT_TYPE_CATALOG["PERMIT_TYPE_CATALOG (issuing_agency_org_id)"]
    PERMIT_APPLICATION["PERMIT_APPLICATION (applicant_user_id, business_org_id, assigned_evaluator_id)"]
    ISSUED_PERMIT_LICENSE["ISSUED_PERMIT_LICENSE (id)"]
  end

  PERMIT_TYPE_CATALOG -->|issuing_agency_org_id -> id| Fnd_ORG
  PERMIT_APPLICATION -->|applicant_user_id, assigned_evaluator_id -> id| Fnd_USER
  PERMIT_APPLICATION -->|business_org_id -> id| Fnd_ORG
  PERMIT_APPLICATION -.->|attaches zoning, fire, & SEC attachments| Utils_FILE
  PERMIT_APPLICATION -.->|logs every evaluator & department sign-off| Ops_AUDIT
  ISSUED_PERMIT_LICENSE -.->|alerts business before Jan 20 renewal deadline| Utils_NOTIF

```

## Section: Municipal Treasury, Tax Assessments & Official Receipts

### `Real Property Tax (RPT), Business Tax & e-OR Collections V1`

```mermaid
erDiagram
  TAX_ASSESSMENT_BILL {
    uuid id PK
    uuid taxpayer_user_id FK "Ref: Fnd.USER (Nullable)"
    uuid taxpayer_org_id FK "Ref: Fnd.ORGANIZATION (Nullable)"
    uuid permit_application_id FK "Ref: PERMIT_APPLICATION (Nullable)"
    varchar tax_declaration_or_bill_no UK
    varchar revenue_type "REAL_PROPERTY_TAX_RPT, LOCAL_BUSINESS_TAX, REGULATORY_FEE, TRAFFIC_FINE"
    int tax_year
    varchar quarter_or_period "ANNUAL, Q1, Q2, Q3, Q4"
    decimal assessed_base_value
    decimal basic_tax_amount
    decimal sef_special_fund_amount "Special Education Fund"
    decimal discount_amount "Early payment discount"
    decimal penalty_interest_amount
    decimal total_amount_due
    date due_date
    varchar status "ASSESSED, PARTIALLY_PAID, PAID, DELINQUENT"
  }

  OFFICIAL_RECEIPT_PAYMENT {
    uuid id PK
    uuid tax_bill_id FK
    varchar official_receipt_number UK "Digital e-OR series"
    decimal amount_paid
    varchar payment_channel "LANDBANK_LINKBIZ, GCASH_MAYA, OVER_THE_COUNTER_TREASURY"
    varchar gateway_reference_id
    timestamptz paid_at
  }

  TAX_ASSESSMENT_BILL ||--o{ OFFICIAL_RECEIPT_PAYMENT : "settled_by"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["EGOV_PAYMENT_GATEWAY (id)"]
    Utils_FILE["OFFICIAL_RECEIPT_EOR_PDF (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["COA_TREASURY_LEDGER_AUDIT (id)"]
  end

  subgraph Treasury_V1 ["Treasury & Taxation V1"]
    TAX_ASSESSMENT_BILL["TAX_ASSESSMENT_BILL (taxpayer_user_id, taxpayer_org_id)"]
    OFFICIAL_RECEIPT_PAYMENT["OFFICIAL_RECEIPT_PAYMENT (id)"]
  end

  TAX_ASSESSMENT_BILL -->|taxpayer_user_id -> id| Fnd_USER
  TAX_ASSESSMENT_BILL -->|taxpayer_org_id -> id| Fnd_ORG
  OFFICIAL_RECEIPT_PAYMENT -.->|processes online/OTC collection| Utils_BILLING
  OFFICIAL_RECEIPT_PAYMENT -.->|generates tamper-proof e-OR PDF| Utils_FILE
  OFFICIAL_RECEIPT_PAYMENT -.->|immutable audit trail for state auditors| Ops_AUDIT

```

## Section: Public Procurement & E-Bidding Transparency

### `Purchase Requests, Bid Opportunities & Contract Awards V1`

```mermaid
erDiagram
  PROCUREMENT_PROJECT {
    uuid id PK
    uuid procuring_agency_org_id FK "Ref: Fnd.ORGANIZATION"
    varchar philgeps_or_bid_ref UK
    varchar project_title
    varchar procurement_mode "PUBLIC_BIDDING, SMALL_VALUE_PROCUREMENT, DIRECT_CONTRACTING"
    decimal approved_budget_abc "Approved Budget for the Contract"
    char currency_code
    timestamptz bid_submission_deadline
    varchar status "DRAFT, PUBLISHED, BID_OPENING, POST_QUALIFICATION, AWARDED, FAILED_BIDDING"
  }

  SUPPLIER_BID_SUBMISSION {
    uuid id PK
    uuid project_id FK
    uuid bidder_org_id FK "Ref: Fnd.ORGANIZATION"
    decimal financial_bid_amount
    boolean passed_technical_eligibility
    int evaluation_rank
    varchar bid_status "SUBMITTED, DISQUALIFIED, SHORTLISTED, WINNING_BIDDER"
    timestamptz submitted_at
  }

  AWARDED_PUBLIC_CONTRACT {
    uuid id PK
    uuid project_id FK
    uuid winning_bid_id FK
    varchar notice_of_award_no UK
    decimal final_contract_amount
    date contract_start_date
    date contract_end_date
    varchar implementation_status "NOTICE_TO_PROCEED, ONGOING, COMPLETED, TERMINATED"
  }

  PROCUREMENT_PROJECT ||--o{ SUPPLIER_BID_SUBMISSION : "receives"
  PROCUREMENT_PROJECT ||--o| AWARDED_PUBLIC_CONTRACT : "awards"
  SUPPLIER_BID_SUBMISSION ||--o| AWARDED_PUBLIC_CONTRACT : "wins"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_ORG["ORGANIZATION (id)"]
    Fnd_SEC["SEALED_BID_ENCRYPTION_VAULT (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["TOR_AND_NOA_DOCUMENTS (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["BAC_PROCUREMENT_TRANSPARENCY_LOG (id)"]
  end

  subgraph Procurement_V1 ["Public Procurement V1"]
    PROCUREMENT_PROJECT["PROCUREMENT_PROJECT (procuring_agency_org_id)"]
    SUPPLIER_BID_SUBMISSION["SUPPLIER_BID_SUBMISSION (bidder_org_id)"]
  end

  PROCUREMENT_PROJECT -->|procuring_agency_org_id -> id| Fnd_ORG
  PROCUREMENT_PROJECT -.->|publishes Terms of Reference & Notice of Award| Utils_FILE
  SUPPLIER_BID_SUBMISSION -->|bidder_org_id -> id| Fnd_ORG
  SUPPLIER_BID_SUBMISSION -.->|keeps financial bids sealed until opening timestamp| Fnd_SEC
  SUPPLIER_BID_SUBMISSION -.->|logs Bids & Awards Committee actions| Ops_AUDIT

```

## Section: Citizen 311 Service Requests & Social Assistance

### `Grievance Ticketing & Welfare Subsidy Disbursements V1`

```mermaid
erDiagram
  CITIZEN_SERVICE_TICKET {
    uuid id PK
    uuid citizen_user_id FK "Ref: Fnd.USER"
    uuid routed_department_org_id FK "Ref: Fnd.ORGANIZATION"
    uuid assigned_officer_id FK "Ref: Fnd.USER"
    varchar ticket_number UK
    varchar category "INFRASTRUCTURE_POTHOLE, GARBAGE_COLLECTION, STREETLIGHT, NOISE_COMPLAINT, EMERGENCY_ASSIST"
    varchar barangay_or_location
    decimal latitude
    decimal longitude
    text description
    varchar status "OPEN, ACKNOWLEDGED, DISPATCHED, RESOLVED, CLOSED"
    timestamptz created_at
    timestamptz resolved_at
  }

  SOCIAL_WELFARE_DISBURSEMENT {
    uuid id PK
    uuid citizen_id FK "Ref: CITIZEN_PROFILE"
    uuid household_id FK "Ref: HOUSEHOLD_UNIT (Nullable)"
    varchar program_code "4PS_CONDITIONAL_CASH, SENIOR_PENSION, EDUCATIONAL_SCHOLARSHIP, CALAMITY_AYUDA"
    decimal grant_amount
    varchar payout_method "DIGITAL_WALLET, LANDBANK_CASH_CARD, BARANGAY_PAYOUT_SITE"
    varchar disbursement_status "ELIGIBLE, APPROVED, RELEASED, CLAIMED"
    timestamptz released_at
  }

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["GEOTAGGED_INCIDENT_PHOTO (id)"]
    Utils_NOTIF["TICKET_AND_AYUDA_SMS_ALERT (id)"]
  end

  subgraph CitizenServices_V1 ["311 & Social Welfare V1"]
    CITIZEN_SERVICE_TICKET["CITIZEN_SERVICE_TICKET (citizen_user_id, routed_department_org_id, assigned_officer_id)"]
    SOCIAL_WELFARE_DISBURSEMENT["SOCIAL_WELFARE_DISBURSEMENT (id)"]
  end

  CITIZEN_SERVICE_TICKET -->|citizen_user_id, assigned_officer_id -> id| Fnd_USER
  CITIZEN_SERVICE_TICKET -->|routed_department_org_id -> id| Fnd_ORG
  CITIZEN_SERVICE_TICKET -.->|attaches citizen photo evidence| Utils_FILE
  SOCIAL_WELFARE_DISBURSEMENT -.->|notifies beneficiary of payout schedule| Utils_NOTIF

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    CITIZEN_PROFILE["CITIZEN_PROFILE"]
    HOUSEHOLD_UNIT["HOUSEHOLD_UNIT"]
    HOUSEHOLD_MEMBER["HOUSEHOLD_MEMBER"]
    CIVIL_VITAL_RECORD["CIVIL_VITAL_RECORD"]
    PERMIT_APPLICATION["PERMIT_APPLICATION"]
    ISSUED_PERMIT_LICENSE["ISSUED_PERMIT_LICENSE"]
    TAX_ASSESSMENT_BILL["TAX_ASSESSMENT_BILL"]
    OFFICIAL_RECEIPT_PAYMENT["OFFICIAL_RECEIPT_PAYMENT"]
    PROCUREMENT_PROJECT["PROCUREMENT_PROJECT"]
    SUPPLIER_BID_SUBMISSION["SUPPLIER_BID_SUBMISSION"]
    AWARDED_PUBLIC_CONTRACT["AWARDED_PUBLIC_CONTRACT"]
    CITIZEN_SERVICE_TICKET["CITIZEN_SERVICE_TICKET"]
    SOCIAL_WELFARE_DISBURSEMENT["SOCIAL_WELFARE_DISBURSEMENT"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    PERMIT_TYPE_CATALOG["PERMIT_TYPE_CATALOG"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    HOUSEHOLD_MEMBER_JUNC["HOUSEHOLD_MEMBER (HOUSEHOLD_UNIT <-> CITIZEN_PROFILE)"]
    SUPPLIER_BID_JUNC["SUPPLIER_BID_SUBMISSION (PROCUREMENT_PROJECT <-> Fnd.ORGANIZATION)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  HOUSEHOLD_UNIT ||--|{ HOUSEHOLD_MEMBER : "comprises"
  CITIZEN_PROFILE ||--o{ HOUSEHOLD_MEMBER : "belongs_to"
  CITIZEN_PROFILE ||--o{ CIVIL_VITAL_RECORD : "documented_in"
  CITIZEN_PROFILE ||--o{ SOCIAL_WELFARE_DISBURSEMENT : "receives_aid"
  HOUSEHOLD_UNIT ||--o{ SOCIAL_WELFARE_DISBURSEMENT : "qualified_for"
  PERMIT_TYPE_CATALOG ||--o{ PERMIT_APPLICATION : "governs"
  PERMIT_APPLICATION ||--o| ISSUED_PERMIT_LICENSE : "grants"
  PERMIT_APPLICATION ||--o{ TAX_ASSESSMENT_BILL : "generates_fee"
  TAX_ASSESSMENT_BILL ||--o{ OFFICIAL_RECEIPT_PAYMENT : "settled_by"
  PROCUREMENT_PROJECT ||--o{ SUPPLIER_BID_SUBMISSION : "receives"
  PROCUREMENT_PROJECT ||--o| AWARDED_PUBLIC_CONTRACT : "awards"
  SUPPLIER_BID_SUBMISSION ||--o| AWARDED_PUBLIC_CONTRACT : "wins"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER"]
    Fnd_ORG["ORGANIZATION"]
    Fnd_SEC["KYC_AND_SEALED_BID_VAULT"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["OFFICIAL_DOCUMENT_PDF"]
    Utils_NOTIF["CITIZEN_SMS_EMAIL_ALERT"]
    Utils_TAX["PSGC_LOCATION_TAG"]
    Utils_BILLING["EGOV_PAYMENT_GATEWAY"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["COA_AND_BAC_AUDIT_LOG"]
  end

  subgraph GovTech_Core ["Government & GovTech Domain Core"]
    CITIZEN_PROFILE["CITIZEN_PROFILE"]
    HOUSEHOLD_UNIT["HOUSEHOLD_UNIT"]
    CIVIL_VITAL_RECORD["CIVIL_VITAL_RECORD"]
    PERMIT_TYPE_CATALOG["PERMIT_TYPE_CATALOG"]
    PERMIT_APPLICATION["PERMIT_APPLICATION"]
    ISSUED_PERMIT_LICENSE["ISSUED_PERMIT_LICENSE"]
    TAX_ASSESSMENT_BILL["TAX_ASSESSMENT_BILL"]
    OFFICIAL_RECEIPT_PAYMENT["OFFICIAL_RECEIPT_PAYMENT"]
    PROCUREMENT_PROJECT["PROCUREMENT_PROJECT"]
    SUPPLIER_BID_SUBMISSION["SUPPLIER_BID_SUBMISSION"]
    CITIZEN_SERVICE_TICKET["CITIZEN_SERVICE_TICKET"]
    SOCIAL_WELFARE_DISBURSEMENT["SOCIAL_WELFARE_DISBURSEMENT"]
  end

  CITIZEN_PROFILE -->|user_id| Fnd_USER
  CITIZEN_PROFILE -.-> Fnd_SEC
  HOUSEHOLD_UNIT -.-> Utils_TAX
  CIVIL_VITAL_RECORD -.-> Utils_FILE
  PERMIT_TYPE_CATALOG -->|issuing_agency_org_id| Fnd_ORG
  PERMIT_APPLICATION -->|applicant_id, evaluator_id| Fnd_USER
  PERMIT_APPLICATION -->|business_org_id| Fnd_ORG
  PERMIT_APPLICATION -.-> Utils_FILE
  PERMIT_APPLICATION -.-> Ops_AUDIT
  ISSUED_PERMIT_LICENSE -.-> Utils_NOTIF
  TAX_ASSESSMENT_BILL -->|taxpayer_user_id, taxpayer_org_id| Fnd_USER
  TAX_ASSESSMENT_BILL -->|taxpayer_org_id| Fnd_ORG
  OFFICIAL_RECEIPT_PAYMENT -.-> Utils_BILLING
  OFFICIAL_RECEIPT_PAYMENT -.-> Utils_FILE
  OFFICIAL_RECEIPT_PAYMENT -.-> Ops_AUDIT
  PROCUREMENT_PROJECT -->|procuring_agency_org_id| Fnd_ORG
  PROCUREMENT_PROJECT -.-> Utils_FILE
  SUPPLIER_BID_SUBMISSION -->|bidder_org_id| Fnd_ORG
  SUPPLIER_BID_SUBMISSION -.-> Fnd_SEC
  SUPPLIER_BID_SUBMISSION -.-> Ops_AUDIT
  CITIZEN_SERVICE_TICKET -->|citizen_id, officer_id| Fnd_USER
  CITIZEN_SERVICE_TICKET -->|routed_department_org_id| Fnd_ORG
  CITIZEN_SERVICE_TICKET -.-> Utils_FILE
  SOCIAL_WELFARE_DISBURSEMENT -.-> Utils_NOTIF

```
