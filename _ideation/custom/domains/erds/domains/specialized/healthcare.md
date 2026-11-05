# Healthcare

## Section: Patient Registry & Care Team

### `Patient Demographics & Consent V1`

```mermaid
erDiagram
  PATIENT {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER"
    varchar mrn UK "Medical Record Number"
    date date_of_birth
    varchar biological_sex "MALE, FEMALE, INTERSEX, UNKNOWN"
    varchar blood_type "A+, O-, etc."
    varchar emergency_contact_name
    varchar emergency_contact_phone
    varchar status "ACTIVE, DECEASED, INACTIVE"
    timestamptz registered_at
  }

  PRACTITIONER {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER"
    uuid organization_id FK "Ref: Fnd.ORGANIZATION"
    varchar npi_number UK "National Provider Identifier"
    varchar license_number UK
    varchar specialty "CARDIOLOGY, PEDIATRICS, GENERAL"
    varchar credentials "MD, DO, RN, NP"
    boolean is_accepting_patients
  }

  PATIENT_CONSENT {
    uuid id PK
    uuid patient_id FK
    varchar consent_type "HIPAA_PRIVACY, TELEHEALTH, DATA_SHARING"
    varchar status "GRANTED, REVOKED, EXPIRED"
    timestamptz signed_at
    timestamptz expires_at
  }

  PATIENT ||--o{ PATIENT_CONSENT : "authorizes"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
    Fnd_SEC["SECURITY_POLICY (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["DOCUMENT_FILE (id)"]
  end

  subgraph Healthcare_V1 ["Patient Registry V1"]
    PATIENT["PATIENT (user_id)"]
    PRACTITIONER["PRACTITIONER (user_id, organization_id)"]
    PATIENT_CONSENT["PATIENT_CONSENT (id)"]
  end

  PATIENT -->|user_id -> id| Fnd_USER
  PRACTITIONER -->|user_id -> id| Fnd_USER
  PRACTITIONER -->|organization_id -> id| Fnd_ORG
  PATIENT -.->|PHI access control| Fnd_SEC
  PATIENT_CONSENT -.->|stores signed PDF| Utils_FILE

```

### `Allergies, Immunizations & Care Plans V2`

```mermaid
erDiagram
  PATIENT {
    uuid id PK
    varchar mrn UK
  }

  PATIENT_ALLERGY {
    uuid id PK
    uuid patient_id FK
    varchar allergen_code "RxNorm / SNOMED"
    varchar allergen_name
    varchar reaction_type "ANAPHYLAXIS, RASH, NAUSEA"
    varchar severity "MILD, MODERATE, SEVERE"
    boolean is_active
  }

  IMMUNIZATION_RECORD {
    uuid id PK
    uuid patient_id FK
    uuid administered_by_id FK "Ref: PRACTITIONER"
    varchar cvx_vaccine_code
    varchar vaccine_name
    varchar lot_number
    date administered_date
    date next_dose_due_date
  }

  PATIENT ||--o{ PATIENT_ALLERGY : "reports"
  PATIENT ||--o{ IMMUNIZATION_RECORD : "receives"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_TAX["TAXONOMY_TAG (id)"]
    Utils_NOTIF["NOTIFICATION_TEMPLATE (id)"]
  end

  subgraph Healthcare_V2 ["Patient Registry V2"]
    PATIENT_ALLERGY["PATIENT_ALLERGY (id)"]
    IMMUNIZATION_RECORD["IMMUNIZATION_RECORD (id)"]
  end

  PATIENT_ALLERGY -.->|SNOMED taxonomy| Utils_TAX
  IMMUNIZATION_RECORD -.->|booster reminders| Utils_NOTIF

```

## Section: Appointments & Clinical Encounters (EHR)

### `Outpatient Scheduling & Visits V1`

```mermaid
erDiagram
  CLINICAL_FACILITY {
    uuid id PK
    uuid organization_id FK "Ref: Fnd.ORGANIZATION"
    varchar facility_name
    varchar facility_type "HOSPITAL, CLINIC, TELEHEALTH_VIRTUAL"
    varchar address_line
    varchar timezone
  }

  APPOINTMENT {
    uuid id PK
    uuid patient_id FK "Ref: PATIENT"
    uuid practitioner_id FK "Ref: PRACTITIONER"
    uuid facility_id FK
    timestamptz scheduled_start
    timestamptz scheduled_end
    varchar visit_type "IN_PERSON, TELEHEALTH, FOLLOW_UP"
    varchar status "BOOKED, CHECKED_IN, COMPLETED, CANCELLED, NO_SHOW"
    text reason_for_visit
  }

  CLINICAL_ENCOUNTER {
    uuid id PK
    uuid appointment_id FK "Nullable for walk-in/ER"
    uuid patient_id FK "Ref: PATIENT"
    uuid practitioner_id FK "Ref: PRACTITIONER"
    varchar encounter_class "AMBULATORY, EMERGENCY, INPATIENT"
    text subjective_notes "SOAP: S"
    text objective_notes "SOAP: O"
    text assessment_notes "SOAP: A"
    text plan_notes "SOAP: P"
    timestamptz started_at
    timestamptz signed_off_at
  }

  CLINICAL_FACILITY ||--o{ APPOINTMENT : "hosts"
  APPOINTMENT ||--o| CLINICAL_ENCOUNTER : "results_in"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["AUDIT_LOG (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["CALENDAR_SLOT (id)"]
  end

  subgraph EHR_V1 ["Clinical Encounters V1"]
    CLINICAL_FACILITY["CLINICAL_FACILITY (organization_id)"]
    APPOINTMENT["APPOINTMENT (id)"]
    CLINICAL_ENCOUNTER["CLINICAL_ENCOUNTER (id)"]
  end

  CLINICAL_FACILITY -->|organization_id -> id| Fnd_ORG
  APPOINTMENT -.->|blocks provider slot| Ext_SCHED
  CLINICAL_ENCOUNTER -.->|HIPAA chart access log| Ops_AUDIT

```

### `Vitals & ICD-10 Diagnoses V2`

```mermaid
erDiagram
  CLINICAL_ENCOUNTER {
    uuid id PK
    timestamptz started_at
  }

  VITAL_SIGN_OBSERVATION {
    uuid id PK
    uuid encounter_id FK
    int systolic_bp_mmhg
    int diastolic_bp_mmhg
    int heart_rate_bpm
    decimal temperature_celsius
    decimal spo2_percentage
    decimal weight_kg
    decimal height_cm
    timestamptz recorded_at
  }

  ENCOUNTER_DIAGNOSIS {
    uuid id PK
    uuid encounter_id FK
    varchar icd10_code "e.g., E11.9, I10"
    varchar diagnosis_description
    varchar diagnosis_rank "PRIMARY, SECONDARY, ADMITTING"
    varchar clinical_status "ACTIVE, RESOLVED, RULE_OUT"
  }

  CLINICAL_ENCOUNTER ||--o{ VITAL_SIGN_OBSERVATION : "measures"
  CLINICAL_ENCOUNTER ||--o{ ENCOUNTER_DIAGNOSIS : "concludes"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_TAX["ICD10_TAXONOMY (id)"]
  end

  subgraph EHR_V2 ["Clinical Encounters V2"]
    ENCOUNTER_DIAGNOSIS["ENCOUNTER_DIAGNOSIS (icd10_code)"]
  end

  ENCOUNTER_DIAGNOSIS -.->|validates ICD-10| Utils_TAX

```

## Section: E-Prescribing & Diagnostics Orders

### `Medication Prescriptions & Lab Orders V1`

```mermaid
erDiagram
  MEDICATION_CATALOG {
    uuid id PK
    varchar rxnorm_code UK
    varchar generic_name
    varchar brand_name
    varchar dosage_form "TABLET, CAPSULE, INJECTION"
    varchar strength "500mg, 10mg/mL"
    boolean is_controlled_substance
  }

  PRESCRIPTION_ORDER {
    uuid id PK
    uuid encounter_id FK "Ref: CLINICAL_ENCOUNTER"
    uuid patient_id FK "Ref: PATIENT"
    uuid prescriber_id FK "Ref: PRACTITIONER"
    uuid medication_id FK
    varchar dosage_instructions "Sig: 1 tab PO BID"
    int quantity_dispensed
    int refills_authorized
    varchar status "DRAFT, SENT_TO_PHARMACY, DISPENSED, CANCELLED"
    timestamptz prescribed_at
  }

  DIAGNOSTIC_LAB_ORDER {
    uuid id PK
    uuid encounter_id FK "Ref: CLINICAL_ENCOUNTER"
    uuid patient_id FK "Ref: PATIENT"
    varchar loinc_code "e.g., 2345-7 Glucose"
    varchar test_name
    varchar priority "ROUTINE, STAT, URGENT"
    varchar order_status "ORDERED, SPECIMEN_COLLECTED, RESULTED"
  }

  DIAGNOSTIC_LAB_RESULT {
    uuid id PK
    uuid lab_order_id FK
    varchar result_value
    varchar unit_of_measure
    varchar reference_range
    varchar abnormal_flag "NORMAL, HIGH, LOW, CRITICAL"
    timestamptz verified_at
  }

  MEDICATION_CATALOG ||--o{ PRESCRIPTION_ORDER : "prescribed_as"
  DIAGNOSTIC_LAB_ORDER ||--o{ DIAGNOSTIC_LAB_RESULT : "produces"

```

```mermaid
flowchart TD
  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["E_PRESCRIBE_HL7_GATEWAY (id)"]
    Ext_MON["CRITICAL_LAB_ALERT (id)"]
  end

  subgraph Orders_V1 ["Orders & Diagnostics V1"]
    PRESCRIPTION_ORDER["PRESCRIPTION_ORDER (id)"]
    DIAGNOSTIC_LAB_RESULT["DIAGNOSTIC_LAB_RESULT (abnormal_flag)"]
  end

  PRESCRIPTION_ORDER -.->|transmits via NCPDP| Ext_INTG
  DIAGNOSTIC_LAB_RESULT -.->|pages physician on CRITICAL| Ext_MON

```

## Section: Revenue Cycle Management (RCM) & Insurance

### `Payer Coverage & Claims Adjudication V1`

```mermaid
erDiagram
  INSURANCE_PAYER {
    uuid id PK
    varchar payer_code UK
    varchar payer_name "PhilHealth, BlueCross, Aetna"
    varchar payer_type "GOVERNMENT, COMMERCIAL, HMO"
    boolean is_active
  }

  PATIENT_COVERAGE {
    uuid id PK
    uuid patient_id FK "Ref: PATIENT"
    uuid payer_id FK
    varchar member_policy_number
    varchar group_number
    varchar coverage_priority "PRIMARY, SECONDARY"
    date effective_start
    date effective_end
    varchar verification_status "VERIFIED, UNVERIFIED, TERMINATED"
  }

  INSURANCE_CLAIM {
    uuid id PK
    uuid encounter_id FK "Ref: CLINICAL_ENCOUNTER"
    uuid coverage_id FK
    varchar claim_number UK
    decimal total_billed_amount
    decimal insurance_approved_amount
    decimal patient_responsibility_amount
    varchar claim_status "DRAFT, SUBMITTED, ADJUDICATED, PAID, DENIED"
    timestamptz submitted_at
  }

  CLAIM_LINE_ITEM {
    uuid id PK
    uuid claim_id FK
    varchar cpt_hcpcs_code "Procedure code"
    varchar linked_icd10_code
    int units
    decimal charge_amount
    varchar denial_reason_code "Nullable"
  }

  INSURANCE_PAYER ||--o{ PATIENT_COVERAGE : "underwrites"
  PATIENT_COVERAGE ||--o{ INSURANCE_CLAIM : "billed_under"
  INSURANCE_CLAIM ||--|{ CLAIM_LINE_ITEM : "itemizes"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["PATIENT_INVOICE (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["EDI_837_835_CLEARINGHOUSE (id)"]
  end

  subgraph RCM_V1 ["Revenue Cycle V1"]
    INSURANCE_CLAIM["INSURANCE_CLAIM (id)"]
  end

  INSURANCE_CLAIM -.->|submits EDI 837| Ext_INTG
  INSURANCE_CLAIM -.->|generates patient copay bill| Utils_BILLING

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    PATIENT["PATIENT"]
    PRACTITIONER["PRACTITIONER"]
    PATIENT_CONSENT["PATIENT_CONSENT"]
    PATIENT_ALLERGY["PATIENT_ALLERGY"]
    IMMUNIZATION_RECORD["IMMUNIZATION_RECORD"]
    CLINICAL_FACILITY["CLINICAL_FACILITY"]
    APPOINTMENT["APPOINTMENT"]
    CLINICAL_ENCOUNTER["CLINICAL_ENCOUNTER"]
    VITAL_SIGN_OBSERVATION["VITAL_SIGN_OBSERVATION"]
    ENCOUNTER_DIAGNOSIS["ENCOUNTER_DIAGNOSIS"]
    PRESCRIPTION_ORDER["PRESCRIPTION_ORDER"]
    DIAGNOSTIC_LAB_ORDER["DIAGNOSTIC_LAB_ORDER"]
    DIAGNOSTIC_LAB_RESULT["DIAGNOSTIC_LAB_RESULT"]
    PATIENT_COVERAGE["PATIENT_COVERAGE"]
    INSURANCE_CLAIM["INSURANCE_CLAIM"]
    CLAIM_LINE_ITEM["CLAIM_LINE_ITEM"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    MEDICATION_CATALOG["MEDICATION_CATALOG"]
    INSURANCE_PAYER["INSURANCE_PAYER"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    APPOINTMENT_JUNC["APPOINTMENT (PATIENT <-> PRACTITIONER)"]
    PATIENT_COVERAGE_JUNC["PATIENT_COVERAGE (PATIENT <-> INSURANCE_PAYER)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  PATIENT ||--o{ PATIENT_CONSENT : "authorizes"
  PATIENT ||--o{ PATIENT_ALLERGY : "reports"
  PATIENT ||--o{ IMMUNIZATION_RECORD : "receives"
  PRACTITIONER ||--o{ IMMUNIZATION_RECORD : "administers"
  CLINICAL_FACILITY ||--o{ APPOINTMENT : "hosts"
  PATIENT ||--o{ APPOINTMENT : "books"
  PRACTITIONER ||--o{ APPOINTMENT : "attends"
  APPOINTMENT ||--o| CLINICAL_ENCOUNTER : "results_in"
  PATIENT ||--o{ CLINICAL_ENCOUNTER : "undergoes"
  PRACTITIONER ||--o{ CLINICAL_ENCOUNTER : "conducts"
  CLINICAL_ENCOUNTER ||--o{ VITAL_SIGN_OBSERVATION : "measures"
  CLINICAL_ENCOUNTER ||--o{ ENCOUNTER_DIAGNOSIS : "concludes"
  CLINICAL_ENCOUNTER ||--o{ PRESCRIPTION_ORDER : "issues"
  MEDICATION_CATALOG ||--o{ PRESCRIPTION_ORDER : "prescribed_as"
  CLINICAL_ENCOUNTER ||--o{ DIAGNOSTIC_LAB_ORDER : "orders"
  DIAGNOSTIC_LAB_ORDER ||--o{ DIAGNOSTIC_LAB_RESULT : "produces"
  INSURANCE_PAYER ||--o{ PATIENT_COVERAGE : "underwrites"
  PATIENT ||--o{ PATIENT_COVERAGE : "holds"
  PATIENT_COVERAGE ||--o{ INSURANCE_CLAIM : "billed_under"
  CLINICAL_ENCOUNTER ||--o{ INSURANCE_CLAIM : "generates"
  INSURANCE_CLAIM ||--|{ CLAIM_LINE_ITEM : "itemizes"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER"]
    Fnd_ORG["ORGANIZATION"]
    Fnd_SEC["SECURITY_POLICY"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["DOCUMENT_FILE"]
    Utils_NOTIF["NOTIFICATION_TEMPLATE"]
    Utils_TAX["TAXONOMY_TAG"]
    Utils_BILLING["PATIENT_INVOICE"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["AUDIT_LOG"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["CALENDAR_SLOT"]
    Ext_INTG["HL7_EDI_GATEWAY"]
    Ext_MON["CRITICAL_LAB_ALERT"]
  end

  subgraph Healthcare_Core ["Healthcare Domain Core"]
    PATIENT["PATIENT"]
    PRACTITIONER["PRACTITIONER"]
    PATIENT_CONSENT["PATIENT_CONSENT"]
    CLINICAL_FACILITY["CLINICAL_FACILITY"]
    APPOINTMENT["APPOINTMENT"]
    CLINICAL_ENCOUNTER["CLINICAL_ENCOUNTER"]
    ENCOUNTER_DIAGNOSIS["ENCOUNTER_DIAGNOSIS"]
    PRESCRIPTION_ORDER["PRESCRIPTION_ORDER"]
    DIAGNOSTIC_LAB_RESULT["DIAGNOSTIC_LAB_RESULT"]
    INSURANCE_CLAIM["INSURANCE_CLAIM"]
  end

  PATIENT -->|user_id| Fnd_USER
  PATIENT -.-> Fnd_SEC
  PRACTITIONER -->|user_id| Fnd_USER
  PRACTITIONER -->|organization_id| Fnd_ORG
  PATIENT_CONSENT -.-> Utils_FILE
  CLINICAL_FACILITY -->|organization_id| Fnd_ORG
  APPOINTMENT -.-> Ext_SCHED
  CLINICAL_ENCOUNTER -.-> Ops_AUDIT
  ENCOUNTER_DIAGNOSIS -.-> Utils_TAX
  PRESCRIPTION_ORDER -.-> Ext_INTG
  DIAGNOSTIC_LAB_RESULT -.-> Ext_MON
  INSURANCE_CLAIM -.-> Ext_INTG
  INSURANCE_CLAIM -.-> Utils_BILLING

```
