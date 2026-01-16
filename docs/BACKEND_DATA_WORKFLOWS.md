# EOD Parks - Backend Data Collection & Processing Workflows

**Document Version:** 1.0
**Last Updated:** January 2026
**Department:** IT & Operations

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Data Collection Points](#2-data-collection-points)
3. [Data Flow Architecture](#3-data-flow-architecture)
4. [File Format Specifications](#4-file-format-specifications)
5. [Data Processing Workflows](#5-data-processing-workflows)
6. [Integration Points](#6-integration-points)
7. [Error Handling & Recovery](#7-error-handling--recovery)
8. [Data Security & Backup](#8-data-security--backup)

---

## 1. System Overview

### 1.1 Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| Backend API | Python Flask | Data processing & reporting |
| Hosting | Railway.app | Cloud deployment |
| Data Format | CSV | Transaction data exchange |
| File Processing | Pandas | Data manipulation |
| Excel Export | openpyxl | Report generation |

### 1.2 System Components

```
┌─────────────────────────────────────────────────────────────┐
│                    EOD DATA ECOSYSTEM                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐       │
│  │   POS       │   │   Payment   │   │   Manual    │       │
│  │  Terminals  │   │  Gateways   │   │   Entry     │       │
│  └──────┬──────┘   └──────┬──────┘   └──────┬──────┘       │
│         │                 │                 │               │
│         └────────────┬────┴────────────────┘               │
│                      │                                      │
│                      ▼                                      │
│              ┌───────────────┐                              │
│              │ Data Staging  │                              │
│              │    (CSV)      │                              │
│              └───────┬───────┘                              │
│                      │                                      │
│                      ▼                                      │
│              ┌───────────────┐                              │
│              │ CFO Reporting │                              │
│              │     API       │                              │
│              └───────┬───────┘                              │
│                      │                                      │
│                      ▼                                      │
│              ┌───────────────┐                              │
│              │   Revenue     │                              │
│              │  Dashboard    │                              │
│              └───────────────┘                              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 Locations & System Codes

| Park Location | System Branch Code | Data Source ID |
|---------------|-------------------|----------------|
| EOD Adventure Park (MV) | `eod` | EOD-MV-001 |
| Every Other Day at Ghaziabad (DME) | `every other day at dme` | EOD-DME-001 |
| EOD Agra Chaupati | `eod agra chaupati` | EOD-AGRA-001 |
| EOD Subhash Park | `eod subhash park` | EOD-SUB-001 |

---

## 2. Data Collection Points

### 2.1 POS Terminals

**Data Captured:**
- Transaction timestamp
- Counter/location
- Item details
- Quantity
- Amount (gross, discount, net)
- Payment mode
- Operator ID

**Collection Schedule:**
| Event | Trigger | Action |
|-------|---------|--------|
| Transaction | Each sale | Real-time write to local DB |
| Shift end | Operator logout | Shift summary generation |
| Day end | 8:00 PM | Z-report + CSV export |

### 2.2 Payment Gateways

**UPI Providers:**
- Google Pay
- PhonePe
- Paytm
- BHIM UPI
- Bank Apps

**Data Flow:**
```
Customer Payment
       │
       ▼
┌─────────────────┐
│  UPI Gateway    │
│   (NPCI)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Bank Account   │
│  (Settlement)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Bank Statement │
│  (CSV Export)   │
└─────────────────┘
```

### 2.3 Manual Data Entry Points

| Data Type | Source | Entry Method |
|-----------|--------|--------------|
| Screenshot | Manual verification | File upload |
| Event DSR | Special events | CSV preparation |
| Adjustments | Finance team | Manual entry |
| Corrections | Supervisor | Override entry |

---

## 3. Data Flow Architecture

### 3.1 End-to-End Data Flow

```
STAGE 1: DATA GENERATION
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  [EOD MV POS]  [EOD DME POS]  [Agra POS]  [Subhash POS] │
│       │              │            │            │         │
│       └──────────────┴────────────┴────────────┘         │
│                          │                               │
└──────────────────────────┼───────────────────────────────┘
                           │
                           ▼
STAGE 2: DATA EXTRACTION
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  ┌────────────┐    ┌────────────┐    ┌────────────┐     │
│  │ POS Export │    │ UPI Export │    │  Manual    │     │
│  │   (CSV)    │    │   (CSV)    │    │  Uploads   │     │
│  └─────┬──────┘    └─────┬──────┘    └─────┬──────┘     │
│        │                 │                 │             │
└────────┼─────────────────┼─────────────────┼─────────────┘
         │                 │                 │
         ▼                 ▼                 ▼
STAGE 3: DATA STAGING
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  ┌─────────────────────────────────────────────────┐    │
│  │              FILE STAGING AREA                   │    │
│  │  • pos_file.csv                                  │    │
│  │  • upi_file.csv                                  │    │
│  │  • screenshot.jpg                                │    │
│  │  • event_dsr.csv                                 │    │
│  └─────────────────────────────────────────────────┘    │
│                          │                               │
└──────────────────────────┼───────────────────────────────┘
                           │
                           ▼
STAGE 4: DATA PROCESSING
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  ┌─────────────────────────────────────────────────┐    │
│  │           CFO REPORTING API                      │    │
│  │         POST /process-cfo                        │    │
│  │                                                  │    │
│  │  1. File validation                              │    │
│  │  2. Data parsing (Pandas)                        │    │
│  │  3. Classification engine                        │    │
│  │  4. Revenue aggregation                          │    │
│  │  5. Response generation                          │    │
│  └─────────────────────────────────────────────────┘    │
│                          │                               │
└──────────────────────────┼───────────────────────────────┘
                           │
                           ▼
STAGE 5: OUTPUT & REPORTING
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  ┌────────────┐    ┌────────────┐    ┌────────────┐     │
│  │   JSON     │    │   CFO      │    │   Audit    │     │
│  │  Response  │    │ Dashboard  │    │   Trail    │     │
│  └────────────┘    └────────────┘    └────────────┘     │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### 3.2 Data Collection Timeline

| Time | Action | System |
|------|--------|--------|
| Real-time | Transaction recording | POS |
| Every hour | UPI status sync | Payment Gateway |
| 8:00 PM | Day-end POS export | POS |
| 8:30 PM | UPI file extraction | Bank Portal |
| 9:00 PM | File staging | Local/Cloud |
| 9:30 PM | API processing | CFO System |
| 10:00 PM | Report delivery | Email/Dashboard |

---

## 4. File Format Specifications

### 4.1 POS File Format

**Filename Convention:** `pos_YYYYMMDD_LOCATION.csv`

**Example:** `pos_20260115_eodmv.csv`

**Column Specifications:**

| Column Name | Data Type | Format | Required | Description |
|-------------|-----------|--------|----------|-------------|
| transaction_date | Date | YYYY-MM-DD | Yes | Date of transaction |
| transaction_time | Time | HH:MM:SS | Yes | Time of transaction |
| branch | String | lowercase | Yes | Park location code |
| counter | String | lowercase | Yes | Counter name |
| item_name | String | - | Yes | Product/service name |
| quantity | Integer | - | Yes | Number of units |
| gross_amount | Decimal | 0.00 | Yes | Amount before discount |
| discount | Decimal | 0.00 | No | Discount amount |
| net_amount | Decimal | 0.00 | Yes | Final amount |
| payment_mode | String | - | No | Payment method |

**Sample POS File:**
```csv
transaction_date,transaction_time,branch,counter,item_name,quantity,gross_amount,discount,net_amount,payment_mode
2026-01-15,10:15:23,eod,tc-1,Adult Entry Ticket,2,500.00,0.00,500.00,Cash
2026-01-15,10:18:45,eod,tc-1,Child Entry Ticket,1,200.00,0.00,200.00,UPI
2026-01-15,10:25:12,eod,momo kiosk,Veg Momos,2,160.00,10.00,150.00,Cash
2026-01-15,10:30:00,every other day at dme,tc-1,Entry Ticket,3,750.00,0.00,750.00,Card
2026-01-15,11:00:15,eod,vr games,VR Session,1,300.00,0.00,300.00,UPI
```

### 4.2 UPI File Format

**Filename Convention:** `upi_YYYYMMDD.csv`

**Example:** `upi_20260115.csv`

**Column Specifications:**

| Column Name | Data Type | Format | Required | Description |
|-------------|-----------|--------|----------|-------------|
| transaction_id | String | UTRxxxxxxxx | Yes | Unique transaction reference |
| date | Date | YYYY-MM-DD | Yes | Transaction date |
| time | Time | HH:MM:SS | Yes | Transaction time |
| amount | Decimal | 0.00 | Yes | Transaction amount |
| status | String | SUCCESS/FAILED/PENDING | Yes | Transaction status |
| customer_ref | String | - | No | Customer VPA or phone |
| bank_ref | String | - | No | Bank reference number |

**Sample UPI File:**
```csv
transaction_id,date,time,amount,status,customer_ref,bank_ref
UTR123456789,2026-01-15,10:18:45,200.00,SUCCESS,9876543210@upi,HDFC12345
UTR123456790,2026-01-15,11:00:15,300.00,SUCCESS,user@okaxis,AXIS67890
UTR123456791,2026-01-15,11:15:30,450.00,SUCCESS,payment@paytm,PAYTM11111
UTR123456792,2026-01-15,11:20:00,150.00,FAILED,user@ybl,YBL22222
```

### 4.3 Event DSR File Format

**Filename Convention:** `event_dsr_YYYYMMDD_EVENTNAME.csv`

**Example:** `event_dsr_20260115_corporateouting.csv`

**Columns:** Same as POS file with additional:
- `event_name`: Name of special event
- `organizer`: Event organizer/client
- `package_type`: Package purchased

### 4.4 Screenshot Requirements

**Accepted Formats:** JPG, PNG, PDF

**Naming Convention:** `screenshot_YYYYMMDD_DESCRIPTION.ext`

**Use Cases:**
- POS system errors
- Manual transaction verification
- Physical receipt backup
- Audit evidence

---

## 5. Data Processing Workflows

### 5.1 API Processing Logic

**Endpoint:** `POST /process-cfo`

**Processing Steps:**

```python
# Pseudocode for processing workflow

def process_cfo_data(pos_file, upi_file, screenshot, event_dsr):

    # Step 1: File Validation
    validate_file_format(pos_file)
    validate_file_format(upi_file)

    # Step 2: Data Loading
    pos_df = load_csv(pos_file)
    upi_df = load_csv(upi_file)

    # Step 3: Data Cleaning
    pos_df = clean_data(pos_df)
    # - Normalize branch names (lowercase)
    # - Normalize counter names (lowercase)
    # - Handle missing values

    # Step 4: Classification
    pos_df['category'] = pos_df.apply(classify_transaction, axis=1)

    # Step 5: Aggregation
    revenue_breakdown = pos_df.groupby('category')['net_amount'].sum()

    # Step 6: Response Generation
    return {
        'status': 'success',
        'summary': generate_summary(pos_df, upi_df),
        'revenue_breakdown': revenue_breakdown.to_dict()
    }
```

### 5.2 Classification Engine

**Classification Priority Order:**

```
┌────────────────────────────────────────────────────────────┐
│                CLASSIFICATION ENGINE                        │
├────────────────────────────────────────────────────────────┤
│                                                             │
│  PRIORITY 1: Branch-Based Classification                    │
│  ┌────────────────────────────────────────────────────┐    │
│  │ IF branch == "every other day at dme"              │    │
│  │ THEN return "Gate Revenue (DME)"                   │    │
│  └────────────────────────────────────────────────────┘    │
│                          │                                  │
│                          ▼ (if not matched)                 │
│                                                             │
│  PRIORITY 2: Counter + Item Based Classification            │
│  ┌────────────────────────────────────────────────────┐    │
│  │ IF branch == "eod"                                 │    │
│  │   IF counter.startswith("tc-") OR                  │    │
│  │      item == "locker charges"                      │    │
│  │   THEN return "Gate Revenue (MV)"                  │    │
│  │                                                    │    │
│  │   ELIF counter IN f&b_counters OR                  │    │
│  │        item IN f&b_items                           │    │
│  │   THEN return "F&B Revenue"                        │    │
│  │                                                    │    │
│  │   ELIF "annual pass" IN item.lower()               │    │
│  │   THEN return "Annual Pass Revenue"                │    │
│  │                                                    │    │
│  │   ELIF counter IN game_counters                    │    │
│  │   THEN return "Park Games Revenue"                 │    │
│  └────────────────────────────────────────────────────┘    │
│                          │                                  │
│                          ▼ (if not matched)                 │
│                                                             │
│  PRIORITY 3: Default                                        │
│  ┌────────────────────────────────────────────────────┐    │
│  │ return "Unclassified"                              │    │
│  └────────────────────────────────────────────────────┘    │
│                                                             │
└────────────────────────────────────────────────────────────┘
```

### 5.3 Data Normalization Rules

**Text Normalization:**
```
Input: "Momo Kiosk"    → Output: "momo kiosk"
Input: "TC-1"          → Output: "tc-1"
Input: "VEG SANDWICH"  → Output: "veg sandwich"
Input: "  Tea Stall  " → Output: "tea stall"
```

**Amount Normalization:**
```
Input: "500"           → Output: 500.00
Input: "1,200.50"      → Output: 1200.50
Input: "-"             → Output: 0.00
Input: ""              → Output: 0.00
```

---

## 6. Integration Points

### 6.1 Current Integrations

| System | Integration Type | Data Flow |
|--------|-----------------|-----------|
| POS System | File Export | POS → CSV → API |
| Bank Portal | Manual Export | Bank → CSV → API |
| Email System | API Response | API → Notification |

### 6.2 API Integration Details

**Base URL:** `https://[deployment-url].railway.app`

**Endpoint:** `POST /process-cfo`

**Content-Type:** `multipart/form-data`

**Request Example (cURL):**
```bash
curl -X POST https://[deployment-url].railway.app/process-cfo \
  -F "pos_file=@/path/to/pos_20260115.csv" \
  -F "upi_file=@/path/to/upi_20260115.csv" \
  -F "screenshot=@/path/to/screenshot.jpg" \
  -F "event_dsr=@/path/to/event_dsr.csv"
```

**Response Schema:**
```json
{
  "status": "string",          // "success" or "error"
  "message": "string",         // Error message if applicable
  "summary": {
    "pos_rows": "integer",     // Number of POS transactions
    "upi_rows": "integer",     // Number of UPI transactions
    "total_transactions": "integer"
  },
  "revenue_breakdown": {
    "F&B Revenue": "decimal",
    "Gate Revenue (MV)": "decimal",
    "Gate Revenue (DME)": "decimal",
    "Annual Pass Revenue": "decimal",
    "Park Games Revenue": "decimal",
    "Unclassified": "decimal"
  }
}
```

### 6.3 Future Integration Roadmap

| Phase | Integration | Purpose |
|-------|-------------|---------|
| Phase 1 | Real-time POS sync | Live transaction feed |
| Phase 2 | Automated UPI fetch | Bank API integration |
| Phase 3 | Dashboard integration | Visual analytics |
| Phase 4 | Inventory system | Stock management |

---

## 7. Error Handling & Recovery

### 7.1 Common Errors & Solutions

| Error Code | Description | Cause | Solution |
|------------|-------------|-------|----------|
| `FILE_FORMAT_ERROR` | Invalid file format | Non-CSV file uploaded | Convert to CSV |
| `MISSING_COLUMNS` | Required columns absent | Incorrect export | Verify POS export settings |
| `DATA_TYPE_ERROR` | Invalid data types | Text in numeric fields | Clean data before upload |
| `EMPTY_FILE` | No data in file | Failed export | Retry POS export |
| `PROCESSING_ERROR` | Server processing failed | System issue | Retry or contact support |

### 7.2 Error Recovery Procedures

**File Upload Failure:**
1. Verify file format (must be .csv)
2. Check file encoding (UTF-8 recommended)
3. Validate column headers
4. Remove special characters
5. Retry upload

**Processing Failure:**
1. Check API status
2. Verify data integrity
3. Review error message
4. Contact IT support if persistent

### 7.3 Data Recovery

**Lost POS Data:**
1. Access POS system backup
2. Re-export from local database
3. Manual reconstruction from Z-reports
4. Document gaps in daily report

**Lost UPI Data:**
1. Download from bank portal
2. Request statement from bank
3. Match with POS records
4. Document discrepancies

---

## 8. Data Security & Backup

### 8.1 Security Measures

| Layer | Security Measure |
|-------|------------------|
| Transport | HTTPS encryption |
| Access | Role-based permissions |
| Storage | Encrypted at rest |
| Audit | Activity logging |

### 8.2 Backup Schedule

| Data Type | Backup Frequency | Retention |
|-----------|------------------|-----------|
| POS transactions | Daily | 7 years |
| UPI records | Daily | 7 years |
| CFO reports | Daily | 7 years |
| System logs | Weekly | 1 year |

### 8.3 Data Retention Policy

**Mandatory Retention (Legal):**
- Financial records: 7 years
- Tax documents: 7 years
- Audit trails: 7 years

**Operational Retention:**
- Daily reports: 3 years online, 7 years archive
- Raw data files: 1 year online, 7 years archive
- System logs: 1 year

### 8.4 Disaster Recovery

**Recovery Point Objective (RPO):** 24 hours
**Recovery Time Objective (RTO):** 4 hours

**Recovery Steps:**
1. Identify data loss extent
2. Restore from latest backup
3. Reconcile with source systems
4. Document recovery actions
5. Update backup procedures

---

## Appendix: System Configuration

### Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | API port | 5000 |
| `ENVIRONMENT` | Deployment env | production |
| `LOG_LEVEL` | Logging verbosity | INFO |

### Counter Configuration

**F&B Counters List:**
```python
F_AND_B_COUNTERS = [
    "momo kiosk",
    "softy corner",
    "eod maggi",
    "dhinchak dhaba",
    "ice cream parlour & kart",
    "dhinchak by the lake",
    "dhinchak nukkad",
    "snow pops n more",
    "buffet & events",
    "tea stall",
    "trampoline cafe"
]
```

**F&B Items List:**
```python
F_AND_B_ITEMS = [
    "just milk",
    "veg sandwich",
    "veg pizza",
    "veg pasta",
    "masala chai",
    "hot coffee",
    "water bottle",
    "coke",
    "sprite",
    "fanta",
    "tea",
    "lunch coupon",
    "buffet"
]
```

**Game Counters List:**
```python
GAME_COUNTERS = [
    "jump n fun",
    "p&h",
    "boating",
    "vr games",
    "e-o-d gun shooting",
    "carnival event",
    "carnival games"
]
```

---

*This document is confidential and intended for IT and Operations teams.*

**© 2026 Every Other Day (EOD) Parks - IT Department**
