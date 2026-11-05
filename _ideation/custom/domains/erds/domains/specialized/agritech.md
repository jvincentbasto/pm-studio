# AgriTech

## Section: Farms, Field Plots (GIS) & Crop Catalog

### `Farms, Geospatially Mapped Plots & Crop Varieties V1`

```mermaid
erDiagram
  CROP_VARIETY {
    uuid id PK
    varchar crop_code UK "RICE_NSIC_RC222, CORN_YEL_HYB, COFFEE_ARABICA, MANGO_CARABAO"
    varchar common_name
    varchar scientific_name
    varchar crop_family "CEREALS, VEGETABLES, FRUITS, LEGUMES, CASH_CROPS"
    int standard_days_to_maturity
    decimal expected_yield_kg_per_ha
  }

  FARM_PROPERTY {
    uuid id PK
    uuid grower_user_id FK "Ref: Fnd.USER"
    uuid cooperative_org_id FK "Ref: Fnd.ORGANIZATION (Nullable)"
    varchar farm_code UK
    varchar farm_name
    varchar municipality_province
    decimal total_hectares
    varchar primary_water_source "IRRIGATED_NIA, DEEP_WELL, RAINFED, DRIP_SYSTEM"
    boolean is_gap_certified "Good Agricultural Practices"
  }

  FIELD_PLOT {
    uuid id PK
    uuid farm_id FK
    varchar plot_code UK "PLOT-A1, TERRACE-04, GREENHOUSE-02"
    varchar plot_name
    decimal area_hectares
    varchar soil_classification "CLAY_LOAM, SANDY_LOAM, SILT, VOLCANIC_ANDISOL"
    text geojson_boundary_polygon
    decimal centroid_latitude
    decimal centroid_longitude
    varchar status "ACTIVE_CULTIVATION, FALLOW, SOIL_PREP, HARVESTING"
  }

  FARM_PROPERTY ||--|{ FIELD_PLOT : "subdivides_into"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["LAND_TITLE_GAP_CERT_DOC (id)"]
    Utils_TAX["AGRO_CLIMATIC_ZONE_TAG (id)"]
  end

  subgraph Farm_V1 ["Farms & GIS Plots V1"]
    FARM_PROPERTY["FARM_PROPERTY (grower_user_id, cooperative_org_id)"]
    FIELD_PLOT["FIELD_PLOT (id)"]
  end

  FARM_PROPERTY -->|grower_user_id -> id| Fnd_USER
  FARM_PROPERTY -->|cooperative_org_id -> id| Fnd_ORG
  FARM_PROPERTY -.->|stores GAP certificates & titles| Utils_FILE
  FIELD_PLOT -.->|tags elevation & climate zone| Utils_TAX

```

## Section: Crop Cycles, Agronomy & Field Operations

### `Planting Seasons, Input Applications & Pest Scouting V1`

```mermaid
erDiagram
  CROP_PLANTING_CYCLE {
    uuid id PK
    uuid plot_id FK "Ref: FIELD_PLOT"
    uuid crop_variety_id FK "Ref: CROP_VARIETY"
    varchar cycle_code UK "2026-WET-PLOT-A1"
    varchar season_name "WET_SEASON, DRY_SEASON, YEAR_ROUND"
    date planting_or_transplanting_date
    date expected_harvest_date
    date actual_harvest_completed_date
    decimal seed_quantity_kg
    decimal projected_yield_kg
    varchar lifecycle_stage "SEEDBED, VEGETATIVE, FLOWERING, GRAIN_FILLING, HARVESTED, FAILED"
  }

  AGRO_INPUT_CATALOG {
    uuid id PK
    varchar sku_code UK
    varchar input_name
    varchar input_category "SEED, INORGANIC_FERTILIZER, ORGANIC_COMPOST, HERBICIDE, PESTICIDE, BIOCONTROL"
    varchar active_ingredient_npk "e.g., 14-14-14, Urea 46-0-0, Glyphosate"
    int pre_harvest_interval_days "Safety withdrawal period before harvest"
    varchar unit_of_measure "BAG_50KG, LITER, KG"
  }

  FIELD_INPUT_APPLICATION {
    uuid id PK
    uuid planting_cycle_id FK
    uuid agro_input_id FK
    uuid applied_by_user_id FK "Ref: Fnd.USER"
    decimal quantity_applied
    varchar application_method "BROADCAST, FOLIAR_SPRAY, DRIP_FERTIGATION, DRONE_SPRAY"
    decimal input_cost_amount
    timestamptz applied_at
  }

  CROP_SCOUTING_OBSERVATION {
    uuid id PK
    uuid planting_cycle_id FK
    uuid agronomist_user_id FK "Ref: Fnd.USER"
    varchar observation_type "PEST_INFESTATION, FUNGAL_DISEASE, NUTRIENT_DEFICIENCY, WEED_PRESSURE, HEALTHY"
    varchar identified_pest_or_disease "Rice Black Bug, Fall Armyworm, Bacterial Leaf Blight"
    varchar severity_level "LOW, MODERATE, HIGH, CRITICAL"
    text recommended_intervention
    timestamptz observed_at
  }

  CROP_VARIETY ||--o{ CROP_PLANTING_CYCLE : "cultivated_in"
  CROP_PLANTING_CYCLE ||--o{ FIELD_INPUT_APPLICATION : "receives"
  AGRO_INPUT_CATALOG ||--o{ FIELD_INPUT_APPLICATION : "applied_as"
  CROP_PLANTING_CYCLE ||--o{ CROP_SCOUTING_OBSERVATION : "monitored_by"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["PEST_LEAF_PHOTO (id)"]
    Utils_NOTIF["PHI_SPRAY_SAFETY_ALERT (id)"]
  end

  subgraph Agronomy_V1 ["Crop Cycles & Agronomy V1"]
    FIELD_INPUT_APPLICATION["FIELD_INPUT_APPLICATION (applied_by_user_id)"]
    CROP_SCOUTING_OBSERVATION["CROP_SCOUTING_OBSERVATION (agronomist_user_id)"]
  end

  FIELD_INPUT_APPLICATION -->|applied_by_user_id -> id| Fnd_USER
  FIELD_INPUT_APPLICATION -.->|alerts if spray violates harvest PHI window| Utils_NOTIF
  CROP_SCOUTING_OBSERVATION -->|agronomist_user_id -> id| Fnd_USER
  CROP_SCOUTING_OBSERVATION -.->|uploads crop disease photos| Utils_FILE

```

## Section: Precision IoT Telemetry & Weather Stations

### `Soil Sensors, Micro-Weather & Automated Irrigation V1`

```mermaid
erDiagram
  FARM_IOT_STATION {
    uuid id PK
    uuid farm_id FK "Ref: FARM_PROPERTY"
    uuid plot_id FK "Ref: FIELD_PLOT (Nullable for farm-wide weather)"
    varchar device_eui UK "LoRaWAN / NB-IoT hardware ID"
    varchar sensor_type "SOIL_NPK_MOISTURE, AUTOMATIC_WEATHER_STATION, WATER_LEVEL_WEIR, SMART_VALVE"
    decimal battery_pct
    varchar status "ONLINE, OFFLINE, LOW_BATTERY, MAINTENANCE"
    timestamptz last_ping_at
  }

  AGRI_TELEMETRY_READING {
    uuid id PK
    uuid iot_station_id FK
    decimal soil_moisture_pct
    decimal soil_temp_celsius
    decimal soil_ph
    decimal soil_ec_salinity
    decimal ambient_temp_celsius
    decimal relative_humidity_pct
    decimal rainfall_mm
    decimal solar_radiation_wm2
    timestamptz recorded_at
  }

  FARM_IOT_STATION ||--o{ AGRI_TELEMETRY_READING : "streams"

```

```mermaid
flowchart TD
  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_LOG["LORAWAN_MQTT_TELEMETRY_STREAM (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["SATELLITE_NDVI_WEATHER_API (id)"]
    Ext_MON["FROST_DROUGHT_THRESHOLD_ALERT (id)"]
  end

  subgraph IoT_V1 ["Precision Agri-IoT V1"]
    FARM_IOT_STATION["FARM_IOT_STATION (id)"]
    AGRI_TELEMETRY_READING["AGRI_TELEMETRY_READING (id)"]
  end

  FARM_IOT_STATION -.->|correlates with Sentinel-2 NDVI imagery| Ext_INTG
  AGRI_TELEMETRY_READING -.->|ingests sensor packets| Ops_LOG
  AGRI_TELEMETRY_READING -.->|triggers irrigation valve on dry soil| Ext_MON

```

## Section: Harvest Lots, Grading & Farm-Gate Offtake

### `Harvest Batches, Quality Grading & Buyer Contracts V1`

```mermaid
erDiagram
  HARVEST_BATCH_LOT {
    uuid id PK
    uuid planting_cycle_id FK "Ref: CROP_PLANTING_CYCLE"
    varchar harvest_lot_qr UK "Traceability QR code"
    date harvest_date
    decimal gross_harvest_weight_kg
    decimal rejected_cull_weight_kg
    decimal net_marketable_weight_kg
    decimal moisture_content_pct "e.g., 14.0% paddy standard"
    varchar quality_grade "GRADE_A_EXPORT, GRADE_B_DOMESTIC, PROCESSING_GRADE"
    varchar storage_location "COLD_STORAGE_01, SILO_B, PACKHOUSE"
    varchar status "HARVESTED, GRADED, IN_STORAGE, SOLD_DISPATCHED"
  }

  OFFTAKE_SALES_CONTRACT {
    uuid id PK
    uuid harvest_lot_id FK
    uuid seller_farmer_or_coop_id FK "Ref: Fnd.ORGANIZATION"
    uuid buyer_aggregator_org_id FK "Ref: Fnd.ORGANIZATION"
    varchar contract_number UK
    decimal contracted_weight_kg
    decimal agreed_price_per_kg
    char currency_code
    decimal total_payout_amount
    varchar settlement_status "PENDING_DELIVERY, WEIGHED_VERIFIED, PAID"
    timestamptz settled_at
  }

  HARVEST_BATCH_LOT ||--o{ OFFTAKE_SALES_CONTRACT : "sold_under"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["FARMGATE_SETTLEMENT_INVOICE (id)"]
    Utils_FILE["TRACEABILITY_PASSPORT_PDF (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["FARM_TO_FORK_PROVENANCE_LOG (id)"]
  end

  subgraph Harvest_V1 ["Harvest & Offtake V1"]
    HARVEST_BATCH_LOT["HARVEST_BATCH_LOT (id)"]
    OFFTAKE_SALES_CONTRACT["OFFTAKE_SALES_CONTRACT (seller_coop_id, buyer_org_id)"]
  end

  HARVEST_BATCH_LOT -.->|immutable spray-to-harvest QR audit| Ops_AUDIT
  HARVEST_BATCH_LOT -.->|generates phytosanitary & QR certificate| Utils_FILE
  OFFTAKE_SALES_CONTRACT -->|seller_farmer_or_coop_id -> id| Fnd_ORG
  OFFTAKE_SALES_CONTRACT -->|buyer_aggregator_org_id -> id| Fnd_ORG
  OFFTAKE_SALES_CONTRACT -.->|disburses farmer payout| Utils_BILLING

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    FARM_PROPERTY["FARM_PROPERTY"]
    FIELD_PLOT["FIELD_PLOT"]
    CROP_PLANTING_CYCLE["CROP_PLANTING_CYCLE"]
    FIELD_INPUT_APPLICATION["FIELD_INPUT_APPLICATION"]
    CROP_SCOUTING_OBSERVATION["CROP_SCOUTING_OBSERVATION"]
    FARM_IOT_STATION["FARM_IOT_STATION"]
    AGRI_TELEMETRY_READING["AGRI_TELEMETRY_READING"]
    HARVEST_BATCH_LOT["HARVEST_BATCH_LOT"]
    OFFTAKE_SALES_CONTRACT["OFFTAKE_SALES_CONTRACT"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    CROP_VARIETY["CROP_VARIETY"]
    AGRO_INPUT_CATALOG["AGRO_INPUT_CATALOG"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    INPUT_APP_JUNC["FIELD_INPUT_APPLICATION (CROP_PLANTING_CYCLE <-> AGRO_INPUT_CATALOG)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  FARM_PROPERTY ||--|{ FIELD_PLOT : "subdivides_into"
  FIELD_PLOT ||--o{ CROP_PLANTING_CYCLE : "hosts"
  CROP_VARIETY ||--o{ CROP_PLANTING_CYCLE : "cultivated_in"
  CROP_PLANTING_CYCLE ||--o{ FIELD_INPUT_APPLICATION : "receives"
  AGRO_INPUT_CATALOG ||--o{ FIELD_INPUT_APPLICATION : "applied_as"
  CROP_PLANTING_CYCLE ||--o{ CROP_SCOUTING_OBSERVATION : "monitored_by"
  FARM_PROPERTY ||--o{ FARM_IOT_STATION : "equips"
  FIELD_PLOT ||--o{ FARM_IOT_STATION : "monitors"
  FARM_IOT_STATION ||--o{ AGRI_TELEMETRY_READING : "streams"
  CROP_PLANTING_CYCLE ||--o{ HARVEST_BATCH_LOT : "yields"
  HARVEST_BATCH_LOT ||--o{ OFFTAKE_SALES_CONTRACT : "sold_under"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER"]
    Fnd_ORG["ORGANIZATION"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["DOCUMENT_FILE"]
    Utils_NOTIF["NOTIFICATION_TEMPLATE"]
    Utils_TAX["AGRO_CLIMATIC_ZONE_TAG"]
    Utils_BILLING["FARMGATE_SETTLEMENT_INVOICE"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["FARM_TO_FORK_PROVENANCE_LOG"]
    Ops_LOG["LORAWAN_MQTT_TELEMETRY_STREAM"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["SATELLITE_NDVI_WEATHER_API"]
    Ext_MON["FROST_DROUGHT_THRESHOLD_ALERT"]
  end

  subgraph AgriTech_Core ["Agriculture & AgriTech Domain Core"]
    FARM_PROPERTY["FARM_PROPERTY"]
    FIELD_PLOT["FIELD_PLOT"]
    CROP_PLANTING_CYCLE["CROP_PLANTING_CYCLE"]
    FIELD_INPUT_APPLICATION["FIELD_INPUT_APPLICATION"]
    CROP_SCOUTING_OBSERVATION["CROP_SCOUTING_OBSERVATION"]
    FARM_IOT_STATION["FARM_IOT_STATION"]
    AGRI_TELEMETRY_READING["AGRI_TELEMETRY_READING"]
    HARVEST_BATCH_LOT["HARVEST_BATCH_LOT"]
    OFFTAKE_SALES_CONTRACT["OFFTAKE_SALES_CONTRACT"]
  end

  FARM_PROPERTY -->|grower_user_id| Fnd_USER
  FARM_PROPERTY -->|cooperative_org_id| Fnd_ORG
  FARM_PROPERTY -.-> Utils_FILE
  FIELD_PLOT -.-> Utils_TAX
  FIELD_INPUT_APPLICATION -->|applied_by_user_id| Fnd_USER
  FIELD_INPUT_APPLICATION -.-> Utils_NOTIF
  CROP_SCOUTING_OBSERVATION -->|agronomist_user_id| Fnd_USER
  CROP_SCOUTING_OBSERVATION -.-> Utils_FILE
  FARM_IOT_STATION -.-> Ext_INTG
  AGRI_TELEMETRY_READING -.-> Ops_LOG
  AGRI_TELEMETRY_READING -.-> Ext_MON
  HARVEST_BATCH_LOT -.-> Ops_AUDIT
  HARVEST_BATCH_LOT -.-> Utils_FILE
  OFFTAKE_SALES_CONTRACT -->|seller_org_id, buyer_org_id| Fnd_ORG
  OFFTAKE_SALES_CONTRACT -.-> Utils_BILLING

```
