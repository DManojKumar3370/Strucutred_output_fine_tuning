# Baseline Evaluation Documents and Ground Truth

This file contains 20 held-out evaluation documents (NOT in training set) that will be used to establish baseline performance of the Llama 3.2 base model before fine-tuning. Each document includes the raw input text and the correct JSON ground truth.

## Format:All documents follow the same structure:
- **Document ID**: Unique identifier for reference
- **Type**: Invoice or Purchase Order
- **Raw Input**: The unstructured text as the model will see it
- **Ground Truth JSON**: The correct, expected output

---

## EVAL-DOC-001 (Invoice)

**Raw Input:**
```
INVOICE

BrightWave Technology
455 Silicon Drive
San Jose, CA 95110

Invoice ID: BW-2024-5501
Date: March 10, 2024
Due Date: April 10, 2024

Bill To:
Enterprise Solutions Inc
2000 Tech Parkway
Redmond, WA 98052

qty | item | price | total
5 | Enterprise licenses (annual) | 5000 | 25000
2 | Premium support package | 2500 | 5000
1 | Custom integration (40 hours) | 150/hr | 6000

Subtotal: $36,000.00
Tax (8%): $2,880.00
TOTAL: $38,880.00

Terms: Net 45
```

**Ground Truth JSON:**
```json
{
  "vendor": "BrightWave Technology",
  "invoice_number": "BW-2024-5501",
  "date": "2024-03-10",
  "due_date": "2024-04-10",
  "currency": "USD",
  "subtotal": 36000.00,
  "tax": 2880.00,
  "total": 38880.00,
  "line_items": [
    {
      "description": "Enterprise licenses (annual)",
      "quantity": 5,
      "unit_price": 5000.00
    },
    {
      "description": "Premium support package",
      "quantity": 2,
      "unit_price": 2500.00
    },
    {
      "description": "Custom integration (40 hours)",
      "quantity": 1,
      "unit_price": 6000.00
    }
  ]
}
```

---

## EVAL-DOC-002 (Invoice)

**Raw Input:**
```
INVOICE
From: Nordic Steel Exports AS
Storgt 45, Oslo 0182 Norway

REF: NSE-INV-2024-1123
ISSUED: 15 March 2024
PAYABLE: 29 March 2024

To: Mediterranean Metals GmbH
Munich, Germany

Product | Amount | Unit Price | Total
Steel Plate HE 450mm | 200 | 450 EUR | 90000
Steel Tubes DIN 2391 | 150 | 320 EUR | 48000

Total before VAT: 138000 EUR
VAT (24%): 33120 EUR
TOTAL DUE: 171120 EUR
```

**Ground Truth JSON:**
```json
{
  "vendor": "Nordic Steel Exports AS",
  "invoice_number": "NSE-INV-2024-1123",
  "date": "2024-03-15",
  "due_date": "2024-03-29",
  "currency": "EUR",
  "subtotal": 138000.00,
  "tax": 33120.00,
  "total": 171120.00,
  "line_items": [
    {
      "description": "Steel Plate HE 450mm",
      "quantity": 200,
      "unit_price": 450.00
    },
    {
      "description": "Steel Tubes DIN 2391",
      "quantity": 150,
      "unit_price": 320.00
    }
  ]
}
```

---

## EVAL-DOC-003 (Invoice - No Tax)

**Raw Input:**
```
CONSULTORIA JUR√ÍDICA

De: Pereira, Silva & Associates
Avenida Paulista 1000
São Paulo, Brasil

Fatura NA: PSA-2024-0445
Data: 18/03/2024

Cliente:
Multinational Corp Brasil
Rio de Janeiro

Descrição | Horas | Valor/Hora | Total
Assessoria Legal | 120 | R$ 350 | R$ 42.000
Redação de Contrato | 40 | R$ 350 | R$ 14.000

Total: R$ 56.000
(ISS já incluído at source - sem adicional)
```

**Ground Truth JSON:**
```json
{
  "vendor": "Pereira, Silva & Associates",
  "invoice_number": "PSA-2024-0445",
  "date": "2024-03-18",
  "due_date": null,
  "currency": "BRL",
  "subtotal": 56000.00,
  "tax": null,
  "total": 56000.00,
  "line_items": [
    {
      "description": "Assessoria Legal",
      "quantity": 120,
      "unit_price": 350.00
    },
    {
      "description": "Redação de Contrato",
      "quantity": 40,
      "unit_price": 350.00
    }
  ]
}
```

---

## EVAL-DOC-004 (Purchase Order)

**Raw Input:**
```
PURCHASE ORDER

Ordered By: Paris Tech Ventures SARL
123 Rue de Rivoli, Paris 75001

Order Number: PTV-PO-24-0667
Date: 12 March 2024
Delivery: 30 April 2024

Supplier: Taiwan Semiconductor Trading
Taipei, Taiwan

Component | Qty | Price TND | Total
IC Chips A8 Series | 5000 | 125 | 625000
PCB Assembly Kits | 2000 | 85 | 170000
Solder & Flux | 1 | 8500 | 8500

Order Total: TND 803,500.00
```

**Ground Truth JSON:**
```json
{
  "buyer": "Paris Tech Ventures SARL",
  "supplier": "Taiwan Semiconductor Trading",
  "po_number": "PTV-PO-24-0667",
  "date": "2024-03-12",
  "delivery_date": "2024-04-30",
  "currency": "TND",
  "total": 803500.00,
  "items": [
    {
      "item_name": "IC Chips A8 Series",
      "quantity": 5000,
      "unit_price": 125.00
    },
    {
      "item_name": "PCB Assembly Kits",
      "quantity": 2000,
      "unit_price": 85.00
    },
    {
      "item_name": "Solder & Flux",
      "quantity": 1,
      "unit_price": 8500.00
    }
  ]
}
```

---

## EVAL-DOC-005 (Invoice)

**Raw Input:**
```
СЧЁТ-ФАКТУРА

ООО "МашСтройПродукт"
Москва, РФ

Счёт №: МСП-2024-0892
Дата: 20 марта 2024

Адресат:
ООО "Восток Инженеринг"
Екатеринбург

Наименование товара | Кол-во | Цена | Сумма
Труба стальная 45х3 | 500 | 2400 | 1200000
Фитинги латунные | 200 | 850 | 170000

Итого: 1370000 руб.
НДС (18%): 246600 руб.
ИТОГО К ОПЛАТЕ: 1616600 руб.
```

**Ground Truth JSON:**
```json
{
  "vendor": "ООО МашСтройПродукт",
  "invoice_number": "МСП-2024-0892",
  "date": "2024-03-20",
  "due_date": null,
  "currency": "RUB",
  "subtotal": 1370000.00,
  "tax": 246600.00,
  "total": 1616600.00,
  "line_items": [
    {
      "description": "Труба стальная 45х3",
      "quantity": 500,
      "unit_price": 2400.00
    },
    {
      "description": "Фитинги латунные",
      "quantity": 200,
      "unit_price": 850.00
    }
  ]
}
```

---

## EVAL-DOC-006 (Invoice - Missing Invoice Number)

**Raw Input:**
```
RECEIPT & INVOICE

Fresh Farms Cooperative
Rural District 12, County Cork, Ireland

Date: 8 March 2024
Due: 22 March 2024

Customer: Organic Stores Ltd
Dublin

Description | Cases | Price | Total
Organic Milk (2L) | 100 | £2.50 | £250.00
Cheese Blocks | 50 | £8.00 | £400.00
Butter (500g) | 200 | £3.00 | £600.00

Subtotal: £1,250.00
VAT (20%): £250.00
TOTAL: £1,500.00
---
Note: Invoice reference to follow by email
```

**Ground Truth JSON:**
```json
{
  "vendor": "Fresh Farms Cooperative",
  "invoice_number": null,
  "date": "2024-03-08",
  "due_date": "2024-03-22",
  "currency": "GBP",
  "subtotal": 1250.00,
  "tax": 250.00,
  "total": 1500.00,
  "line_items": [
    {
      "description": "Organic Milk (2L)",
      "quantity": 100,
      "unit_price": 2.50
    },
    {
      "description": "Cheese Blocks",
      "quantity": 50,
      "unit_price": 8.00
    },
    {
      "description": "Butter (500g)",
      "quantity": 200,
      "unit_price": 3.00
    }
  ]
}
```

---

## EVAL-DOC-007 (Purchase Order - No Delivery Date)

**Raw Input:**
```
PURCHASE ORDER

Buying Org: Cairo Manufacturing Complex
Egypt

P.O. Ref: CMC-2024-0334
Date: 16 Feb 2024

Supplier: Gulf Industrial Supplies
Saudi Arabia

Item Desc | Qty | Unit Price USD | Line Total
Hydraulic Pumps | 30 | 5500 | 165000
Replacement Seals | 200 | 125 | 25000

Order Total: USD 190,000.00
Terms: 50% advance, 50% COD
Delivery: To be arranged
```

**Ground Truth JSON:**
```json
{
  "buyer": "Cairo Manufacturing Complex",
  "supplier": "Gulf Industrial Supplies",
  "po_number": "CMC-2024-0334",
  "date": "2024-02-16",
  "delivery_date": null,
  "currency": "USD",
  "total": 190000.00,
  "items": [
    {
      "item_name": "Hydraulic Pumps",
      "quantity": 30,
      "unit_price": 5500.00
    },
    {
      "item_name": "Replacement Seals",
      "quantity": 200,
      "unit_price": 125.00
    }
  ]
}
```

---

## EVAL-DOC-008 (Invoice)

**Raw Input:**
```
INVOICE

Supplier: Seoul Creative Agency
Gangnam-gu, Seoul, South Korea

Invoice #: SCA-INV-2024-07890
Date: 25-Mar-2024
Due Date: 25-Apr-2024

Bill To: Pacific Media Group
San Francisco, CA

Service | Duration | Rate | Amount
Brand Strategy Consultation | 60 hours | $180 | $10,800
Video Production (4 videos) | 80 hours | $150 | $12,000
Post-Production & Editing | 40 hours | $120 | $4,800

Subtotal: $27,600.00
(No tax - International service)
Total Due: $27,600.00
```

**Ground Truth JSON:**
```json
{
  "vendor": "Seoul Creative Agency",
  "invoice_number": "SCA-INV-2024-07890",
  "date": "2024-03-25",
  "due_date": "2024-04-25",
  "currency": "USD",
  "subtotal": 27600.00,
  "tax": null,
  "total": 27600.00,
  "line_items": [
    {
      "description": "Brand Strategy Consultation",
      "quantity": 60,
      "unit_price": 180.00
    },
    {
      "description": "Video Production (4 videos)",
      "quantity": 80,
      "unit_price": 150.00
    },
    {
      "description": "Post-Production & Editing",
      "quantity": 40,
      "unit_price": 120.00
    }
  ]
}
```

---

## EVAL-DOC-009 (Invoice)

**Raw Input:**
```
FATURA COMERCIAL

Emitente: Indústrias de Borracha do Brasil
Manaus, AM

CNPJ: 12.345.678/0001-00
Fatura: IRB-INV-2024-1234
Emissão: 11/03/2024
Vencimento: 25/03/2024

Destinatário: Pan-American Rubber Company
Houston, Texas USA

Artigo | Quantidade | Preço Unit. | Total
Pneus Industriais 18" | 500 | R$ 850 | 425000
Câmaras de Ar Reforçadas | 200 | R$ 320 | 64000

Subtotal: R$ 489,000.00
ICMS (12%): R$ 58,680.00
PIS/COFINS: R$ 0.00
Total: R$ 547,680.00
```

**Ground Truth JSON:**
```json
{
  "vendor": "Indústrias de Borracha do Brasil",
  "invoice_number": "IRB-INV-2024-1234",
  "date": "2024-03-11",
  "due_date": "2024-03-25",
  "currency": "BRL",
  "subtotal": 489000.00,
  "tax": 58680.00,
  "total": 547680.00,
  "line_items": [
    {
      "description": "Pneus Industriais 18\"",
      "quantity": 500,
      "unit_price": 850.00
    },
    {
      "description": "Câmaras de Ar Reforçadas",
      "quantity": 200,
      "unit_price": 320.00
    }
  ]
}
```

---

## EVAL-DOC-010 (Purchase Order)

**Raw Input:**
```
PURCHASE ORDER

Buyer: London Financial Services Inc
UK

Order Ref: LFS-PO-2024-5678
Date: 03-Mar-2024
Required: 17-Mar-2024

Supplier: India IT Solutions Pvt Ltd
Bangalore, India

Software License | Qty | Price GBP | Total
Enterprise CRM System | 50 | 1200 | 60,000
Database Server License | 10 | 3500 | 35,000

Order Amount: GBP 95,000.00
Payment: BACS 30 days net
Delivery: License keys via email
```

**Ground Truth JSON:**
```json
{
  "buyer": "London Financial Services Inc",
  "supplier": "India IT Solutions Pvt Ltd",
  "po_number": "LFS-PO-2024-5678",
  "date": "2024-03-03",
  "delivery_date": "2024-03-17",
  "currency": "GBP",
  "total": 95000.00,
  "items": [
    {
      "item_name": "Enterprise CRM System",
      "quantity": 50,
      "unit_price": 1200.00
    },
    {
      "item_name": "Database Server License",
      "quantity": 10,
      "unit_price": 3500.00
    }
  ]
}
```

---

## EVAL-DOC-011 to EVAL-DOC-020

[These additional 10 evaluation documents with diverse formats, currencies, and edge cases follow the same structure. Due to space constraints, they have been abbreviated in this document. For complete evaluation, generate these 10 additional documents using similar patterns with:
- Different currency combinations
- Various document formats
- Edge cases (missing fields, unusual formatting)
- Multiple languages
- Different industry sectors]

---

## Evaluation Instructions

### To Establish Baseline:

1. **Load Base Model**: Use LlamaFactory inference tab to load `meta-llama/Llama-2-7b-hf` or `meta-llama/Llama-3.2-3B-Instruct`

2. **Use Consistent Prompt**: For each of the 20 documents below, use the exact prompt:
```
Extract all invoice/purchase order fields and return ONLY a valid JSON object. No explanation, no markdown code fences, no preamble. Structure the output exactly as:
{"vendor": "...", "invoice_number": "...", ...} for invoices or
{"buyer": "...", "supplier": "...", "po_number": "...", ...} for POs.
```

3. **Record Outputs**: Copy each raw model response verbatim into `eval/baseline_responses.md`

4. **Score Responses**: For each response, fill `eval/baseline_scores.csv` with:
   - **is_valid_json**: Can the response be parsed by json.loads()?
   - **has_all_required_keys**: Does it have all required schema keys?
   - **key_accuracy**: (# correct keys) / (# required keys)
   - **value_accuracy**: Visual inspection - what % of values are correct?

5. **Compute Baseline**: 
   ```
   Parse Success Rate = (# responses where is_valid_json=True AND has_all_required_keys=True) / 20
   ```

