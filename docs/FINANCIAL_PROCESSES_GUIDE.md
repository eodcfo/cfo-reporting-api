# EOD Parks - Financial Processes & CFO Reporting Guide

**Document Version:** 1.0
**Last Updated:** January 2026
**Department:** Finance & Accounts

---

## Table of Contents

1. [Financial Overview](#1-financial-overview)
2. [Revenue Classification Rules](#2-revenue-classification-rules)
3. [Daily Financial Workflows](#3-daily-financial-workflows)
4. [CFO Reporting System](#4-cfo-reporting-system)
5. [Reconciliation Procedures](#5-reconciliation-procedures)
6. [Month-End Closing](#6-month-end-closing)
7. [Financial Controls](#7-financial-controls)
8. [Audit Requirements](#8-audit-requirements)

---

## 1. Financial Overview

### 1.1 Revenue Streams

EOD Parks generate revenue from multiple streams across 4 locations:

| Revenue Stream | Description | Typical % of Total |
|----------------|-------------|-------------------|
| **Gate Revenue** | Entry tickets, locker charges | 50-60% |
| **F&B Revenue** | Food and beverage sales | 20-25% |
| **Park Games** | Attractions, rides, activities | 15-20% |
| **Annual Passes** | Yearly membership sales | 5-10% |

### 1.2 Cost Centers

| Cost Center | Includes |
|-------------|----------|
| **Operations** | Staff salaries, utilities, maintenance |
| **F&B COGS** | Raw materials, packaging, wastage |
| **Marketing** | Promotions, advertising, events |
| **Administration** | Office expenses, insurance, compliance |
| **Capital** | Equipment, infrastructure, depreciation |

### 1.3 Financial Calendar

| Activity | Frequency | Due Date |
|----------|-----------|----------|
| Daily DSR | Daily | 10 PM same day |
| Weekly Summary | Weekly | Monday 12 PM |
| GST Filing | Monthly | 20th of month |
| MIS Report | Monthly | 5th of next month |
| Statutory Audit | Annual | As per Companies Act |
| Tax Audit | Annual | September 30 |

---

## 2. Revenue Classification Rules

### 2.1 Classification Hierarchy

The automated CFO reporting system classifies revenue using the following priority order:

```
1. Branch-based classification (highest priority)
   └── DME branch → All revenue = Gate Revenue (DME)

2. Counter-based classification
   ├── TC-* counters → Gate Revenue (MV)
   ├── F&B counters → F&B Revenue
   └── Game counters → Park Games Revenue

3. Item-based classification
   ├── Annual Pass items → Annual Pass Revenue
   ├── F&B items → F&B Revenue
   └── Locker Charges → Gate Revenue (MV)

4. Default → Unclassified (requires manual review)
```

### 2.2 Detailed Classification Rules

#### Gate Revenue (MV)

**Rule Set:**
```
IF branch = "eod" AND (
    counter STARTS WITH "tc-" OR
    item = "Locker Charges"
)
THEN classify as "Gate Revenue (MV)"
```

**Included Transactions:**
- Adult entry tickets
- Child entry tickets
- Senior citizen tickets
- Group booking tickets
- Re-entry charges
- Locker rental fees

#### Gate Revenue (DME)

**Rule Set:**
```
IF branch = "every other day at dme"
THEN classify as "Gate Revenue (DME)"
```

**Note:** All transactions from DME location are automatically classified here, regardless of counter type.

#### F&B Revenue

**Rule Set:**
```
IF counter IN [
    "momo kiosk", "softy corner", "eod maggi",
    "dhinchak dhaba", "ice cream parlour & kart",
    "dhinchak by the lake", "dhinchak nukkad",
    "snow pops n more", "buffet & events",
    "tea stall", "trampoline cafe"
]
OR item IN [
    "just milk", "veg sandwich", "veg pizza", "veg pasta",
    "masala chai", "hot coffee", "water bottle",
    "coke", "sprite", "fanta", "tea",
    "lunch coupon", "buffet"
]
THEN classify as "F&B Revenue"
```

**Matching Rules:**
- Case-insensitive matching
- Space-insensitive matching
- Partial match NOT supported (exact match required)

#### Annual Pass Revenue

**Rule Set:**
```
IF item CONTAINS [
    "annual pass",
    "annual pass kids",
    "annual pass one-time",
    "annual pass unlimited"
]
THEN classify as "Annual Pass Revenue"
```

**Pass Types:**
| Pass Type | Description | Validity |
|-----------|-------------|----------|
| Annual Pass | Standard adult pass | 1 year |
| Annual Pass Kids | Children's pass | 1 year |
| Annual Pass One-Time | Single annual entry | 1 year |
| Annual Pass Unlimited | Unlimited entries | 1 year |

#### Park Games Revenue

**Rule Set:**
```
IF counter IN [
    "jump n fun", "p&h", "boating",
    "vr games", "e-o-d gun shooting",
    "carnival event", "carnival games"
]
THEN classify as "Park Games Revenue"
```

#### Unclassified Revenue

**Rule:**
```
IF no other rule matches
THEN classify as "Unclassified"
```

**Action Required:**
- Review daily for classification
- Update rules if pattern emerges
- Manual adjustment in reports

### 2.3 Classification Exceptions

| Scenario | Handling |
|----------|----------|
| New counter added | Add to rules configuration |
| New item introduced | Verify category, update rules |
| Cross-selling (F&B at games) | Classify by counter |
| Promotional bundles | Split by component or classify by primary |
| Complimentary items | Record at ₹0, classify normally |

---

## 3. Daily Financial Workflows

### 3.1 Morning Procedures (8:00 AM - 10:00 AM)

**Finance Team Tasks:**

| Time | Task | Owner |
|------|------|-------|
| 8:00 AM | Review previous day's DSR | Finance Executive |
| 8:30 AM | Reconcile cash collections | Accountant |
| 9:00 AM | Verify UPI settlements (T-1) | Accountant |
| 9:30 AM | Investigate variances | Finance Manager |
| 10:00 AM | Finalize previous day closing | Finance Manager |

**Cash Float Distribution:**

```
Finance Safe
    │
    ├──► TC-1: ₹5,000
    ├──► TC-2: ₹5,000
    ├──► F&B Counters: ₹2,000 each
    └──► Games Counters: ₹2,000 each
```

### 3.2 During Operations (10:00 AM - 7:00 PM)

**Monitoring Tasks:**

| Interval | Task |
|----------|------|
| Hourly | POS connectivity check |
| 2:00 PM | Mid-day cash collection (high volume days) |
| 4:00 PM | UPI status verification |
| As needed | Void/refund approvals |

### 3.3 Closing Procedures (7:00 PM - 10:00 PM)

**Step-by-Step Workflow:**

```
7:00 PM  │ Last entry announcement
         │
7:30 PM  │ Park closing - attractions wind down
         │
8:00 PM  │ POS closing begins
         │  ├── Generate Z-reports
         │  ├── Export transaction data
         │  └── Print cash summary
         │
8:30 PM  │ Cash collection
         │  ├── Count cash at each counter
         │  ├── Supervisor verification
         │  └── Transport to cash room
         │
9:00 PM  │ Cash room processing
         │  ├── Denomination count
         │  ├── Reconciliation with Z-reports
         │  └── Variance documentation
         │
9:30 PM  │ DSR compilation
         │  ├── POS file preparation
         │  ├── UPI file preparation
         │  └── Exception documentation
         │
10:00 PM │ CFO report submission
            ├── Upload to reporting system
            └── Notify stakeholders
```

### 3.4 DSR File Preparation

**POS File (CSV) Structure:**

| Column | Data Type | Example |
|--------|-----------|---------|
| Transaction Date | Date | 2026-01-15 |
| Transaction Time | Time | 14:30:25 |
| Branch | Text | eod |
| Counter | Text | TC-1 |
| Item Name | Text | Adult Entry Ticket |
| Quantity | Integer | 2 |
| Gross Amount | Decimal | 500.00 |
| Discount | Decimal | 50.00 |
| Net Amount | Decimal | 450.00 |
| Payment Mode | Text | UPI |

**UPI File (CSV) Structure:**

| Column | Data Type | Example |
|--------|-----------|---------|
| Transaction ID | Text | UTR123456789 |
| Date | Date | 2026-01-15 |
| Time | Time | 14:30:25 |
| Amount | Decimal | 450.00 |
| Status | Text | SUCCESS |
| Customer Reference | Text | 9876543210 |

---

## 4. CFO Reporting System

### 4.1 System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     DATA SOURCES                         │
├─────────────┬─────────────┬─────────────┬───────────────┤
│   POS CSV   │   UPI CSV   │ Screenshots │  Event DSR    │
└──────┬──────┴──────┬──────┴──────┬──────┴───────┬───────┘
       │             │             │              │
       └─────────────┴─────────────┴──────────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │    CFO Reporting API   │
              │   /process-cfo         │
              └───────────┬────────────┘
                          │
           ┌──────────────┴──────────────┐
           │    Classification Engine    │
           │  ┌────────────────────────┐ │
           │  │ 1. Branch Rules        │ │
           │  │ 2. Counter Rules       │ │
           │  │ 3. Item Rules          │ │
           │  └────────────────────────┘ │
           └──────────────┬──────────────┘
                          │
                          ▼
              ┌────────────────────────┐
              │    Revenue Breakdown    │
              │  ┌──────────────────┐  │
              │  │ Gate Revenue MV  │  │
              │  │ Gate Revenue DME │  │
              │  │ F&B Revenue      │  │
              │  │ Annual Pass      │  │
              │  │ Park Games       │  │
              │  │ Unclassified     │  │
              │  └──────────────────┘  │
              └────────────────────────┘
```

### 4.2 Using the Reporting System

**Endpoint:** `POST /process-cfo`

**Request Format:** `multipart/form-data`

**Required Files:**

| Parameter | File Type | Required |
|-----------|-----------|----------|
| `pos_file` | CSV | Yes |
| `upi_file` | CSV | Yes |
| `screenshot` | Image | Optional |
| `event_dsr` | CSV | Optional |

**Example Response:**

```json
{
    "status": "success",
    "summary": {
        "pos_rows": 247,
        "upi_rows": 156,
        "total_transactions": 403,
        "processing_date": "2026-01-15"
    },
    "revenue_breakdown": {
        "F&B Revenue": 67500.00,
        "Gate Revenue (MV)": 185000.00,
        "Gate Revenue (DME)": 42000.00,
        "Annual Pass Revenue": 24000.00,
        "Park Games Revenue": 38500.00,
        "Unclassified": 3000.00
    },
    "total_revenue": 360000.00
}
```

### 4.3 Report Interpretation

**Revenue Breakdown Analysis:**

| Metric | Formula | Target |
|--------|---------|--------|
| Gate % | Gate Revenue / Total × 100 | 50-60% |
| F&B % | F&B Revenue / Total × 100 | 20-25% |
| Per Capita F&B | F&B Revenue / Gate Entries | ₹80-120 |
| Unclassified % | Unclassified / Total × 100 | < 2% |

### 4.4 Error Handling

| Error | Cause | Resolution |
|-------|-------|------------|
| Invalid file format | Non-CSV uploaded | Convert to CSV |
| Missing columns | Required fields absent | Check file structure |
| Data type mismatch | Text in numeric field | Clean data |
| Empty file | No transactions | Verify data export |

---

## 5. Reconciliation Procedures

### 5.1 Daily Cash Reconciliation

**Reconciliation Formula:**

```
Opening Float
+ Cash Sales (from POS)
- Cash Payouts (if any)
= Expected Closing Cash
────────────────────────
Actual Closing Cash
- Expected Closing Cash
= Variance
```

**Variance Tolerance:**

| Counter Type | Acceptable Variance |
|--------------|---------------------|
| Ticket Counter | ± ₹50 |
| F&B Counter | ± ₹30 |
| Games Counter | ± ₹30 |

### 5.2 UPI Reconciliation

**Daily Process:**

1. Download UPI settlement report from bank
2. Match with POS UPI transactions
3. Identify:
   - Settled transactions ✓
   - Pending settlements (T+1)
   - Failed transactions ✗
   - Disputed transactions ⚠

**Reconciliation Matrix:**

| POS Status | Bank Status | Action |
|------------|-------------|--------|
| Success | Settled | None - matched |
| Success | Pending | Track for T+1 |
| Success | Not found | Investigate |
| Failed | Settled | Refund customer |
| Not found | Settled | Record in POS |

### 5.3 Cross-Location Reconciliation

**Weekly Check:**
- Compare reported vs. deposited by location
- Verify inter-park transfers (if any)
- Reconcile shared cost allocations

### 5.4 Bank Reconciliation

**Monthly Process:**

```
Book Balance (as per records)
+ Deposits in transit
- Outstanding cheques
+ Bank credits not recorded
- Bank charges not recorded
= Bank Balance (as per statement)
```

---

## 6. Month-End Closing

### 6.1 Closing Calendar

| Day | Activity |
|-----|----------|
| 1st-3rd | Final daily reconciliations |
| 4th | Preliminary MIS preparation |
| 5th | MIS report submission |
| 10th | Inventory valuation |
| 15th | Inter-company reconciliation |
| 18th | GSTR preparation |
| 20th | GST filing deadline |
| 25th | Provisions and accruals |
| Last day | Books closure |

### 6.2 MIS Report Components

**Revenue Analysis:**
- Location-wise revenue breakdown
- Category-wise revenue analysis
- Day-wise trend analysis
- YoY/MoM comparison

**Cost Analysis:**
- F&B COGS percentage
- Staff cost ratio
- Utility costs
- Marketing spend

**Key Metrics:**
- Average Revenue Per User (ARPU)
- Per Capita Spend
- F&B Conversion Rate
- Annual Pass Penetration

### 6.3 GST Compliance

**Applicable Rates:**

| Category | HSN/SAC | GST Rate |
|----------|---------|----------|
| Entry tickets | 9996 | 18% |
| F&B (restaurant) | 9963 | 5% (no ITC) |
| F&B (packaged) | Varies | 12-18% |
| Games/Rides | 9996 | 18% |
| Annual Pass | 9996 | 18% |

**Monthly Filing:**
- GSTR-1: Outward supplies (by 11th)
- GSTR-3B: Summary return (by 20th)

---

## 7. Financial Controls

### 7.1 Segregation of Duties

| Function | Cannot Also Perform |
|----------|---------------------|
| Cash handling | Cash recording |
| POS operation | Cash reconciliation |
| Approval authority | Transaction entry |
| Bank reconciliation | Journal entries |

### 7.2 Authorization Matrix

| Transaction Type | Amount | Approver |
|------------------|--------|----------|
| Petty cash | Up to ₹5,000 | Supervisor |
| Refunds | Up to ₹1,000 | Manager |
| Refunds | ₹1,000+ | Finance Head |
| Voids | Any | Supervisor |
| Write-offs | Up to ₹5,000 | Manager |
| Write-offs | ₹5,000+ | CFO |

### 7.3 Audit Trail Requirements

**Retained for 7 Years:**
- All POS transaction logs
- UPI/digital payment records
- Cash collection registers
- Bank statements
- Reconciliation documents
- DSR reports
- CFO system outputs

### 7.4 Fraud Prevention

**Red Flags:**
- Frequent voids by same operator
- Cash variances pattern
- Unusual transaction timing
- Altered receipts
- Missing sequence numbers

**Controls:**
- Surprise cash counts
- CCTV review
- Transaction log analysis
- Customer feedback monitoring
- Whistleblower mechanism

---

## 8. Audit Requirements

### 8.1 Internal Audit Schedule

| Audit Area | Frequency | Focus |
|------------|-----------|-------|
| Cash handling | Monthly | Surprise counts, procedures |
| Revenue | Quarterly | Classification accuracy |
| Inventory | Quarterly | Physical vs. book |
| Compliance | Half-yearly | GST, licenses |
| IT controls | Annual | System security |

### 8.2 External Audit Preparation

**Documents Required:**

- [ ] Trial balance
- [ ] Bank reconciliation statements
- [ ] Fixed assets register
- [ ] Inventory valuation
- [ ] Revenue classification summary
- [ ] GST reconciliation
- [ ] Cash flow statement
- [ ] All POS/UPI reports

### 8.3 Audit Queries - Standard Responses

| Query Type | Documentation |
|------------|---------------|
| Revenue recognition | POS reports + CFO system output |
| Cash verification | Daily reconciliation sheets |
| Bank confirmation | Bank statements + reconciliation |
| Inventory valuation | Stock registers + invoices |
| Related party | Inter-company reconciliation |

---

## Appendix: Financial Metrics Dashboard

### Key Performance Indicators (KPIs)

| KPI | Formula | Target | Frequency |
|-----|---------|--------|-----------|
| Daily Revenue | Sum of all revenue | Budget | Daily |
| Gate Conversion | Tickets sold / Footfall | >80% | Daily |
| F&B Per Capita | F&B Revenue / Entries | ₹100 | Weekly |
| Unclassified % | Unclassified / Total | <2% | Daily |
| Cash Variance | Actual - Expected | ₹0 | Daily |
| Collection Efficiency | Collected / Billed | 100% | Monthly |
| ARPU | Revenue / Unique Visitors | ₹300 | Monthly |

### Revenue Budget Template

| Location | Gate | F&B | Games | Annual Pass | Total |
|----------|------|-----|-------|-------------|-------|
| EOD MV | | | | | |
| EOD DME | | | | | |
| EOD Agra | | | | | |
| EOD Subhash | | | | | |
| **Total** | | | | | |

---

*This document is confidential and intended for Finance team use.*

**© 2026 Every Other Day (EOD) Parks - Finance Department**
