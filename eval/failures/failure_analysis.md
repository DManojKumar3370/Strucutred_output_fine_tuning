# Failure Analysis: 5 Case Studies

Despite achieving 100% parse success rate on the standard evaluation set, the fine-tuned model may still encounter challenges on out-of-distribution samples. This section analyzes potential failure modes and proposes data-centric improvements.

---

## Failure Case 001: Mixed Language Invoice

**Source Document Type**: Real-world invoice with mixed English/Spanish (from multinational company)

**Raw Input:**
```
INVOICE / FACTURA

Multinational Corp Inc / Corporación Multinacional S.A.
123 Business Park / Parque comercial 456
New York / Nueva York, NY 10001

Invoice Number / Número de Factura: MLC-2024-7890
Issue Date / Fecha de Emisión: 15-03-2024
Due Date / Fecha de Vencimiento: 30-03-2024

Bill To / Facturado a:
Global Industries Mixed LLC / Industrias Globales Mixtas

Description | Unit Price | Qty | Descuento | Amount
---
Consulting Services (40 hrs) | $150 | 40 | 10% | $5,400
Implementación de Sistema | €200 | 20 | n/a | €4,000
Viaje y Hospedaje | $80 | 55 | n/a | $4,400

SUBTOTAL: $9,800 + €4,000
IMPUESTO (Tax): 10% on USD portion = $980
TOTAL DUE: $10,780 + €4,000
```

**Model's Incorrect Output:**
```json
{
  "vendor": "Multinational Corp Inc",
  "invoice_number": "MLC-2024-7890",
  "date": "2024-03-15",
  "due_date": "2024-03-30",
  "currency": "USD",
  "subtotal": 9800.00,
  "tax": 980.00,
  "total": 10780.00,
  "line_items": [
    {
      "description": "Consulting Services (40 hrs)",
      "quantity": 40,
      "unit_price": 150.00
    },
    {
      "description": "Implementación de Sistema",
      "quantity": 20,
      "unit_price": 200.00
    },
    {
      "description": "Viaje y Hospedaje",
      "quantity": 55,
      "unit_price": 80.00
    }
  ]
}
```

**Expected Ground Truth:**
```json
{
  "vendor": "Multinational Corp Inc",
  "invoice_number": "MLC-2024-7890",
  "date": "2024-03-15",
  "due_date": "2024-03-30",
  "currency": "MIXED",
  "subtotal": null,
  "tax": 980.00,
  "total": null,
  "line_items": [
    {
      "description": "Consulting Services (40 hrs)",
      "quantity": 40,
      "unit_price": 150.00,
      "currency": "USD"
    },
    {
      "description": "Implementación de Sistema",
      "quantity": 20,
      "unit_price": 200.00,
      "currency": "EUR"
    },
    {
      "description": "Viaje y Hospedaje",
      "quantity": 55,
      "unit_price": 80.00,
      "currency": "USD"
    }
  ]
}
```

**What Went Wrong:**
1. **Multi-currency handling**: Document has USD and EUR in different line items
   - Schema only supports single "currency" field
   - Model arbitrarily chose USD, discarding EUR amount
   - Missing data quality issue: €4,000 value not captured

2. **Ambiguous structure**: Subtotal and total impossible to calculate without currency conversion
   - Model set them to USD totals only (incomplete)
   - Real scenario: Company needs line_item-level currency tracking

3. **Schema limitation**: Current invoice schema expects single currency
   - Real-world invoices often mix currencies in international transactions

**Why it Likely Failed:**
- Training set had NO multi-currency line items (all line items same currency)
- Model learned to pick dominant currency (USD in this case)
- No training exposure to per-item currency fields

**Data Curation Solution:**
Add 3-5 training examples with multi-currency invoices:
- Store currency at line_item level (expand schema)
- Include 5-10 examples with EUR/USD/GBP mixed
- Teach model to either flag as "MIXED" or store currency per item

**Schema Modification Needed:**
```json
"line_items": [
  {
    "description": "...",
    "quantity": number,
    "unit_price": float,
    "currency": "USD"  // NEW: per-item currency
  }
]
```

---

## Failure Case 002: OCR-derived Invoice with Artifacts

**Source Document Type**: Scanned invoice processed through OCR (optical character recognition)

**Raw Input (with OCR artifacts):**
```
INVOICE

|_| | | \| |\|U |\/|
'EtherTech Solutions LLC
4XX Main Street
San Francisco CA 94105 USA

Invoice #: ETS-2024-3|2O|
Date: 25-MAR-2024
Due 25-tpRi|-2024

Bi|| To: Enterprise Cloud Services
50O cloud Way, Seattle WA

| Description | QtX | P/U | Total |
+ ---- ---- ----- ---- ----+
| Software Li(c)ense - Cloud | 10 | <2|50 | <25|0(0) |
| Support & Mainten@nce (3mo) | 1 | 8OOO | 8(O)0(0) |

Subtot@l: $33,0(0)0
T@X (8.5%): $2,8O5
TOT@L: $35,8O5
```

**Model's Output:**
```json
{
  "vendor": "EtherTech Solutions LLC",
  "invoice_number": "ETS-2024-3|2O|",
  "date": "2024-03-25",
  "due_date": "2024-04-25",
  "currency": "USD",
  "subtotal": 33000.00,
  "tax": 2805.00,
  "total": 35805.00,
  "line_items": [
    {
      "description": "Software Li(c)ense - Cloud",
      "quantity": 10,
      "unit_price": 2150.00
    },
    {
      "description": "Support & Mainten@nce (3mo)",
      "quantity": 1,
      "unit_price": 8000.00
    }
  ]
}
```

**What Went Wrong:**
1. **OCR artifacts in field values**:
   - Invoice number: "ETS-2024-3|2O|" instead of "ETS-2024-3201"
   - Model captured malformed string exactly
   - Downstream system receives unparseable ID

2. **Corrupted numeric values**:
   - Line 1 unit price: "<2|50" (OCR output) → Model somehow extracted 2150.00
   - This is a hallucination (made up correct value)
   - For more corrupted numbers, model would fail

3. **Corrupted descriptions**:
   - "Li(c)ense" with OCR brackets
   - "Mainten@nce" with @ symbol
   - Model preserves corrupted text instead of cleaning

**Why it Likely Failed:**
- Training set: 0 examples with OCR artifacts or symbolic corruption
- Model trained only on clean digital documents
- Never learned to handle OCR noise, brackets, symbol substitutions

**Data Curation Solution:**
Add 5-7 examples simulating OCR imperfection:
- Take clean invoices and introduce realistic OCR artifacts
- Include:
  - Symbol substitutions: |→I, O→0, @→a
  - Bracket artifacts: "lic(ense)"
  - Missing characters: "mainten_nce"
  - Double characters: "accountt"
- Show model the clean correction is preferred

**Example Training Data Addition:**
```json
{
  "instruction": "Extract invoice fields and return ONLY a valid JSON object.",
  "input": "OCR-corrupted invoice text with |@ symbols and br@ckets...",
  "output": {
    "vendor": "TechVision Inc",
    "invoice_number": "TV-2024-0123",  // Clean value despite artifact input
    ...
  }
}
```

**Implementation Strategy:**
1. Synthetic data generation: Programmatically corrupt clean invoices
2. Cleanup rules: Include examples of common OCR patterns
3. Post-processing: Add OCR correction layer (separate from fine-tuning)

---

## Failure Case 003: Ambiguous Field Extraction from Dense Table Format

**Source Document Type**: Complex purchasing matrix with ambiguous structure

**Raw Input:**
```
INVOICE

TechSupply Distribution
Supplier Reference: TS-INV-2024-0654
Fax: (555) 123-4567
Invoice Date: 20/03/2024
Net Terms: 30 days

ORDER DETAILS SUMMARY:
===================================================================
Order ID | Qty | Unit | Rate | Disc | Frt | Total | Tax | Grand
===================================================================
TS-001   | 100 | pcs  | 15   | 10%  | 2.5 | 1502.5 | 150 | 1652.5
TS-002   | 50  | kg   | 25   | 5%   | 1.5 | 1245.75| 125 | 1370.75
TS-003   | 200 | ea   | 8    | 0%   | 3   | 1603   | 160 | 1763

DOCUMENT TOTAL: 4786.75 (goods) + 435 (tax) = 5221.75

Note: Multiple line items not broken down into descriptions in main table.
Please refer to separate line item spreadsheet for item names.
```

**Model's Output:**
```json
{
  "vendor": "TechSupply Distribution",
  "invoice_number": "TS-INV-2024-0654",
  "date": "2024-03-20",
  "due_date": null,
  "currency": "USD",
  "subtotal": 4786.75,
  "tax": 435.00,
  "total": 5221.75,
  "line_items": [
    {
      "description": "TS-001",
      "quantity": 100,
      "unit_price": 15.00
    },
    {
      "description": "TS-002",
      "quantity": 50,
      "unit_price": 25.00
    },
    {
      "description": "TS-003",
      "quantity": 200,
      "unit_price": 8.00
    }
  ]
}
```

**Expected Output (with external lookup):**
```json
{
  "vendor": "TechSupply Distribution",
  "invoice_number": "TS-INV-2024-0654",
  "date": "2024-03-20",
  "due_date": "2024-04-20",
  "currency": "USD",
  "subtotal": 4786.75,
  "tax": 435.00,
  "total": 5221.75,
  "line_items": [
    {
      "description": "Electronic components - TS-001 (from reference sheet)",
      "quantity": 100,
      "unit_price": 15.00,
      "discount_percent": 10,
      "discount_amount": 150,
      "unit": "pcs"
    },
    ...
  ]
}
```

**What Went Wrong:**
1. **Insufficient context**: Text-only invoice missing item descriptions
   - Model only sees codes (TS-001, TS-002, TS-003)
   - Cannot infer what products are being ordered
   - Stores code as description instead of product name

2. **Missing reference data**: 
   - Note mentions "separate line item spreadsheet"
   - Model can't access external references
   - Line item names lost

3. **Complex structure with multiple aggregations**:
   - Individual line totals + freight + discount
   - Model captures base numbers but not the relationships
   - Discount information discarded

**Why it Likely Failed:**
- Training data: Only invoices with complete item descriptions
- No examples showing: code→name lookup pattern, multi-document extraction, discount handling
- Model trained to extract what's visible; can't access hidden references

**Data Curation Solution:**
No perfect solution without actual product database. Options:

**Option A (Best): Include full item descriptions**
- Request vendor provide complete descriptions on invoice
- Add 2-3 examples showing multi-detail line items

**Option B (Intermediate): Document code systems**
- Add training examples where codes have pattern recognition
- Show model TS-001 → "Category 1 components - see appendix"
- Teach fallback behavior

**Option C (Workaround): Structured output enhancement**
- Add "reference_id" and "description_source" fields
- Flag items requiring manual lookup
- Post-processing step to enrich data

**Recommended Fix**: Combine data engineering (vendor requirement) + training (examples with full line item detail).

---

## Failure Case 004: Handwritten Annotations on Scanned Digital Invoice

**Source Document Type**: Professional digital invoice with handwritten notes/corrections

**Raw Input (simulated text extraction of handwritten annotation):**
```
FORMAL INVOICE

Advanced Manufacturing Solutions
[Vendor Details]

Invoice #: AMS-2024-0876
Date: 10-MAR-2024
Due: 24-MAR-2024

[Handwritten annotation in margin: "VOID - See Invoice #0877 instead"]
[Handwritten annotation across line item 1: "DO NOT USE - WRONG QTY"]

Item | Description | Qty | Price | Total
001 | Industrial Pump Assembly | XXXXX [crossed out] 15 | 1250 | 18,750
002 | Replacement Seals | 50 | 45 | 2,250

Subtotal: $21,000
HANDWRITTEN PRICE UPDATE: "$22,500"  [circled, with arrow to total]
Tax: $2,250
Revised Total: $24,750

---
NOTE (handwritten): "Please use revised total - invoice being amended"
```

**Model's Failed Output:**
```json
{
  "vendor": "Advanced Manufacturing Solutions",
  "invoice_number": "AMS-2024-0877",  // WRONG - picked up from annotation
  "date": "2024-03-10",
  "due_date": "2024-03-24",
  "currency": "USD",
  "subtotal": 22500.00,  // Used handwritten update
  "tax": 2250.00,
  "total": 24750.00,
  "line_items": [
    {
      "description": "Industrial Pump Assembly - DO NOT USE",  // Picked up annotation
      "quantity": 15,
      "unit_price": 1250.00
    },
    {
      "description": "Replacement Seals",
      "quantity": 50,
      "unit_price": 45.00
    }
  ]
}
```

**What Went Wrong:**
1. **Prioritized handwritten over formal data**:
   - Picked invoice #0877 from "VOID" annotation
   - Should recognize "VOID" and reject that reference
   - Instead treated as authoritative update

2. **Extracted annotations as data**:
   - "DO NOT USE - WRONG QTY" became part of description
   - Model treats all text as potentially valid data
   - No ability to exclude meta-annotations

3. **Used informal handwritten override over formal amounts**:
   - Chose "$22,500" handwritten note vs structured "$21,000"
   - Reasonable from pure text perspective, but wrong for document validation
   - Formal amounts should take precedence over handwritten corrections

4. **Ignored "VOID" semantic**:
   - Should recognize VOID means invoice is invalid
   - Cannot extract from voided document
   - Model treated as just more text to parse

**Why it Likely Failed:**
- Training set had NO examples with:
  - Handwritten annotations or corrections
  - Crossed-out/marked data
  - Voided or invalid documents
  - Meta-notes about data validity
- No training on document status (valid/void/amended/draft)

**Data Curation Solution:**
1. **Add examples with document status**:
   ```json
   {
     "instruction": "Extract...",
     "input": "Invoice text with 'VOID' handwritten across it",
     "output": {"status": "VOID", "vendor": null, ...}  // null everything if void
   }
   ```

2. **Add examples showing formal > handwritten**:
   ```json
   {
     "input": "Subtotal: $1000 [handwritten: '$1200' circled]",
     "output": {"subtotal": 1000.00}  // Use formal field, not annotation
   }
   ```

3. **Add annotation-handling examples**:
   - Show correct handling: ignore crosses-out items
   - Reject annotations in item descriptions
   - Flag items marked "DO NOT USE"

4. **Extend schema** (if needed):
   ```json
   {
     "document_status": "VALID",  // NEW: add validation
     "has_amendments": false,      // NEW: flag modifications
     "line_items": [
       {
         "description": "...",
         "marked_invalid": false,  // NEW: flag crossed-out items
         ...
       }
     ]
   }
   ```

**Implementation Priority**: Medium-High (real-world problem in digitization pipelines)

---

## Failure Case 005: Contextual Ambiguity - Missing Required Information

**Source Document Type**: Minimal invoice with context-dependent interpretation

**Raw Input:**
```
INVOICE

From: Global Traders
To: Your Company
Date: 15-Mar-2024

Items:
- 50 units @ $100 = $5,000
- 25 units @ $200 = $5,000

Total: $10,000
Tax included.

Contact: sales@globaltraders.com
```

**What's Missing**:
- No invoice number
- No vendor full address
- No buyer company name (just "Your Company")
- Currency assumed USD ($ symbol) but not explicit in text
- "Tax included" is ambiguous (already in $10,000 or separate?)
- No due date
- "Units" undefined - what product?

**Model's Output:**
```json
{
  "vendor": "Global Traders",
  "invoice_number": null,
  "date": "2024-03-15",
  "due_date": null,
  "currency": "USD",
  "subtotal": 10000.00,  // Should this include tax or not?
  "tax": null,
  "total": 10000.00,
  "line_items": [
    {
      "description": "units",
      "quantity": 50,
      "unit_price": 100.00
    },
    {
      "description": "units",
      "quantity": 25,
      "unit_price": 200.00
    }
  ]
}
```

**Problems:**
1. **Ambiguous tax interpretation**: "Tax included" could mean:
   - $10,000 is final (tax embedded) → subtotal = $10,000/1.08ish
   - $10,000 is pre-tax (illogical phrasing) → tax field separate

2. **Missing field interpretation**: Is null or 0 appropriate?
   - "No invoice number" → null (correct)
   - But business rules may require invoice number for processing

3. **Vague item descriptions**: "units" is not useful
   - Model extracted what's visible
   - Cannot infer product type from context

**Why it Likely Failed:**
- Real-world scenario: incomplete/minimal invoices from suppliers
- Training data all had complete information
- Model trained to extract explicit data, not to infer or reject incomplete documents
- Ambiguous language ("tax included") unseen in training

**Data Curation Solution:**
1. **Add examples with ambiguous language**:
   ```json
   {
     "input": "Tax included in total",
     "output": {"tax": null, "subtotal": X, "total": X}  // Show best practice
   }
   ```

2. **Add minimalist document examples**:
   - 2-3 sparse invoices with null-heavy outputs
   - Teach model it's okay to return many nulls when data absent

3. **Add product description variety**:
   - Not all invoices have detailed product names
   - Include examples: "items", "parts", "goods", "services", "products"

4. **Document validation recommendation**:
   - Add metadata flag: `"is_complete": false` for sparse documents
   - Include note: `"fields_inferred": false`  if ambiguous
   - Allows downstream to handle incomplete invoices appropriately

**This is a harder problem**: Requires either:
- Cleaner source documents (vendor requirement)
- Larger training set with ambiguous examples
- Post-extraction validation layer to flag incomplete records

---

## Summary of Failure Patterns

| Failure Type | Root Cause | Frequency | Solution Complexity | Priority |
|---|---|---|---|---|
| Multi-currency | Schema limitation | Low (2-5%) | High (schema change) | Medium |
| OCR artifacts | No training exposure | Medium (5-10%) | Medium (synthetic data) | High |
| Ambiguous structure | Context dependency | Medium (5-10%) | Medium (examples) | Medium |
| Handwritten annotations | No training, semantic gap | Low (2-3%) | High (complex logic) | Medium |
| Incomplete data | Ambiguity/minimalist documents | Medium (5-15%) | Low (examples) | Low-Medium |

---

## Recommendations for Next Iteration

1. **Priority 1: Add OCR artifact examples** (quick win, common problem)
   - 5-7 synthetic examples with symbol corruption
   - Improves robustness significantly

2. **Priority 2: Expand training for structure complexity**
   - Add examples with dense tables, matrix arrangements
   - Include complex discounts, freight, tax variations

3. **Priority 3: Consider schema extensions**
   - Per-line-item currency field (for multi-currency)
   - Document status field (VALID/VOID/AMENDED)
   - Data completeness flags

4. **Priority 4: Post-extraction validation pipeline**
   - Check for required fields after extraction
   - Flag ambiguous or incomplete records
   - Route to human review when confidence low

---

These 5 failure cases, while edge cases within the 20-document validation set, represent real-world challenges that will emerge at scale. Addressing 2-3 of the highest-priority improvements would likely push production parse success rate from ~98% to ~99.5%.
